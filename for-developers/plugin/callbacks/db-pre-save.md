---
description: >-
  The db_pre_save callback — validate or modify objects on POST /api/v1/db
  saves, before they are written. Steps, filters, the object payload, the
  response rules, skip_plugins, base fields only saves.
---

# db\_pre\_save

A `db_pre_save` callback runs for every `POST /api/v1/db` request, before the objects are written. Saves with [`skip_plugins`](db-pre-save.md#skip_plugins) skip it, and [base fields only](db-pre-save.md#base-fields-only-saves) saves, which change only tags or pool, run only the steps made for them. It can validate the objects, modify them, or reject the whole save with an error. Typical uses: filling computed fields, enforcing validation rules a datamodel cannot express, or creating additional objects over the API as a side effect of a save.

## When it runs

`db_pre_save` runs **inside the request's write transaction**:

1. Object-access rights are checked.
2. **`db_pre_save` steps run** — of every enabled plugin, in order (see below).
3. Matched [workflow-transition](transition-db-pre-save.md) actions run.
4. Datamodel constraints are checked.
5. Save rights (create / write / delete) are checked.
6. The objects are written.

Notably, the callback runs **before** the constraint and save-right checks — whatever the plugin returns still has to pass them. If the callback fails, the whole request is rolled back; no objects of that request are saved.

## Registering steps

`db_pre_save` is registered in the [manifest](../manifest/) with a `steps` list and a `callbacks` map. Each step names a callback and can filter by objecttype; the split lets several steps reuse one callback:

```yaml
callbacks:
  db_pre_save:
    steps:
      - name: "set comment"            # label of the step, for the debug log
        callback: set_comment          # references the callbacks map below
        filter:
          type: objecttype
          objecttypes:
            - bilder
      - name: "fill sequence number"   # a step without filter runs for every save
        callback: insert_sequence
    callbacks:
      set_comment:
        exec:
          service: "node"
          commands:
            - prog: "node"
              stdin:  { type: body }
              stdout: { type: body }
              args:
                - { type: "value", value: "%_exec.pluginDir%/server/set_comment.js" }
      insert_sequence:
        plugin_user:                   # optional — act as a configured user
          base_config: "user.api_user"
        exec: { … }
```

* **`base_fields_only`**: from fylr 6.36.0, `base_fields_only: true` also runs the step in [base fields only saves](db-pre-save.md#base-fields-only-saves).
* **Filter**: the only filter type is `objecttype` — the step runs when at least one object of the save matches `objecttypes`, and the callback receives **only the matching objects**. A step without a `filter` runs for every save.
* **Order**: a plugin's steps run in manifest order. Steps of different plugins run plugin by plugin; a plugin that others depend on runs first. There is no numeric priority.
* A step is **silently skipped** when its plugin is disabled, when its `callback` name is not found, or when no object matches its filter.

## The request payload

The callback receives one JSON document (on STDIN with `stdin: { type: body }`):

```json
{
  "info":    { "…": "the callback contract fields" },
  "objects": [ { "…": "the objects being saved" } ]
}
```

* `info` carries the [callback contract](contract.md) — `api_url`, tokens, `request` (the triggering HTTP request), `config` (base config + the plugin's own config), and — from fylr 6.35.0 — [`api_tx_url`](contract.md#writing-inside-the-save-transaction-api_tx_url) to read and write **inside the open save transaction**.
* `objects` are the objects being saved, rendered with the **`_all_fields` mask**, including empty fields.

Each object additionally carries:

| Key                               | Description                                                                                                                                              |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `_callback_context.hash`          | A unique, server-generated id for this object **in this call**. Echo it back to modify the object.                                                       |
| `_callback_context.original_mask` | The mask of the original request (the objects themselves are rendered with `_all_fields`).                                                               |
| `_current`                        | The currently stored version of the object, fully rendered — `null` / absent when the object is new. Compare against it to detect what the save changes. |

Further payload properties:

* **Inserted objects** have no ids yet: `_uuid`, `_global_object_id`, `_system_object_id` and `<objecttype>._id` are unset. `<objecttype>._id_parent` may be `0` for an as-yet-unknown parent (e.g. in a reverse-hierarchy context).
* **Reverse and bidirectional linked objects** that are part of the save appear as separate top-level entries of `objects`, each with its own `_callback_context.hash` and `_current`. The callback must deal with them — or not return them. For bidirectional objects, returning only one side can lead to incomplete objects.
* In **group mode** (bulk updates addressing many objects at once) the payload consists of the individual objects loaded from the database — the callback always sees concrete objects.

## The response

The callback answers (on STDOUT with `stdout: { type: body }`):

```json
{ "objects": [ … ] }
```

The rules:

* **Only returned objects are updated** — return the objects you changed, matched by their echoed `_callback_context.hash`. Objects you do not return stay exactly as posted.
* Return `{ "objects": [] }` to signal _no changes_ — this is the normal "nothing to do" answer.
* Every returned object must use the **`_all_fields` mask** (`"_mask": "_all_fields"`) and echo a non-empty, unique `_callback_context.hash` that was part of the request.
* A returned object **replaces** the posted object wholesale — fylr re-reads it as if the plugin's JSON had been the request. Return the object as you received it, with only the intended modifications; do not drop fields. Changed values, `_comment`, `_tags`, `_pool`, `_acl` and `_owner` all take effect; on insert a plugin can also set `_uuid`. The later pipeline steps (constraints, save rights) still apply to the result.
* **An empty response body is an error** — always return at least `{ "objects": [] }`.

To reject the save, return an [error](contract.md#errors) instead. The API client receives the plugin's error code, parameters and status code verbatim; any other failure (timeout, crash, invalid JSON) surfaces as the generic `DbPreSaveFailed` error naming the plugin. Either way **the whole request is rolled back**.

## Saves without the callbacks

### skip\_plugins

`POST /api/v1/db?skip_plugins=1` saves without running any `db_pre_save` callbacks. This requires the **`system.root`** system right; fylr's own restore uses it to replay backups verbatim.

### Base fields only saves

A save with `base_fields_only=1` changes only the tags or the pool of records and does not load their field values, see [Base fields only group edits](../../api/endpoints/base-fields-only.md). The fylr frontend saves this way, among others, for **Add tags to object** in the object menu and for a group edit that changes only tags or pool. Up to fylr 6.34, fylr ignored the parameter and these saves ran the `db_pre_save` steps like any other save. From fylr 6.35.0 they run no `db_pre_save` steps.

From **fylr 6.36.0**, a step also runs in these saves when it sets `base_fields_only: true`:

```yaml
callbacks:
  db_pre_save:
    steps:
      - name: "react to tag changes"
        callback: tag_changes
        base_fields_only: true
```

In a base fields only save, such a step:

* gets `"base_fields_only": true` in `info`;
* gets only `_id`, `_version` and `_pool` in the objecttype key of each object and of its `_current`. The system data such as `_tags`, `_comment` and `_standard` is there, field values are not;
* may answer with changed `_tags` and `_comment`. An answer with a field value or a parent rejects the save with `400` `DbPreSaveFailed`, and nothing is stored.

In every other save the step runs as usual, without `base_fields_only` in `info`. A step that sets field values therefore checks `info.base_fields_only` and leaves the fields alone when it is `true`: it answers `{ "objects": [] }` or changes only `_tags` and `_comment`. Setting field values in reaction to a tag change needs a separate, regular save of the records.

The `tags_to_field` step of the [fylr example plugin](https://github.com/programmfabrik/fylr-plugin-example) keeps a field `tags_text` in step with the tags of a record. In a base fields only save it notes the tags in the comment instead, and `tags_text` follows with the next regular save:

```javascript
const baseFieldsOnly = payload.info.base_fields_only === true

const objects = []
for (const obj of payload.objects) {
  const ot = obj._objecttype
  const tagIds = (obj._tags || []).map((tag) => tag._id).sort((a, b) => a - b).join(",")
  if (baseFieldsOnly) {
    obj._comment = `base fields only save, tags: ${tagIds}` // storable here
  } else if (obj[ot].tags_text !== tagIds) {
    obj[ot].tags_text = tagIds // a field: only in a regular save
  } else {
    continue // nothing to change
  }
  delete obj._current
  objects.push(obj)
}
console.log(JSON.stringify({ objects }))
```

The [transition callbacks](transition-db-pre-save.md#base-fields-only-saves) of workflows always run in these saves, with the same payload and rules.

## Example

Set a comment on every saved `bilder` object, prefixing a value from the plugin's base config — the manifest entry is shown [above](db-pre-save.md#registering-steps):

```javascript
// server/set_comment.js
let input = "";
process.stdin.on("data", (d) => (input += d));
process.stdin.on("end", () => {
  const payload = JSON.parse(input); // { info, objects }

  // a value the administrator configured for this plugin
  const suffix =
    payload.info.config?.plugin?.my_plugin?.config?.comment?.value ?? "";

  const objects = payload.objects.map((obj) => ({
    ...obj, // keep the object intact — only returned objects are updated, wholesale
    _mask: "_all_fields",
    _comment: `reviewed by my_plugin ${suffix}`.trim(),
  }));

  console.log(JSON.stringify({ objects }));
});
```

For a real-world implementation — including calling back into the API to read config and write additional objects — see the [fylr example plugin](https://github.com/programmfabrik/fylr-plugin-example) and the [sequence plugin](https://github.com/programmfabrik/fylr-plugin-sequence).

## See also

* [The callback contract](contract.md) — `info` fields, tokens, `plugin_user`, errors.
* [transition\_db\_pre\_save](transition-db-pre-save.md) — the same hook, but only for matched workflow transitions.
* [Anatomy of a Record](../../record-json.md) — the object JSON the callback receives and returns.
