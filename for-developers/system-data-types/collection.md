# collection

The system data type `collection` is a **user-managed set of objects** — a workfolder, a basket, a saved search, a share. Collections form a tree, can be shared with ACL grants, exposed over WebDAV, and published. They are managed through the [`/api/v1/collection`](../api/endpoints/collection/README.md) endpoints.

The mutable collection data sits under the `collection` key; counts, ACL, tree info and other read-only or system fields sit at the top level.

## Fields

| Field | Format | Description |
| --- | --- | --- |
| `collection` | `object` | The mutable collection data. |
| `collection._id` | `int64` | Server-issued id. |
| `collection._version` | `int64` | Object version. A new collection uses `1`; an update must send the current version + 1. |
| `collection._id_parent` | `int64` (nullable) | Parent collection, making this a sub-collection. A child always inherits the parent's `_owner`. |
| `collection.displayname` | `LocaValue` | The collection's primary label. |
| `collection.description` | `LocaValue` | Longer description. |
| `collection.reference` | `string` (nullable) | Unique reference for lookups and search. The server sets it on the [system collections](#system-collections). |
| `collection.shortname` | `string` (nullable) | Unique short name for search. |
| `collection.uuid` | `string` | Unique id, used for WebDAV access. |
| `collection.type` | `string` | Usually `workfolder` or `search`. Has no functional effect beyond backup id replacement. `quick` with `is_system_collection` `true` is a user's [Quick Collection](#system-collections). |
| `collection.pin_code` | `string` (nullable) | A pin protecting a shared collection. |
| `collection.create_object` | `object` (nullable) | Basics used when the collection creates objects (via WebDAV or `?collection=<id>`). |
| `collection.webfrontend_props` | `object` (map) | Custom frontend data; stored as-is. |
| `collection.children_allowed` | `bool` | Default `false`. From fylr 6.36.0, a collection is created or moved only below a collection with `true`, also by root, else `400 CollectionChildrenNotAllowed` (WebDAV `MKCOL` and `MOVE`: `403`). Existing child collections stay. |
| `collection.objects_allowed` | `bool` | easydb 5 compatibility flag; no effect in fylr. |
| `collection.is_system_collection` | `bool` (read-only) | `true` for the root collection, the users' top-level collections and their Quick Collections, see [System collections](#system-collections). |
| `collection.lookup:_id` / `lookup:_id_parent` | `object {reference}` | Resolve the collection or its parent by `reference`. |
| `_basetype` | `string` (`collection`) | Fixed marker identifying this object as a collection. |
| `_owner` | `object` (`WhoApi`) | The collection's owner (users only, never a group). |
| `_count` | `int64` (read-only) | Number of objects in this collection. |
| `_count_recursive` | `int64` (read-only) | `_count` summed over this collection and all collections below it; a record linked in two of them counts twice. From fylr 6.36.0, the root collection (`system:root`) has none. |
| `_level` | `int` (read-only) | Depth in the collection tree (a user's top level is `3`). |
| `_path` | `array<object>` (read-only) | Minimal records of the parent collections, for building the tree. |
| `_has_children` | `bool` (read-only) | Has sub-collections (independent of the caller's permissions). |
| `_has_remote_objects` | `bool` (read-only) | Contains at least one record of another instance, added by a connector. |
| `_has_upload` | `bool` (read-only) | The upload settings name a file field, set on this collection or inherited from a parent (from 6.36.0). |
| `_acl` | `array` (read-only unless sharing) | ACL grants on this collection. |
| `_private_acl` | `bool` | Private ACL — ignore the parent's ACL except a `sticky` grant. |
| `_has_acl` | `bool` (read-only) | Has an active ACL (including an inherited one). |
| `_invalid_acl` | `bool` (read-only) | Sharing is disabled because the owner lacks the rights needed to grant it. |
| `_create_object_compiled` | `object` (read-only) | The effective `create_object`, from this collection or the nearest parent that sets one. |
| `_has_pin` | `bool` (read-only) | The collection has a pin code set. |
| `_pin_ok` | `bool` (read-only) | The current user has entered the correct pin, or is not asked for it: root, the owner and holders of `bag_acl` (from 6.35.0). |
| `_hotfolder_upload_urls` | `array<object {type, url, upload, no_upload_reason}>` (read-only) | The WebDAV (`webdav`) and hotfolder (`webdav-hotfolder`) URLs of the collection for the user who loads it. From fylr 6.36.0, every user gets URLs of their own; they work without login and act as that user. `upload` says whether files dropped through the URL become records, `no_upload_reason` why not (`no_upload_settings`, `no_right`). See [WebDAV](../webdav.md). |
| `_objects` | `array` (read-only) | The linked objects, as returned in a response. |
| `_created_at` / `_updated_at` | `date-time` (read-only) | Create / last-update timestamps. |

## In the API

The collection record is read and written through [`/api/v1/collection`](../api/endpoints/collection/README.md). The object list is not edited by re-saving the whole record: it is fetched with [`/list`](../api/endpoints/collection/list.md) / [`/objects`](../api/endpoints/collection/objects.md) and modified with [`/push`](../api/endpoints/collection/push.md), [`/remove`](../api/endpoints/collection/remove.md) and [`/splice`](../api/endpoints/collection/splice.md). On a full `PUT` the object list is supplied under the key `objects`, while responses return it under `_objects`.

From fylr 6.35.0, a search of `type: collection` finds the collections that contain a record of another instance: `in` on `_remote_objects` with the record's `_global_object_id`. `_remote_objects` holds the global object ids of those records only; it can be searched, but a collection in a response does not carry it. The collections of a local record are its `_collections`. The fields a collection search accepts are listed in the API documentation of the search request's `type`.

```json
{
  "type": "collection",
  "search": [
    { "type": "in", "bool": "must", "fields": ["_remote_objects"], "in": ["120831@4f561f03-2c14-4fd5-81d1-d5582c84fef1"] }
  ]
}
```

From fylr 6.36.0, a search of `type: collection` finds the collections an upload creates records in: `in` on `_has_upload` with `true`. The field is `true` when `_create_object_compiled` names an `eas_field`, set on the collection itself or inherited from a parent. Incomplete settings count too, such as settings whose pool was deleted: an upload into such a collection answers `400 CollectionUploadNotConfigured`.

## System collections

The server keeps some collections itself. They have `is_system_collection` `true`, cannot be deleted, and an update keeps their `reference`, `type`, `children_allowed` and `objects_allowed`. Only a user with `system.root` moves a system collection, and only a user's top-level collection.

* **The root collection**, reference `system:root`, is the top of the tree. It has `children_allowed` `false`, so only the server puts collections below it.
* **A top-level collection per user**, directly below the root collection, reference `user:ref:<reference>` for a user with a reference (root's is `user:ref:system:root`), else `user:login:<login>`, else `user:id<user _id>`.
* **A Quick Collection per user** (from fylr 6.36.0), directly below the user's top-level collection: `type` `quick`, reference `system:quick:<user _id>`, `objects_allowed` `true`, `children_allowed` `false`. The server creates it with the user and, at start, for users without one. Users of link shares and the system users besides root get none.

A system collection has no WebDAV hotfolder directory and no `_hotfolder_upload_urls` entry of type `webdav-hotfolder`.

See [Collections and publishing](../concepts/collections-and-publishing.md) for the concept.

`LocaValue` is a localized object keyed by language, e.g. `{ "de-DE": "…", "en-US": "…" }`.
