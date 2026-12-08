# /api/v1/WebDAV

The read/write [WebDAV](http://www.webdav.org/specs/rfc4918.html) (RFC 4918) mount of **fylr**'s collections at `/api/v1/WebDAV`: a WebDAV directory is a collection, a WebDAV file is a file of a record in that collection. Clients list collections, download, upload, replace, copy, rename, move and delete files, and create, copy, rename, move and delete sub-collections. The drop-only ingest share `/api/v1/hotfolder` below is a separate mount with its own switch.

**Switch.** The base config switch `webdav.read_write_access` turns the mount on for reading and writing alike. While it is off, every method the mount knows answers `503` `WebdavNotEnabled` before the path is looked at; `webdav.hotfolder` plays no part here. A method the mount does not know (`PATCH`, `SEARCH`, …) answers `400` `UnknownEndpointMethod`, also while the mount is off.

**A URL per user.** Every user gets a URL of their own for a collection, the `url` of the collection's `_hotfolder_upload_urls` entry of type `webdav`: `/api/v1/WebDAV/<collection uuid>/<user id>-<signature>/<name>`, the name naming the collection, the user and the mount, `<collection> (<user> - WebDAV)` (see `collectionName`). The URL is the access capability. Clients connect as guest and send no credentials (macOS Finder, *Connect to Server*: *Connect As: Guest*). Credentials are not checked: a request with an unknown Bearer token or with HTTP Basic credentials gets the same answers as one without. Every request runs as the user of the URL, with the rights the user has at the time of the request: a listing holds the sub-collections the user may read and the files the user may download, an upload and a delete save or delete records with the user's rights. A user who loses `bag_read` on the collection, a share removed for example, gets `403`; a user who is deleted or may not log in gets `404`, as for a URL whose signature has changed (see `credential`).

**Refusals.** A write the mount refuses answers `403` with the code of the refusal, also for the codes other endpoints answer with `400`: `ReadOnlyMode`, `TransitionReject`, `CollectionUploadNotConfigured`, `EasInvalidFilename`, `CollectionChildrenNotAllowed` and `SystemCollectionCannotBeMoved`. A WebDAV client shows the status only; macOS Finder reports a `403` as a missing permission and a `400` as error -50. A `400` is a request the mount cannot read, such as `RequestParseError`.

**Paths.** The first segment after `/api/v1/WebDAV/` is the UUID of a collection, the second the user and signature, the third the name of the collection. Each further segment names a sub-collection by its display name; the last one may name a file instead. The children of a collection are:

* its sub-collections the user may read (`bag_read`), named in the owner's database languages (the owner's `database_languages`, then the base config's order): the first language with a name;
* the preferred files of its records, all of them however many the collection holds, and of the records these link to, as far as the user may download them, named by the file's original name. Each file is listed once: first the files in the records' own fields and reverse nested records, each with the record of the collection that holds it, then the other files of linked records, each with the first record of the collection that links to it. A file whose name another child of the collection has as well, a file or a sub-collection, is named with the `_system_object_id` of the record it is listed with before the extension, `scan [1503].png`; when that name is taken too, two files of one record with the same name, with the record's and the file's ID, `scan [1503-12].png`. A sub-collection keeps its name. Once the name is unique again, the file has its own name again.

A segment is compared with the names the listing shows: the display names in the database languages of the owner of the collection above it, whoever sends the request. Names are compared in Unicode NFC, so a name sent decomposed (NFD) finds the same entry. A listed name leads to its sub-collection; a display name in another language names nothing. A last segment that names no sub-collection may name a file.

A path with an unknown collection UUID or an invalid signature answers `404` `WebdavURLNotFound`; a path with a segment in the middle that names no sub-collection does not resolve. A path whose last segment names nothing is a new name, which `PUT`, `MKCOL` and `LOCK` accept.

**WebDAV methods.** `GET`, `HEAD`, `OPTIONS`, `POST`, `PUT` and `DELETE` are the operations below. The OpenAPI format has no operations for the other WebDAV methods:

* `PROPFIND`: the listing, `207` multistatus XML (`application/xml; charset=utf-8`). The `Depth` header must be `0` (the target only) or `1` (also the children of a collection, sub-collections first, then files). A missing `Depth` and `infinity` answer `403` with the XML body `<D:error><D:propfind-finite-depth/></D:error>` (RFC 4918, 9.1), another value `400` `RequestParseError`. The body is a `DAV:propfind` with `allprop`, `propname` (the names without values) or `prop` (the listed properties, a property the target does not have in a second `propstat` with `404 Not Found`); an empty body asks for all properties. A body that is no such XML, or one with a namespace prefix that is not declared or is bound to an empty name, answers `400` `RequestParseError`.

A collection has `displayname`, `resourcetype` `collection`, `creationdate` (the collection's creation, RFC 3339) and `getlastmodified` (the collection's last change). A file has `displayname`, an empty `resourcetype`, `getcontentlength`, `getcontenttype`, `creationdate` (the file's upload, RFC 3339), `getlastmodified` (the last version of the collection's record it is listed with, the upload for a file held under a dot name, see `PUT`), `getetag` (the file's ID in quotes, the `ETag` of `GET`: it changes when the file is replaced) and, but for a held file, in the namespace `https://schema.fylr.io/webdav/`, `global_object_id` of that record. Both have `supportedlock` (an exclusive and a shared write lock) and `lockdiscovery` (the locks that cover the path, see `LOCK`). The `href` of the target is its path as the request spells it (`(` stays `(`, `%28` stays `%28`), the `href` of a child that path plus its name, percent-encoded in Unicode NFC; the `href` of a collection ends with `/`. A last segment that names nothing answers `404` without body, a path that does not resolve `404` with the text `404 page not found`. `Depth: 1` on a collection with one file (line breaks added):

    ```xml
    \<?xml version="1.0" encoding="utf-8"?>
    \<D:multistatus xmlns:D="DAV:" xmlns:fylr="https://schema.fylr.io/webdav/">
      \<D:response>
        \<D:href>/api/v1/WebDAV/c3fb4676-05ed-4204-9424-e8f374cc4c79/1-c2ac21432ca0d49d88b63be9ec8a6fbf/Uploads%20%28root%20-%20WebDAV%29/\</D:href>
        \<D:propstat>
          \<D:prop>
            \<D:displayname>Uploads\</D:displayname>
            \<D:resourcetype>\<D:collection>\</D:collection>\</D:resourcetype>
            \<D:creationdate>2026-11-30T16:45:06Z\</D:creationdate>
            \<D:getlastmodified>Mon, 30 Nov 2026 16:45:06 GMT\</D:getlastmodified>
            \<D:supportedlock>
              \<D:lockentry>
                \<D:lockscope>\<D:exclusive>\</D:exclusive>\</D:lockscope>
                \<D:locktype>\<D:write>\</D:write>\</D:locktype>
              \</D:lockentry>
              \<D:lockentry>
                \<D:lockscope>\<D:shared>\</D:shared>\</D:lockscope>
                \<D:locktype>\<D:write>\</D:write>\</D:locktype>
              \</D:lockentry>
            \</D:supportedlock>
            \<D:lockdiscovery>\</D:lockdiscovery>
          \</D:prop>
          \<D:status>HTTP/1.1 200 OK\</D:status>
        \</D:propstat>
      \</D:response>
      \<D:response>
        \<D:href>/api/v1/WebDAV/c3fb4676-05ed-4204-9424-e8f374cc4c79/1-c2ac21432ca0d49d88b63be9ec8a6fbf/Uploads%20%28root%20-%20WebDAV%29/scan%20001.png\</D:href>
        \<D:propstat>
          \<D:prop>
            \<D:displayname>scan 001.png\</D:displayname>
            \<D:resourcetype>\</D:resourcetype>
            \<D:getcontentlength>19210\</D:getcontentlength>
            \<D:getcontenttype>image/png\</D:getcontenttype>
            \<D:creationdate>2026-11-30T16:45:06Z\</D:creationdate>
            \<D:getlastmodified>Mon, 30 Nov 2026 16:45:07 GMT\</D:getlastmodified>
            \<D:getetag>&#34;12&#34;\</D:getetag>
            \<fylr:global_object_id>1503@317f2e33-e7de-4944-ab4a-8f9360d414cb\</fylr:global_object_id>
            \<D:supportedlock>
              \<D:lockentry>
                \<D:lockscope>\<D:exclusive>\</D:exclusive>\</D:lockscope>
                \<D:locktype>\<D:write>\</D:write>\</D:locktype>
              \</D:lockentry>
              \<D:lockentry>
                \<D:lockscope>\<D:shared>\</D:shared>\</D:lockscope>
                \<D:locktype>\<D:write>\</D:write>\</D:locktype>
              \</D:lockentry>
            \</D:supportedlock>
            \<D:lockdiscovery>\</D:lockdiscovery>
          \</D:prop>
          \<D:status>HTTP/1.1 200 OK\</D:status>
        \</D:propstat>
      \</D:response>
    \</D:multistatus>
    ```

* `PROPPATCH`: stores nothing and answers `207` with one `propstat` per outcome. The properties Windows and macOS set after a copy (namespaces `urn:schemas-microsoft-com:` and `http://www.apple.com/webdav_fs/props/`) are taken with `200 OK`; a `DAV:` property is refused with `403 Forbidden` and `<D:error><D:cannot-modify-protected-property/></D:error>`, any other property with `403 Forbidden`. When one is refused, the taken ones answer `424 Failed Dependency` (RFC 4918, 9.2). The body must be a `DAV:propertyupdate` with at least one property in `set` or `remove`, a `remove` without value, else `400` `RequestParseError`; `Depth` is ignored. A locked path needs the token of its lock in `If`, see **Locks**. A last segment that names nothing answers `404` without body, a path that does not resolve `404` with the text `404 page not found`. It also answers in read-only mode.
* `MKCOL`: creates a sub-collection, `201` without body. The user needs `bag_create` on the parent (`403` `RightRequired`). The new collection is a `workfolder` owned by the owner of its parent, allows children and records, and is named in the owner's first database language. Below a collection with `children_allowed` false it answers `403` `CollectionChildrenNotAllowed`. A name that exists, a sub-collection or a file, answers `405` with the `Allow` header of `OPTIONS`; a request with a body `415` (RFC 4918, 9.3), and a path that does not resolve `409`, all without body.
* `MOVE`: moves or renames a sub-collection or a file within the URL, `201` without body for a new name, `204` when it replaces one. The `Destination` header is the new path in the same URL: an absolute URL that starts with the instance's external URL or names the host of the request, or the path from `/api/v1/WebDAV/` on. An absolute URL with another host answers `502` without body (RFC 4918, 9.9.4). The new name is the last segment of the decoded path (`Archiv%204` names `Archiv 4`).

A sub-collection moves below the collection the destination is in. Its new name is stored in the first database language of the owner of the new parent, the language its listing shows, as `MKCOL` names a new collection; the names in other languages stay. The user needs `bag_write` on the sub-collection and, for another parent, `bag_create` on that one (`403` `RightRequired`), and that one must allow children (`403` `CollectionChildrenNotAllowed`). Below itself it answers `403` `IllegalPathForCollection`; a system collection does not move (`403` `SystemCollectionCannotBeMoved`).

A file is renamed as `POST /api/v1/eas/{id}` with a `filename` renames it, with its rights: class and extension follow the new name and the versions are produced again. A name without extension answers `403` `EasInvalidFilename`, a name that starts with a dot `403` `DotFilenameNotAllowed`. A file moved into another collection of the URL moves the record it is listed with: the record leaves the collection (the `unlink` right) and joins the other one (the `link` right); the other collections it is in keep it.

A file held under a temporary dot name (see `PUT`) moved onto a name a record can have goes into a record as a `PUT` of that name puts a file, with the checks and answers of that `PUT`: a new record, or the record of the file the name names. Nothing is copied: the held file gets the name, with its class and extension, its metadata is read and its versions are produced. A name without extension answers `403` `EasInvalidFilename` and the file stays held; a record that cannot be saved deletes it. Moved onto another dot name, the held file is renamed, replacing a file held there; moved onto a name macOS writes for itself, it is dropped. Its locks go as those of a moved file, see **Locks**.

A destination that exists is replaced unless `Overwrite` is `F` (`412` without body); `T` is the default, another value answers `400` `RequestParseError`. A file moved onto a file puts its content into the record of the destination as a `PUT` of that name does, then the source is deleted as `DELETE` deletes it; should the delete fail, the file stays in both places. A destination that is a sub-collection is deleted first as `DELETE` deletes it (`409` `CollectionNotEmpty` when something is in it). A destination that is the source answers `403` without body. A source that does not exist or does not resolve answers `404` without body; `409` without body when the source is the collection of the URL, when the destination does not resolve or is a file and the source a sub-collection. A missing `Destination`, one that is no valid URL (an invalid percent-encoding), a path that does not start with the URL of the request (`/api/v1/WebDAV/<collection uuid>/<user id>-<signature>/<name>`, another user's URL and another name included), and the external URL followed by such a path answer `400` `WebdavDestinationInvalid`.
* `COPY`: copies a file or a sub-collection within the URL, `201` without body for a new name, `204` when it replaces one. `Destination` and `Overwrite` are read as by `MOVE`, with the same answers. A file is copied as a `GET` of it and a `PUT` of the destination copy it: its content is uploaded into the collection the destination is in, a new record with the rights and the upload setting of a `PUT` there, and the new record is named in `X-Fylr-System-Object-Id`. The record of the source is not copied. Onto a file the content goes into the record of that file as a `PUT` of its name does, the preferred version by default (an upload setting with `update_policy` `refuse` answers `403` `FileAlreadyExists`).

A sub-collection is created as `MKCOL` creates one. With `Depth: infinity`, the default, its sub-collections and files are copied into it the same way, each under the name the listing shows; `Depth: 0` creates the collection alone, another `Depth` answers `400` `RequestParseError`. When members cannot be copied, the others are, and the answer is `207` with a `response` per member that was not: the path it was to get as `href`, the status of the error and, as `responsedescription`, the error code and the error. A sub-collection cannot be copied into itself (`403` `IllegalPathForCollection`).

A destination that is a sub-collection is deleted first as `DELETE` deletes it (`409` `CollectionNotEmpty` when something is in it); for a file, a name the `PUT` of the file refuses before the upload, one without an extension (`403` `EasInvalidFilename`), keeps it. A sub-collection does not replace a file (`409` without body). A source that does not exist or does not resolve answers `404` without body. The locks of the source are not copied.
* `LOCK`: takes a write lock, exclusive or shared, see *Locks* below. The body is a `DAV:lockinfo` with `lockscope` `exclusive` or `shared` and `locktype` `write`; its `owner` is kept and shown in `lockdiscovery`. Another `locktype` answers `501` without body, a body that is no such XML `400` `RequestParseError`. `Depth: 0` locks the path; `infinity` and a missing `Depth` lock a collection with all its members, also the ones created later; another value answers `400` `RequestParseError`. `Timeout` (`Second-<n>`, `Infinite`, the first valid value of a list) sets when the lock expires: 10 minutes when missing, at most an hour. The user needs the right to upload into the collection (see `PUT`, `403` `CollectionInsufficientRights`). A lock of a path that exists answers `200`, of a name that does not exist yet `201`, both with the token in `Lock-Token` (`<urn:uuid:…>`) and the XML body `<D:prop><D:lockdiscovery>` with the new `activelock` first, then the other locks that cover the path: `write`, the scope, the depth, the `owner`, the seconds left as `timeout`, the token and the locked path as `lockroot`. A lock that covers the path, and for depth infinity a lock of a path below it, answers `423` `ResourceLocked` unless both locks are shared, also when the request submits its token. A new name with `Depth: 0` and `Timeout: Second-600` (line breaks added):

    ```xml
    \<?xml version="1.0" encoding="utf-8"?>
    \<D:lockinfo xmlns:D="DAV:">
      \<D:lockscope>\<D:exclusive/>\</D:lockscope>
      \<D:locktype>\<D:write/>\</D:locktype>
      \<D:owner>\<D:href>mailto:anna@example.com\</D:href>\</D:owner>
    \</D:lockinfo>
    ```

answers `201` with `Lock-Token: <urn:uuid:5ba6d612-1ccb-4c96-be69-62739dae605c>` and

    ```xml
    \<?xml version="1.0" encoding="utf-8"?>
    \<D:prop xmlns:D="DAV:" xmlns:fylr="https://schema.fylr.io/webdav/">
      \<D:lockdiscovery>
        \<D:activelock>
          \<D:locktype>\<D:write>\</D:write>\</D:locktype>
          \<D:lockscope>\<D:exclusive>\</D:exclusive>\</D:lockscope>
          \<D:depth>0\</D:depth>
          \<D:owner>\<D:href>mailto:anna@example.com\</D:href>\</D:owner>
          \<D:timeout>Second-600\</D:timeout>
          \<D:locktoken>\<D:href>urn:uuid:5ba6d612-1ccb-4c96-be69-62739dae605c\</D:href>\</D:locktoken>
          \<D:lockroot>\<D:href>/api/v1/WebDAV/59d799e5-0a21-46d3-8d9c-9db5522f3596/1-1cc92404ac8b85454a83205ec234d613/Uploads%20%28root%20-%20WebDAV%29/scan%20001.png\</D:href>\</D:lockroot>
        \</D:activelock>
      \</D:lockdiscovery>
    \</D:prop>
    ```

A `LOCK` without body refreshes the lock whose token the `If` header submits: `200` with the new `timeout`, without `Lock-Token`. Without `If` it answers `400` `RequestParseError`, with a token of no lock that covers the path `412` without body. A path that does not resolve answers `409` without body, as `PUT` and `MKCOL` there.
* `UNLOCK`: removes the lock whose token the `Lock-Token` header names, `<urn:uuid:…>` (the angle brackets may be left out): `204` without body. The lock must cover the path: a member of a collection locked with depth infinity unlocks the lock of the collection. A token of no lock that covers the path, also on a path that does not resolve, answers `409` with the XML body `<D:error><D:lock-token-matches-request-uri/></D:error>` (RFC 4918, 9.11.1); a missing `Lock-Token` `400` `RequestParseError`.

**Parallel requests.** `PUT`, `MKCOL`, `DELETE`, `COPY` (its destination) and `MOVE` (its source and its destination) of the same name wait for each other, in all fylr processes of the instance and for the URLs of all users of the collection. Of two `PUT`s of a new name the first creates the record, the second puts its file into that record as a `PUT` of a listed name does, `204`: no second record of the name, no upload lost. Of two `COPY`s or `MOVE`s to a new name with `Overwrite: F` one answers `201`, the other `412`; of two `MKCOL`s one `201`, the other `405`. Requests of other names do not wait.

**Locks.** A lock holds for its path in the URLs of all users of the collection until `UNLOCK` or its timeout. A lock of depth `0` covers its path, a lock of depth infinity also every path below it. While a lock covers a path, `PUT`, `DELETE`, `MKCOL`, `COPY`, `MOVE` and `PROPPATCH` of the path (for `COPY` the destination, for `MOVE` the source and the destination) need its token in the `If` header, else they answer `423` `ResourceLocked`; of the shared locks that cover a path the token of one is enough. `DELETE` and `MOVE` of a collection also need the tokens of the locks of the paths below it. The other methods ignore locks. `DELETE` and `MOVE` remove the locks of the path and of the paths below it; the moved collection holds no lock, a copy neither. A moved file takes along the locks of its path whose tokens the `If` header of the `MOVE` names, unless the destination has a lock of its own: the macOS client renames a file it is still writing and then sends `PUT` and `UNLOCK` for the new name with the token of the lock it took on the old one. RFC 4918 (7.5) leaves the locks behind; that `PUT` would answer `412` and the content would be lost.

`PUT`, `DELETE`, `MKCOL`, `COPY`, `MOVE`, `PROPPATCH` and `LOCK` evaluate the `If` header (RFC 4918, 10.4): lists of conditions in parentheses, each a lock token in angle brackets or an entity tag in square brackets, either after `Not`. A list holds when each of its conditions holds for the path: the token is the token of a lock that covers it, the entity tag its `ETag`. A list after a URL in angle brackets, `<URL> (…)`, is checked for that path. When no list holds, the request answers `412` without body. The tokens in the header are the tokens the request submits; `DAV:no-lock` is the token of no lock. A header that is no such list answers `400` `RequestParseError`. Examples:

* `(<urn:uuid:…>)`: the token of the lock of the path.
* `<https://…/api/v1/WebDAV/…/scan.png> (<urn:uuid:…>)`: the same, tagged with the URL of the path.
* `(<urn:uuid:…> ["12"])`: the token, and the file is the one with the `ETag` `"12"`.
* `(Not <DAV:no-lock> ["12"])`: the file has the `ETag` `"12"` (`Not <DAV:no-lock>` always holds); no token is submitted.

In read-only mode `PUT`, `DELETE`, `MKCOL`, `COPY`, `MOVE`, `LOCK` and `UNLOCK` answer `403` `ReadOnlyMode`; `GET`, `HEAD`, `POST`, `OPTIONS`, `PROPFIND` and `PROPPATCH` answer as usual.

### `GET /WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}` — Download a file, or an HTML index of a collection.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}` — Answers exactly like GET.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `PUT /WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}` — Upload a file into a collection.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}" method="put" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}` — Delete a file or an empty sub-collection.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}" method="delete" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `HEAD /WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}` — The headers GET would send, without the body.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}" method="head" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `OPTIONS /WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}` — The WebDAV methods of a path.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/WebDAV/{collectionUuid}/{credential}/{collectionName}/{path}" method="options" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
