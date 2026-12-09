# /api/v1/hotfolder

The drop-only ingest share at `/api/v1/hotfolder`: a directory on the server's disk, served as a plain WebDAV file system. A file a user drops into the directory of a collection is imported into that collection as that user by a background crawler and then removed. The share shows the files waiting there, never the collection's records; the read/write mount of the collections is `/api/v1/WebDAV`.

**Switch.** The share answers only while `webdav.hotfolder` is on in the base config and `fylr.services.api.webDAVHotfolderPath` names the directory in the server configuration (no default). Otherwise every method, also an unknown one, answers `503` `WebdavNotEnabled` before the path is looked at, and the crawler pauses: dropped files wait until the share is on again. `webdav.read_write_access` plays no part here.

**More than one fylr.** When several **fylr** run on one database, each of them serves the share, and `webDAVHotfolderPath` must name one directory they all share, such as a network volume: a file put through one is seen through the others. The locks are kept in the database, so a lock taken through one **fylr** holds on all of them. One of them crawls the share at a time. They write the `hotfolder.log` of a collection one after another, also its removal by a `DELETE` (see **hotfolder.log**). Each keeps a file `.fylr-backend-<backend id>` at the top level of the directory and warns in its log about every other **fylr** of the database whose file it does not find there.

**A URL per user.** As on `/api/v1/WebDAV`, every user gets a URL of their own, the `url` of the collection's `_hotfolder_upload_urls` entry of type `webdav-hotfolder`: `/api/v1/hotfolder/<collection uuid>/<user id>-<signature>/<name>`, the name as on `/api/v1/WebDAV` (see `collectionName`), with a secret of its own (the WebDAV URL does not open the hotfolder, nor the other way round). Credentials are not checked: a request with a Bearer token, an unknown one or HTTP Basic credentials gets the same answer as one without. A path with an unknown collection UUID or an invalid signature answers `404` (see `credential`), as one without the name. The user may use the hotfolder while the collection takes records and has a complete upload setting, and the user is `system.root`, the owner or holds `create_in_collection` while the owner may create records with the setting, or holds `link` for the setting's object type and pool and may create such records themselves; this is checked on every request (`403` `HotfolderUploadNotAllowed`) and again at the import. Each `PUT` of a file the crawler imports writes a `HOTFOLDER_UPLOAD` event with the user, the address of the request and the file's path and size.

**Directories.** The share holds one directory per collection that accepts records (`objects_allowed`), named by the collection's UUID. The users of the collection share it: the URL of each serves the same directory, and every user sees, reads, moves and deletes the files the others dropped. Saving a collection creates its directory; turning `objects_allowed` off or deleting the collection removes the directory with its content. A purge or a restart creates the directories of all such collections and removes every other directory at the top level with its content; files at the top level stay. A path outside the directory answers `404`, with any method, and so does a `Destination` of `COPY` and `MOVE` outside the URL of the request, also the URL of another user. The directory itself stays: `DELETE` and `MOVE` of it, and `COPY` and `MOVE` with it as `Destination`, answer `403`. So does every change of its `hotfolder.log`: any method but `GET`, `HEAD`, `POST`, `OPTIONS`, `PROPFIND`, `COPY` and `DELETE` on it, and `COPY` and `MOVE` onto it, also under a name a file system maps to it (any name at the top of the directory that starts with `hotfolder.log` in any case). `DELETE` removes the log once no file of the directory waits for its import or is being imported, and answers `403` until then (see **hotfolder.log**).

**Import.** The crawler walks the share every 10 seconds. It imports a file once two walks have seen it with the same size, the first of them at least `webdav.hotfolder_wait_sec` seconds ago, and its last change is that old, too. `hotfolder_wait_sec` is 10 to 99, default 15 (`400` `BaseConfigParse` on `POST /config` outside that range), so a dropped file is imported about `hotfolder_wait_sec` to `hotfolder_wait_sec` + 20 seconds after its last write.

* Files are never imported, and stay, when their name starts with `.`, `IMPORTING-`, `ERROR-` or `DONE-`, when they are named `hotfolder.log`, when they are empty, or when they lie at the top level of the share. Only file names are checked: the files inside a directory named `.x` are imported.
* A JPEG (`.jpg`, `.jpeg`, any case) waits while a file with the same base name that is no JPEG waits in the same directory: that file is imported first.
* The file is renamed to `IMPORTING-<name>` and uploaded into the collection as the user who put it there, the user of its last `uploaded`, `moved` or `copied` row in `hotfolder.log` (see below), as a `PUT` of that user on `/api/v1/WebDAV` into the collection would upload it (upload setting `create_object`, created on behalf of the owner for a `create_in_collection` holder), then removed. A file nobody put there through the share, one written into the directory on the server's disk, is uploaded as the collection's owner. Files in sub-directories are imported into the same collection: their path below the collection's directory becomes the stored file's `original_filepath` (`sub/scan.png`), the name its `original_filename`. Directories stay.
* A failed import renames the file to `ERROR-<name>` and writes `ERROR-<name>.log` next to it, with the text `Unable to import file "<collection uuid>/<path>": ` and the error, which names the file by its path below the collection's directory. It fails, for example, when the collection has no complete upload setting, when the user who put the file there is deleted, may not log in or may no longer use the hotfolder (`The user <id> who put the file may not upload into the collection through the hotfolder`; `The owner <id> of the collection …` for a file nobody put there through the share), when the user or the owner lacks a right the upload needs, or when the directory names no collection.

**hotfolder.log.** The directory of a collection has one `hotfolder.log` for all its users, at its top. It says who put which file there and how its import went, a row appended for each file, also for one in a sub-directory, with the `status`:

* `uploaded`: a user put the file there with `PUT`;
* `moved`, `copied`: a user's `MOVE` or `COPY` put it there, a row for each file below a directory;
* `importing`: the crawler took the file;
* `done` or `error`: the import, after the rows the upload callback of a collection plugin may add.

The share writes no row for the names the crawler skips and for empty files (a client may put one before the content). A file is imported as the user of its path's last `uploaded`, `moved` or `copied` row that no `importing` row of the path follows.

A user clears the log with `DELETE` once every file of the directory is imported: it answers `403` while a file waits for its import or is being imported (`IMPORTING-<name>`), anywhere below the directory. The files of failed imports (`ERROR-<name>`, `ERROR-<name>.log`) and the ones the crawler skips, empty files included, do not wait. The next row starts a new log with the header row.

The file is tab-separated with a header row, a field quoted as in CSV where needed (a `"` in it doubled); `GET` reads it:

| column | content |
|---|---|
| `date` | UTC, `YYYY-MM-DD hh:mm:ss` |
| `user` | display name of the user who put the file there, empty for a file nobody put there through the share; for `done` the user the import ran as |
| `path` | the path below the collection's directory |
| `file` | the file name |
| `size` | the file size, human readable (`19.2 kB`) |
| `system_object_id` | the record of the file: `done` |
| `file_eas_id` | the `_id` of the stored file: `done` |
| `status` | see above |
| `msg` | `moved`, `copied`: the path the file came from; `done`: the duration of the import; `error`: the error |
| `user_id` | the `_id` of the user of `user`. The header row of a log begun without this column lacks it. |

**Other WebDAV methods.** They work on the files and directories of the share only, as a WebDAV file server does; the database keeps only the locks:

* `PROPFIND`: `207` multistatus XML (`text/xml; charset=utf-8`) with `displayname`, `resourcetype`, `getlastmodified`, `supportedlock` and, for a file, `getcontentlength`, `getcontenttype` and `getetag`. `Depth` `0` lists the target, `1` also its children; a value other than `0`, `1` or `infinity` answers `400`, a missing path `404`.
* `MKCOL`: creates a directory, `201`. An existing name answers `405`, a missing parent `409`, a request with a body `415`.
* `COPY`, `MOVE`: copy or move a file or directory to `Destination`, an absolute URL of this host or a path from `/api/v1/hotfolder/` on, within the URL of the request. `201` for a new target, `204` when it replaced one. `COPY` replaces an existing target unless `Overwrite: F`, `MOVE` only with `Overwrite: T`; otherwise `412`. `400` without `Destination`, `502` for another host, `404` for a `Destination` outside the URL (the URL of another user or collection included), `403` for the collection's directory or its `hotfolder.log` as `Destination` and for a `MOVE` of either.
* `LOCK`, `UNLOCK`: locks kept in the database, per directory of a collection; they hold on every **fylr** of the database, for every user's URL of the collection, and outlive a restart. `LOCK` answers `200` for an existing file, `201` for a new name, which it creates as an empty file, with the token in `Lock-Token` (`<urn:uuid:…>`); `409` for a name whose directory does not exist or is a file. `Timeout` sets when the lock expires, as on `/WebDAV`: 10 minutes when missing, at most an hour, also for `Infinite`; a `LOCK` with its token in `If` refreshes it the same way. While a path is locked, `PUT`, `DELETE` and `LOCK` without its token in `If`, `(<urn:uuid:…>)`, answer `423`; `PUT` and `DELETE` with another token `412`. `UNLOCK` with the token in `Lock-Token` answers `204`, with another token `409`, without it `400`.
* `PROPPATCH`: stores no property: `207` with `403 Forbidden` for each one, `400` without a body.
* Any other method answers `400`.

The errors of these methods and of the operations below, except `503` and `403` `HotfolderUploadNotAllowed`, are plain text (`text/plain; charset=utf-8`): the status text, such as `Conflict` or `Not Found`. In read-only mode the share answers as usual, and the crawler pauses: dropped files wait, with no import row in `hotfolder.log` and no record, until read-only mode is off.

### `PUT /hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}` — Drop a file into the directory of a collection.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}" method="put" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}` — Download a file of the share.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `HEAD /hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}` — The headers GET would send, without the body.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}" method="head" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}` — Answers exactly like GET.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `OPTIONS /hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}` — The WebDAV methods of a path.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}" method="options" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}` — Delete a file or a directory of the share.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/hotfolder/{collectionUuid}/{credential}/{collectionName}/{path}" method="delete" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
