---
description: >-
  A technical walk-through of how the fylr file worker turns an uploaded file
  into a stored original and its rendered versions — the upload entry points,
  the queue and worker pools, the state machine, r
---

# File Worker

When a file is uploaded, fylr does not process it inside the request. The request only stores the bytes and records the work to be done; a pool of background **file workers** then picks the work up and runs it — producing renditions, extracting metadata, copying remote files into storage — until every part of the file is finished.

This page follows one file through that pipeline end to end. It is the technical companion to the vocabulary-level [Files and assets](concepts/files-and-assets.md) concept and the operational [Files and version production](../for-system-administrators/inspect/files.md) page (the `/inspect/files` UI). The building blocks it references have their own pages: the [Exec server](execserver.md) protocol and the [File versions](fileversions/) row model.

## The pipeline at a glance

```mermaid
flowchart TD
    U["Upload — /eas put · rput · produce"] --> O["Original file row<br/>status: pending"]
    O --> Q["file_queue job"]
    Q --> W["A file worker claims the job"]
    W --> A["Run the action<br/>produce · metadata · sync · copy"]
    A -. "external tools" .-> X["execserver"]
    A --> N["Set next status · queue next job"]
    N -->|more work| Q
    N --> R(["done / error"])
```

Everything the worker needs is on the `File` row and in the `file_queue` table; there is no in-memory job state. That is what lets the workers restart, run in parallel, and scale across instances.

## 1. Upload — entering the pipeline

A file enters through the `/eas` endpoints:

* [`/eas/put`](api/endpoints/eas/put.md) — a direct binary upload. fylr streams the body into storage (hashing it as it goes) and **copies** the file into its own store.
* [`/eas/rput`](api/endpoints/eas/rput.md) — register a file at a **remote URL**. The URL is checked against the SSRF blocklist (`fylr.eas.rput.blockedHosts`) before any fetch. The file is either copied in or, with `leave_on_remote`, kept as a reference only.
* [`/eas/produce`](api/endpoints/eas/produce.md) — derive a **modified original** (a rotated or cropped copy) from an existing original.

Each creates a `File` row — an **original** (`is_original = true`) or a named **version** — with status `pending`, allocates a storage key, and then queues the first job. Which job depends on the file:

* an original that must first be converted before it can even be an original (for example a TIFF that fylr delivers as a JPEG) starts with a **produce** job;
* an ordinary original starts with a **metadata** job;
* a copied remote file starts with a **copy** job; a `leave_on_remote` file may go straight to `done` (or to metadata, if metadata was requested).

## 2. The worker pools and the queue

Work is a row in the `file_queue` table. From 6.35.0 one **file dispatcher** per fylr server drains it (the `parallel` and `parallelHigh` worker pools of earlier versions are gone; `parallel: 0` still switches file processing off on an API-only node). The dispatcher holds a bounded number of items in flight — its **admission** — and hands each claimed item to its own goroutine:

* the base admission is this server's share of the connected execservers' slots plus its CPU count;
* above that it adapts to what the execservers absorb: every execserver reports the slots that idled through its last second, and the dispatcher raises the admission by that count while the queue is deep and none of its jobs waits for a slot, lowers it by the jobs that queue at the execservers — so an item that spends most of its life fetching, writing and indexing does not leave the execservers idle;
* from 6.36.0 the database pool has a say too: anything that queued for a connection, or more connections in use than half of `fylr.db.maxOpenConns`, lowers the admission, below the base if it has to, and a raise stays within what is left of that half, so a resync of all originals leaves the pool to the requests;
* from 6.36.0 a service capped by `maxSlots` holds at most twice this server's share of its slots plus two items in flight: the rest stays in the queue, and the claim takes the items behind them instead of filling the admission with jobs that cannot start;
* `fylr.execserver.maxInFlight` caps it, 0 (the default) meaning automatic: four times the base, at least 32, at most twice `fylr.db.maxOpenConns`;
* a few slots are reserved for items that rank above normal, so interactive work (an upload someone is watching) is never stuck behind a big background reprocessing run.

From 6.36.0 the items that need no execserver — `sync`, `sync_check`, `produce_versions` and the transfers `copy_move`, `copy_move_produce`, `map_to_local_storage` and `checksum` — run in a **local lane** of their own, and the admission holds only the rest. The lane has twice the CPU count of workers, at most a quarter of `fylr.db.maxOpenConns` and at least two (3 on sqlite). A quarter of them, at least one, is kept for items above normal, and transfers take at most half, since each holds its worker for a whole file. While more than half of the pool is in use or anything queued for a connection, the lane takes one normal item at a time, and the kept workers stay open because an upload waits for its sync. So a resync of all originals leaves the requests about as fast as without it, and takes somewhat longer for it. A `fylr.execserver.maxInFlight` caps the items of both together.

The dispatcher claims once a second and the moment an item finishes, per claim roughly:

```sql
SELECT … FROM file_queue
WHERE status = 'new' AND start_after < now()
  -- for the reserved slots additionally: AND priority > 0
  -- from 6.36.0, for the services at their cap: AND service NOT IN (…)
  -- from 6.36.0, the local lane: AND action IN (…), the admission: AND action NOT IN (…)
ORDER BY priority DESC, id ASC
LIMIT <free admission> FOR UPDATE SKIP LOCKED;
```

`FOR UPDATE SKIP LOCKED` (PostgreSQL) lets several fylr servers pull from the same queue without stepping on each other. The reserved slots take what ranks above `normal`, whatever the band's "high" variant says: a resync queues at `background` high and leaves them free. The priority bands are `background` (−2), `normal` (0), `interactive` (2) and `synchronous` (4); each has a `+1` "high" variant, used for the first steps of a file and its standard versions. `/inspect/system/queues` shows the admission and its parts, the items in flight of each service capped by `maxSlots`, and the busy workers of the local lane.

From 6.36.0 `/metrics` says where an item's time goes. `fylr_server_file_item_seconds` on fylr, per action and phase: `prep` up to the first job, `wait` for a slot, `job` in the slot, `rest` for writing the result and for all of an item without a job. `fylr_execserver_job_phase_seconds` on the execserver, per service and phase: `file_in`, `command` and `file_out`.

The item's goroutine loads the full `File` (parent, children, metadata, source) and runs the job's **action**. On success the queue row is deleted. A _requeueable_ failure puts the row back into the queue a minute later, as often as it takes: no execserver slot within `fylr.execserver.connectTimeoutSec`, no execserver reachable at all, an execserver that stopped the job while shutting down — so a large batch of videos is worked through however long it waits for the slots. A remote source (`/eas/rput`) that answers 429, 502, 503 or 504 is asked again after its `Retry-After` (at most ten minutes, otherwise a minute) and given up on an hour after the job was queued. An item interrupted by the fylr server's own shutdown goes back into the queue at once. The items of a fylr server that was killed go back within a minute, once the others see it gone; each claimed row names the backend that holds it. A hard failure sets the file to `error` and re-indexes the objects that carry it.

The actions are `metadata`, `produce`, `sync`, `sync_check`, `copy_move`, `copy_move_produce`, `map_to_local_storage`, `produce_versions` and `checksum`. They are documented from the execserver's side in [Exec server → File Queue](execserver.md#file-queue).

## 3. The state machine

A file moves through a set of internal states. The important transitions:

1. **`pending`** → an original is set to _pending original-produce_ or _pending metadata_ before the first job is queued.
2. **produce** (on an original) → on success the file goes to **`sync`** and a **sync** job is queued.
3. **metadata** → an original goes to `sync`; a produced version goes straight to `done`.
4. **sync** → creates the version rows and, once every child version is `done` or `error`, sets the original to **`done`** (or `error` if a `leave_on_remote` URL turned out to be unreachable) and re-indexes the objects.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> produce: original needs conversion first
    pending --> metadata: ordinary original
    produce --> sync
    metadata --> sync: original
    metadata --> done: produced version
    sync --> done: all versions finished
    sync --> error: unreachable / failed
    done --> [*]
    error --> [*]
```

The public API does not expose the internal states verbatim. It collapses them:

| internal                                                   | API `status` |
| ---------------------------------------------------------- | ------------ |
| `pending`                                                  | `pending`    |
| `pending_*produce*`, `pending_metadata`, `processing`      | `processing` |
| `sync`, `pending_copy`, `pending_checksum`, `pending_move` | `sync`       |
| `done`                                                     | `done`       |
| `error`                                                    | `failed`     |

A file may be **exported** only in `sync`, `pending_checksum` or `done` — early enough that the bytes exist, before every last rendition is necessarily finished.

## 4. Recipes, cookbooks and the produce configuration

What a worker actually _does_ to a file is decided by the **produce configuration**, which binds file **classes** to **recipes**.

* A **recipe** is one production step: which input `class` and `extensions` it accepts, which `produce_class` it outputs, its `params`, the external-tool `execs` it runs, and any metadata files it reads back. Its fully-qualified name is `cookbook:recipe` (or `plugin:cookbook:recipe`).
* A **cookbook** is a named group of recipes for a kind of file, loaded from YAML. The shipped cookbooks are `imageconverter`, `officeconverter`, `pdfconverter`, `video`, `audio`, `splat` (3D), `iiif`, `metadata`, `produce`, `xslt` and `dot`; plugins can contribute more.
* The **produce configuration** maps, per class, a set of named **versions** (renditions) to the recipe that produces each. A version carries its `name`, the `recipe`, the recipe `params` (format, size, quality, colour profile, watermark…), an optional `source_version` (empty = built from the original, otherwise chained off another version), whether it is part of `_standard`, and a front-end `group` (`thumbnail` / `preview` / `huge`).

The produce configuration is **layered**, compiled in this order:

1. the **system** config (internal recipes such as metadata read, IIIF, XSLT);
2. the instance's **base-config** produce config (the admin's `produce_config`);
3. each enabled **plugin's** produce config.

The shipped **default** configuration defines the `image`, `office`, `audio` and `video` classes with versions like `small` (250 px), `preview` (1000 px), `huge` (2000 px), `zoom`, `full`, `pages`, `pdf` and the video renditions. An instance overrides and extends this in its base configuration, and recipes can be set per objecttype and per pool, so different records produce different renditions. See [File Worker](../for-administrators/readme/file-worker/) (base-config side), [Preview Configuration](../for-administrators/readme/file-worker/preview-configuration.md) and [Custom .icc Color Profiles](../for-administrators/readme/file-worker/custom-.icc-color-profiles.md).

{% hint style="info" %}
The produce configuration is validated when it is compiled, but leniently at startup: a version whose recipe does not support a configured extension is dropped with a warning rather than failing the whole compile, so a stale custom config cannot take the instance down. A misconfigured version that silently disappears is worth checking for in the logs.
{% endhint %}

## 5. Originals and versions

The parent/child model is on the `File` row (`id_parent`, `id_source`, `is_original`, `version_name`, `version_autogenerated`, `produce_hash`). The [File versions](fileversions/) page has the full matrix; in short:

* **Auto-generated versions** are created by the _sync_ action from the produce configuration. Each carries a `produce_hash` (version name + the exec's hash). That hash makes syncing **idempotent**: a child that already matches is not re-produced, and a child whose hash is no longer wanted is deleted. From 6.35.1 the exec is hashed with its files by id or path, not by their URLs, so a new callback host or a freshly signed URL does not produce a version again. From 6.35.2 a child whose hash changed only because its recipe builds another command line, as after an update of fylr, is kept when it was produced from the same source with the same recipe, params, source version and custom metadata; it takes the new hash. A child with a watermark, a caption or a color profile uploaded to the base config is still produced again, its stored config does not say what it was produced with. From 6.36.0 the `produce_hash` is a key of what decides the version: version name, recipe name and the recipe's `revision`, the id and content hash of the source, the values of the placeholders the recipe's exec reads, and custom metadata if there is any; a literal of the command line does not count. A child with an older hash takes the key at its first sync without being produced, if its stored config gives the same key from the same source, also with a watermark or a caption; one with a color profile uploaded to the base config is produced again. A child whose key moved is produced again into its own row (`replacing`): it keeps its id, status and file until the job succeeded, and a failed job leaves it `done` with its file and the message. While a change of the produce configuration is put off with **Not now**, the sync keeps a child whose key only that change moved. Versions can chain — a watermarked preview is produced from the plain preview, not from the original.
* **Manual versions** are uploaded with a `version_name` onto an original (not allowed while that original auto-produces versions).
* A **modified original** (`/eas/produce`) is a _new original_ (`is_original = true`) derived from another, carrying the rotate/crop/format options — from 6.35.0 also the trim/mute/scale/color options of a video parent — a "produced original".

### The `pages` version: many images in one version

A `pages` version is a single version whose file is a **`pages.zip`** holding many images plus an `info.json` that indexes them. Documents (PDF, INDD, and the office formats through their PDF version) have had one for a while; **from 6.35.0 a video has one too**, holding up to 100 frames spaced at least half a second apart, each rendered at 200 and 320 px, plus tiled **contact sheets** that carry all of them — the frame strip a player scrubs along. A **multi-page TIFF** gets one as well from 6.35.0 — one image per page, so a scan reads page by page; a single-page TIFF does not. All are produced by the same recipe step, `fylr convert --format pages.zip` (which replaces the former `fylr pdf2pages` command — a custom recipe calling it has to be changed).

Because it is an ordinary version, nothing about rights or URL signing is special:

* `GET /api/v1/eas` returns the zip's `info.json` in the version's metadata, so a client gets the page/frame list without downloading the zip: every page lists one entry per rendered size with its `path` inside the zip and its technical metadata (dimensions, mime type, blurhash), a video frame additionally its `time` in seconds, and each contact sheet its `path` and grid (`columns`, `rows`, `tile_height`) to cut the tiles from.
* A single entry is served straight out of the zip by appending its path to the download URL: `/api/v1/eas/download/<file_id>/<hash>/<version>/<path-inside-zip>`, range requests included. Build these URLs from the ones the API returns so they keep their signature and `obj_uuid` query parameters — a relative reference (as in a WebVTT thumbnail track) drops them and breaks share links and guest access.

### 3D assets

From **6.35.0** the extensions `splat`, `spz`, `ksplat`, `ply`, `ply.zip`, `ply.gz`, `stl`, `obj`, `3ds`, `glb`, `gltf`, `nxs` and `nxz` belong to the file class **`3d`**, from **6.36.0** also `ifc` and `ifczip`. fylr renders the preview images of a 3D file itself — a CPU rasterizer in `fylr convert` draws the scene and picks a viewpoint automatically — for everything it can decode:

* **gaussian splatting scenes**: `splat`, `spz` and `ply`, also zipped or gzipped, binary and ascii, and from 6.36.0 `ksplat`;
* **polygon meshes**: `ply` carrying faces, `stl`, `obj`, and from 6.36.0 `3ds`, `glb`, `gltf`, the Nexus multiresolution meshes `nxs` and `nxz`, and IFC building models (`ifc`, `ifczip`).

A `.ply` can be either, as a Nexus file can be a mesh or a point cloud; its content decides. Up to 6.35 the remaining extensions were accepted and classified as `3d` but not decoded, so they got no rendered previews.

Decoded sources additionally get the version the web frontend's 3D viewer loads. From **6.36.0** it is called **`3dviewer`** and its format follows the content: a `.glb` for a mesh, with its colors, its textures and its glass as see-through triangles of a material with `alphaMode` `BLEND`, and a `.splat` for gaussians and point clouds. Reading the metadata records which in `technical_metadata.scene.interchange` (`glb` or `splat`), and the recipe names its output after it with `%_source.technical_metadata.scene.interchange%`. A `.splat` or `.glb` original is shown as it is and gets no such version. Up to 6.35 the version was called `splat` and was always a `.splat`, a mesh in it in a layout of fylr's own; the update to 6.36.0 renames it in a stored produce configuration and produces it again for every file that had one. With the default produce configuration the old `splat` versions stay until an admin accepts the changed defaults in the [file worker](../for-administrators/readme/file-worker/README.md#producing-the-versions-of-existing-files-again); the viewer takes the `.glb` meanwhile.

An IFC model is read from the geometry an export writes as faces, the face sets of an IFC4 export for the Reference View and the faceted breps and surface models of IFC2X3, and from its parametric geometry, as a Design Transfer View export or a structural model writes it: extruded profiles (also tapered), revolved and swept solids, blocks and cylinders, solids clipped by half spaces, Boolean and CSG solids, and advanced breps, whose faces lie on planes, cylinders, cones, spheres, tori and B-spline surfaces. The openings of doors and windows (`IfcRelVoidsElement`) are cut out of the solids they are in; an opening that is neither extruded nor convex is left uncut. A product without a colour of its own takes the colour of its material, also through its type. An `.ifczip` is read as the `.ifc` inside it. A model with no geometry fylr reads fails with an error naming the export to use. Project files of ArchiCAD or Revit are not read, their IFC export is. A file whose content is another format than its extension says, such as an ArchiCAD project renamed to `.3ds`, fails with the format it holds (from 6.36.0).

In the `.glb` of a building model each storey, kind of element (such as `IfcWall` or `IfcWindow`) and CAD layer is a node of its own, named after them, with `storey`, `elevation`, `kind` and `layer` in its `extras`.

The rendering camera can be stored per asset through the `splat-view-select` produce parameter (the 3D viewer's "store view" does this), and `fylr convert --splat-view` accepts COLMAP/3DGS camera matrices for a script that sets it. A 3D file uploaded before 6.35.0 keeps its previous file class until it is re-produced.

## 6. Metadata extraction

Metadata is itself a recipe (`_metadata:_read`), run by the **metadata** action. It shells out to **ExifTool**, writing an `fylr_metadata.json` that fylr merges into the `File` row's `metadata` and `technical_metadata` columns; `filesize`, `hash` and `mimetype` are taken from the parsed technical metadata.

From **6.35.0**, the read also recognizes **360° media**: a spherical video or a panoramic image gets the technical-metadata key `projection_type`, for example `equirectangular`. It is compiled from the Spherical Video metadata — the V1 XML block ExifTool reports as `XMP-GSpherical`, plus the V2 `sv3d` box and the Matroska `Projection` element, which fylr reads from ffprobe's stream side data — and from the XMP GPano tags for images. Flat media has no such key. **Produced versions** keep the marker: the production re-adds the Spherical Video V1 box to MP4 renditions and the XMP GPano tags to image renditions (even with `strip`), as long as the conversion keeps the full equirectangular frame (no crop, rotate or mirror).

Two further technical-metadata keys arrive with **6.35.0**. `alpha` is present, and `true`, only for a file or rendition that carries an alpha channel — the way to tell whether a conversion kept a logo's transparent ground or laid it on white. `vector` holds, for an EPS or AI file, the counts of embedded images and shadings; the file worker uses them to decide whether an SVG rendition would be usable at all (flattened artwork would turn into an SVG no browser opens, so no SVG version is scheduled for it), and a custom produce configuration can gate on the same counts through the recipe replacer `%_source.technical_metadata.vector.images%`. EPS and AI rasters themselves render from the original with ghostscript, or from an embedded preview large enough for the requested version; WMF still goes through inkscape. Files already in the system keep their versions until they are resynced.

From **6.36.0** `vector` is filled for an SVG too: `elements` counts its markup, `references` the references to other elements that drawing it resolves, `image_megapixels` its embedded images. `too_costly` is present, and `true`, when that is more than fylr renders. The recipes `browserthumbs`, `zoom`, `zoom_pool_watermark` and `preview_pool_watermark` produce no version of such a file, and a version built from a skipped version is skipped as well, without an error. The original is for download only (`_show_allowed` is `false`). A recipe condition reads the verdict as `%_source.technical_metadata.vector.too_costly%`. An SVG that `rsvg-convert` refuses fails its versions; it is not handed to inkscape. SVG files already in the system get the counts when their metadata is read again (`resync with metadata`).

The read also produces the file's **full-text** (OCR text and embedded textual metadata), capped by `fylr.elastic.metadataFulltextLimit`. This text is indexed under a record's `metadata_fulltext`, kept separate from the ordinary `_fulltext`. It participates only in **full-text / expert `match`** queries — which is why, from **6.34.0**, a file's extracted content is searchable only when the file field has its expert search enabled (see [Search in Text of Images or Office Files](../help/tutorials/for-administrators/search-text-in-images-or-office-files.md)). OCR is an opt-in recipe (`tesseract`) enabled per extension.

## 7. The execserver

The external tools — `magick`/`libvips` (images and the `fylr convert` command), LibreOffice (`soffice`), `ffmpeg`, ExifTool, the OCR engine, the pages.zip and IIIF converters — do not run in the fylr process. They run on the **execserver**, which fylr drives over a fylr-initiated websocket, the _slot broker_ (before 6.35: a two-step token handshake): jobs are pushed onto free slots the moment they open. Concurrency is auto-balanced over one pool of slots shared by every service (a `maxSlots` on a service holds it back), and the execserver can run standalone and be scaled to several load-balanced instances. The protocol and the per-action jobs are documented on the [Exec server](execserver.md) page and, for scaling, [Scaling the execserver](../for-system-administrators/installation/scaling-the-execserver.md).

## 8. Storage and the produce cache

Produced files are written to a **storage location** — a local `file` directory, S3 or Azure (S3/Azure secrets can be encrypted with `fylr.encryptionKey`). Originals and versions go to separate logical buckets. A `leave_on_remote` file is never copied in; fylr keeps only the reference and re-checks that the remote URL is reachable at the end of the sync, marking the file `error` if it is not.

The execserver keeps a **produce cache** for expensive intermediates (for example the large bitmap behind an IIIF zoom). Cached outputs are written **atomically**: the tool produces into a temporary sibling file that is renamed into place only on success, so an interrupted production (a worker killed mid-render) never leaves a partial file for a later request to pick up; concurrent producers of the same cache key are serialized by a file lock. See the _File-production cache_ note in the 6.34.0 release for the customer-visible effect.

## 9. On-demand renditions

Not every rendition is pre-produced and stored. A download can ask for a **custom rendition** that is produced **at request time and streamed straight to the response, never stored** — the download dialog's custom-version options, and the named [Custom Version Presets](../for-administrators/readme/file-worker/custom-version-presets.md) that package them. On-demand production reuses the same recipes; it simply directs the tool's output to the HTTP body instead of a storage key.

## 10. Configuration reference

**`fylr.yml`**

| Key                                  | Effect                                                                                                                                                                                                                                                                                       |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fylr.execserver.parallel: 0`        | switches file processing off on this fylr (any other value, and `parallelHigh`, are deprecated and ignored)                                                                                                                                                                                  |
| `fylr.execserver.addresses`          | the execservers, or a load balancer in front of a fleet of them; fylr keeps a broker connection to every execserver it reaches there and parks each exec job on all that announce its service. A `/job/<service>` path is refused at startup                                                 |
| `fylr.execserver.connectTimeoutSec`  | the most an exec job waits for a free execserver slot (120 as shipped). A file job that gets none goes back into the queue and is tried again a minute later, as often as it takes; a request waiting for its job (a plugin callback, a custom download version) fails with an error instead |
| `fylr.execserver.maxInFlight`        | ceiling of the dispatcher's admission; 0 (the default) is automatic                                                                                                                                                                                                                          |
| `fylr.eas.rput.blockedHosts`         | SSRF blocklist for `/eas/rput` targets                                                                                                                                                                                                                                                       |
| `fylr.elastic.metadataFulltextLimit` | byte cap on a file's indexed full-text                                                                                                                                                                                                                                                       |
| `fylr.services.execserver.*`         | the execserver's own definition: `commands` and `env`, the `services` it offers (with `maxSlots` per service), the slot pool (`slots`, `fastReserve`, `heavyThreshold`, `unknownShare`), `drainTimeoutSec`, `stallTimeoutSec`, and `tempDir`, which also holds the produce cache             |

**Base configuration** (admin-editable): `produce_config` (classes → versions → recipe + params, allowed upload extensions, max file size), `custom_version_presets` (on-demand download presets), `colorprofiles` (custom ICC profiles referenced by recipe params). Cookbooks and recipes are also extended by enabled plugins.

## See also

* [Files and assets](concepts/files-and-assets.md) — the concept: records, files, variants, originals and renditions.
* [Files and version production](../for-system-administrators/inspect/files.md) — the `/inspect/files` operations view: states, actions, the queue.
* [File versions](fileversions/) — the file-row types and their columns.
* [Exec server](execserver.md) — the job protocol and the per-action jobs.
