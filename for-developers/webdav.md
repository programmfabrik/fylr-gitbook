# WebDAV

**fylr** serves collections over [WebDAV](http://www.webdav.org/specs/rfc4918.html) (RFC 4918), on two mounts:

| Mount | In the frontend | What it does |
|---|---|---|
| `/api/v1/WebDAV` | File System Connect | A collection as a folder: its sub-collections are folders, the files of its records are files. Clients list, download, upload, replace, rename, move, copy and delete files and sub-collections. |
| `/api/v1/hotfolder` | Hotfolder | A drop box on the server's disk: a file put there is imported into the collection and then removed. |

The base configuration turns them on ([Services > WebDAV](../for-administrators/readme/services.md#webdav): *Activate File System Connect*, `webdav.read_write_access`, and *Activate Hotfolder*, `webdav.hotfolder`); the hotfolder also needs `webDAVHotfolderPath` in `fylr.yml`, see [Preparations Before Usage](../tutorials/how-to-set-up-the-hotfolder-and-file-system-connect/preparations-before-usage.md). A mount that is off answers `503` `WebdavNotEnabled`. Every method with its status and error codes is described on the endpoint pages [/api/v1/WebDAV](api/endpoints/api-webdav.md) and [/api/v1/hotfolder](api/endpoints/api-hotfolder.md).

## URLs

From fylr **6.36.0**, every user has WebDAV and hotfolder URLs of their own for each collection. A collection lists the URLs of the user who loads it in `_hotfolder_upload_urls` (see [collection](system-data-types/collection.md)); the web frontend shows them in the collection's **Upload Settings**.

```
https://<fylr>/api/v1/WebDAV/<collection uuid>/<user id>-<signature>/<collection> (<user> - WebDAV)
https://<fylr>/api/v1/hotfolder/<collection uuid>/<user id>-<signature>/<collection> (<user> - Hotfolder)
```

* The URL is the access. Clients connect as guest and send no credentials; credentials a request sends are not checked. Every request runs as the user of the URL, with the rights the user has at the time of the request.
* The last segment, percent-encoded in the URL, names the collection (in the user's database languages), the user (login, else e-mail) and the mount. Clients name the mounted folder after it, so the folders of two users and of the two mounts tell apart. Its value is not checked: a renamed collection keeps its URLs.
* Who gets which URL (the `type` of the entry), while its mount is on:
  * `webdav`: `system.root`, the owner and every user with **View Collection** (`bag_read`).
  * `webdav-hotfolder`: when the collection takes records and has complete upload settings, `system.root`, the owner and the users with **Create Records Directly in Collection** (`create_in_collection`) while the owner may create records with the upload settings, and the users with **Add Records to Collection** (`link`) for the settings' object type and pool who may create such records themselves.
  * A share that counts only with the collection's PIN gives no URL.
* `upload` says whether files put through the URL become records; for `webdav`, `no_upload_reason` says why not: `no_upload_settings` or `no_right`.
* A URL stays the same until the collection's owner changes, its upload settings are switched off or on (also for the sub-collections that inherit them), or the user logs out everywhere ([`/logout?everywhere=1`](api/endpoints/api-logout.md)). Then it answers `404` and the collection shows the new URL. The URLs of a user who is deleted or may not log in answer `404` as well.

{% hint style="warning" %}
The URLs of fylr versions before 6.36.0, without user and signature after the collection UUID, answer `404` (`WebdavURLNotFound` on `/api/v1/WebDAV`). Whoever mounted a collection or points a client at a hotfolder connects again with the URL in the collection's **Upload Settings**.
{% endhint %}

## File System Connect

The collection mount `/api/v1/WebDAV` works with the file managers of Windows, macOS and Linux and with other WebDAV clients:

* **Listing.** A collection lists the sub-collections the user may read and the preferred files of its records and of the records they link to, as far as the user may download them. A file whose name another entry has as well is listed with the `_system_object_id` of its record before the extension, `scan [1503].png`.
* **Upload.** `PUT` of a new name uploads the file as the collection's upload settings (`create_object`) say, with the rights of the user of the URL: into a new record, or into the record the update mode finds by the file name.
* **Saving over a file.** `PUT` of a listed name puts the file into the record and field that hold it, as the record's next version. The **File Upload Policy** of the upload settings (`update_policy`) decides: `replace` replaces the file, `refuse` answers `403` `FileAlreadyExists`, otherwise the old file stays and the new one becomes the preferred file. An empty file is filled, so clients that write an empty file first work.
* **Rename, move and copy.** `MOVE` renames a file, as `POST /api/v1/eas/{id}` with a `filename` does, moves its record into another collection of the URL, and renames and moves sub-collections. `COPY` uploads a copy of a file as a `PUT` of the destination does, and copies a sub-collection with its content. `Overwrite: F` keeps an existing destination (`412`).
* **Sub-collections.** `MKCOL` creates one. `DELETE` deletes an empty one; one with content answers `409` `CollectionNotEmpty`, the collection of the URL itself `403` `CollectionDeleteNotSupported`. `DELETE` of a file removes it from its record; a record left without a preferred file is deleted.
* **Locks.** Exclusive and shared write locks, of a path (`Depth: 0`) or of a collection with everything below it (`infinity`), keep the `owner` the client sends. A lock expires after its `Timeout`, after 10 minutes without one, after an hour at most, and holds for the URLs of all users of the collection. While a path is locked, a write needs the lock's token in the `If` header (lists of lock tokens and entity tags, as RFC 4918 defines them), else it answers `423` `ResourceLocked`.
* **Parallel writes.** Writes of the same name wait for each other, also across fylr processes: of two `PUT`s of a new name, the first creates the record and the second puts its file into that record as the next version.
* **Temporary dot names.** Programs that save safely write the file under a temporary name that starts with a dot and then move it onto its name: `ditto`, `rsync` and programs on Windows, for example. The mount holds such a file for the user of the URL, without a record and without listing it, until a `MOVE` onto a name gives it a record, as a `PUT` of that name would, or a `DELETE` removes it; a forgotten one is deleted by the janitor with the other files no record has. A moved file takes along the locks the `If` header of the `MOVE` names: the macOS client renames a file while it is still writing it. The names macOS writes for itself, such as `.DS_Store` and `._<name>`, answer `201` and are dropped.
* **Refusals.** A write the mount refuses answers `403` with the code of the refusal, such as `FileAlreadyExists`, `CollectionDeleteNotSupported`, `CollectionUploadNoObjectFound` (the upload settings only update records and none matches the file name) or `DotFilenameNotAllowed` (a file of a record moved to a name that starts with a dot), also for codes other endpoints answer with `400`, such as `ReadOnlyMode`. A WebDAV client shows the status only: macOS Finder shows a `403` as a missing permission. A `400` is a request the mount cannot read (`RequestParseError`).
* **Read-only mode.** Writes, `LOCK` and `UNLOCK` answer `403` `ReadOnlyMode`; `GET`, `HEAD`, `OPTIONS`, `PROPFIND` and `PROPPATCH` answer as usual.
* **Properties.** `PROPFIND` reads its request body (`allprop`, `propname` or `prop`) with `Depth` `0` or `1`. `PROPPATCH` stores no property: it accepts the ones Windows and macOS set and refuses the others.

## Hotfolder

* **One directory per collection.** Every collection that takes records, but for system collections, has a directory below `webDAVHotfolderPath`, named by its UUID. The users of the collection share it: the URL of each user serves the same directory, and every user sees, moves and deletes the files the others put there.
* **Import.** A file is imported once it has not changed for the waiting time of the base configuration (`webdav.hotfolder_wait_sec`, default 15 seconds), then removed. It is imported as the user who put it there with `PUT`, `MOVE` or `COPY`; a file written into the directory on the server's disk is imported as the collection's owner. The rights are checked on every request (`403` `HotfolderUploadNotAllowed`) and again at the import. A failed import renames the file to `ERROR-<name>` and writes `ERROR-<name>.log` next to it.
* **`hotfolder.log`.** One per collection, at the top of its directory: a tab-separated row for each file, who put it there (`user`, `user_id`) and how its import went. It is read only through the mount. A `DELETE` removes it once no file waits for its import, and answers `403` until then; the next row starts a new log.
* **Events.** Each `PUT` of a file writes a [`HOTFOLDER_UPLOAD`](../for-administrators/events/event-type-reference.md#hotfolder_upload) event with the user and the address of the request; the import writes [`COLLECTION_UPLOAD`](../for-administrators/events/event-type-reference.md#collection_upload) events.
* **Several fylr.** All fylr of an instance serve the hotfolder from one shared directory, see [Several fylr on one database](../for-system-administrators/integration/hotfolder.md#several-fylr-on-one-database).
