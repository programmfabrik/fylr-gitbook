# Masks

A **mask** is a view of one objecttype. It selects a subset of the objecttype's fields, decides how each one is shown and whether it can be edited, and has a name. An objecttype usually has several masks for different tasks: a full editing form for a cataloguer, a short form for a reviewer, a summary for a search result.

## All data goes through a mask

Every read and every write of a record names a mask. There is no direct, mask-less access to record data — data comes in and goes out through a mask, always. The mask selects which fields are present in the data and whether each one is read-only or editable.

This makes the mask the point where field-level access is decided. The fields a user can read and write are exactly the fields of the mask they use. A user restricted to a mask that omits a field cannot read or write that field, because no request reaches the data except through a mask. There is no separate per-field permission at the data level; the mask is that control. (An objecttype can also carry per-field display settings, but those affect only the frontend, not what the data interface returns or accepts.)

## What a mask controls

For each field it includes, a mask decides:

- **Whether the field is present.** A field not listed by the mask is not read or written through it.
- **Whether it is editable or read-only.** A field can be editable in one mask and read-only in another.
- **Whether it is required.** A mask can require a field on top of what the objecttype requires.
- **Its default value.** A quick-entry mask can pre-fill a field so the user enters less.

A mask can also set how a record's system information is presented — which system fields appear, their labels and defaults.

A mask does not change the record. The stored data is the same whichever mask is used; the mask sets which fields are exchanged and whether they can be edited.

## Standard mask, preferred mask, all-fields view

- **Standard mask.** Each objecttype has one mask set as its standard mask in the datamodel. fylr uses it when nothing has overridden the choice.
- **Preferred mask.** A [pool](pools.md) can override the standard mask for an objecttype: within that pool, records of the objecttype use the preferred mask instead.
- **All-fields view.** A built-in view returning every field of the objecttype with no filtering. It is restricted to the system administrator, since it bypasses the field selection masks apply.

The choice is usually automatic: the interface uses the pool's preferred mask, or the standard mask if there is none.

## Standard masks decide what is indexed

A pool can list the **standard masks** of an objecttype — the masks under which records in that pool are offered. From **6.35.0** this list is an indexing rule, not only a search-time filter: a record is written to the search index only under the standard masks of its pool. The list is inherited from the parent pools, falls back to the objecttype's own standard masks, and finally to all of its masks, so an instance that configures no standard masks anywhere is unaffected.

A mask right that names an excluded mask does not bring it back: the pool decides whether the record is findable under that mask at all. Because the standard masks and the mask filters are evaluated while indexing, changing the list re-indexes the records of the pool — and of its sub-pools — which is why saving a pool or an objecttype with a changed list asks for confirmation first, from 6.35.1 only when the change affects records (see [Pools](pools.md#in-the-api)). Reordering the masks changes nothing: the order picks the best mask per search request and is not stored in the index.

## Mask filters decide which version a mask shows

An objecttype can give a mask a **mask filter**: a [tag filter](tags-and-transitions.md#tag-filters), set on the *[Input and output](../../for-administrators/permissions/object-types.md#input-and-output)* tab of the objecttype. Without one, a mask shows the latest version of a record. With one, it shows the newest version whose tags match: the tags of type *Individual* set on that version, together with the tags of type *All Versions* on the latest version. This lets a mask for guests keep showing the version tagged "published" while editors work on newer versions in another mask, and an *All Versions* tag on the latest version can take the record out of the mask altogether.

From **6.36.0** every read through the mask shows the same version:

- The search finds that version in the mask.
- `GET /db/{objecttype}/{mask}/{objectId}` returns it, and the list returns each record at that version.
- `version` and `all_versions` return only versions whose tags match; any other version answers `200` with `[]`.
- A [deep link](../api/endpoints/api-objects.md) in the mask, named in the path or chosen as the best mask, delivers that version and its files.

A record with no matching version is not in the mask: the search does not find it there, `GET /db` answers `200` with `[]`, the list leaves it out and does not count it for `offset`, and a deep link answers `404` `ObjectNotFound`. Before 6.36.0 only the search followed the mask filter; `GET /db`, its list and deep links returned the latest version.

The mask filter applies after the read check, so a user without read permission gets `403` whether or not the mask shows a version. A record cannot be saved through a mask with a mask filter (`400` `MaskHasTagfilter`). The all-fields view has no mask filter and shows the latest version. Changing the mask filters re-indexes the records of the objecttype, and the save asks for confirmation first.

The rights on every version of a record come from its latest version: its owner, pool, `_acl` and tags, also for the tag filter of a grant, decide who may read an older version. From **6.36.0** this holds for the owner too — a user who owned only an older version no longer reads it as its owner, and the owner of the latest version reads every version — and for the search in a mask with a mask filter, which before granted an older version by the owner, pool and `_acl` it had.

## Reaching past the objecttype

A mask is anchored to one objecttype, but the fields it shows are not limited to that objecttype's own columns. Where the objecttype has a [nested or reverse-nested table](nested-and-reverse-nested.md), the mask can include it, and the rows of that table are shown and edited inline within the mask.

This is how one view reaches past a single objecttype. A mask on an object can present, in the same form, the object's own fields, its nested rows, and the reverse-nested records that belong to it — a museum object shown together with its resources, for example. Because reverse-nested rows are records of another objecttype, a mask that includes them extends beyond its own objecttype's scope: through it a user reads and edits records of more than one objecttype at once.

## In the API

- Every [`/db`](../api/endpoints/api-db.md) read names the mask in the URL — `/db/{objecttype}/{mask}/{objectId}` — and the object's `_mask` field carries the same name.
- The all-fields view is the mask named `_all_fields`.
- Mask filters are the `_maskfilters` of the objecttype at [`/objecttype`](../api/endpoints/api-objecttype.md), keyed by mask id.
- Mask definitions are read per datamodel version at [`/mask/{version}`](../api/endpoints/api-mask.md) (`HEAD`, `CURRENT` or a number).

## See also

- [Records and objecttypes](records-and-objecttypes.md) — what a mask is a view of.
- [The datamodel](the-datamodel.md) — where masks are declared.
- [Pools](pools.md) — the per-pool preferred mask.
- [Permissions](permissions.md) — which masks a user may use; masks are how field access is controlled.
