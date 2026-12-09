---
description: >-
  The transition_db_pre_save callback — a plugin action inside a workflow
  transition. Registering callbacks, wiring them into a transition, the payload,
  and error behavior.
---

# transition\_db\_pre\_save

A `transition_db_pre_save` callback is a **plugin action of a workflow transition**. While [db\_pre\_save](db-pre-save.md) steps run on every save that does not [skip them](db-pre-save.md#saves-without-the-callbacks), a transition callback runs only when a save matches a configured transition — a specific objecttype, operation and user set. The administrator decides _where_ the callback runs; the plugin provides _what_ it does.

## Registering callbacks

Transition callbacks are a named map in the [manifest](../manifest/) — no steps, no filters (the transition itself is the filter):

```yaml
callbacks:
  transition_db_pre_save:
    set_comment:
      exec:
        service: "node"
        commands:
          - prog: "node"
            stdin:  { type: body }
            stdout: { type: body }
            args:
              - { type: "value", value: "%_exec.pluginDir%/server/set_comment.js" }
    check:
      plugin_user:               # optional — act as a configured user
        base_config: "user.api_user"
      exec: { … }
```

## Wiring a callback into a transition

Transitions are managed in the frontend's workflow configuration or over [`/api/v1/transitions`](../../api/). A transition defines _when_ it matches — `type` (`resolve`, `reject`, `exit_resolve`, `exit_reject`, `process`), `operations` (`INSERT`, `UPDATE`, `DELETE`), `objecttype_ids` and `who` — and a list of `actions`.

A plugin callback is selected by using **`"<plugin-name>:<callback-name>"` as the action's `type`**. The action's `info` object is free-form and is handed to the callback:

```json
{
  "type": "resolve",
  "operations": ["INSERT", "UPDATE"],
  "objecttype_ids": [17],
  "who": [{ "_basetype": "user", "user": { "_id": 1 } }],
  "actions": [
    {
      "type": "fylr_example:set_comment",
      "info": { "comment": "checked by workflow" }
    }
  ]
}
```

The action types `email`, `set_tags`, `webhook` and `change_owner` are reserved for fylr's built-in actions — every other `type` value is resolved as `<plugin>:<callback>` against the loaded plugins' `transition_db_pre_save` maps.

## The payload

The payload is **identical to** [**db\_pre\_save**](db-pre-save.md#the-request-payload) — `{ "info": …, "objects": … }` with `_callback_context`, `_current`, the `_all_fields` rendering and all response rules. `objects` contains the objects that matched the transition. Two differences:

* The **action's `info` object is merged into the payload's `info`** — in the example above the callback sees `info.comment == "checked by workflow"`. This is how one callback serves several transitions with different parameters.
* The callback runs **after** the regular `db_pre_save` steps of all plugins, still before the save, inside the same write transaction.

The [response rules](db-pre-save.md#the-response) are the same: echo `_callback_context.hash`, use `_all_fields`, return only changed objects, `{ "objects": [] }` for "no changes".

## Base fields only saves

From **fylr 6.35.0**, transitions also run for saves with `base_fields_only=1`: tag and pool changes made with **Add tags to object** in the fylr frontend or with a group edit that changes only tags or pool. A plugin's own `db_pre_save` steps run there only when they [opt in](db-pre-save.md#base-fields-only-saves). In these saves:

* `info.base_fields_only` is `true`.
* The objecttype key of each object and of its `_current` holds only `_id`, `_version` and `_pool`. The system data such as `_tags`, `_comment` and `_standard` is present; field values are not loaded and not sent.
* The answer may change `_tags` and `_comment`. An answer with a field value or a parent rejects the save with `400` `DbPreSaveFailed`, and nothing is stored.

Setting field values in reaction to such a change needs a separate, regular save of the records.

## Errors

An [error returned by the callback](contract.md#errors) **rejects the save** — the transition acts as a gate. A plugin-authored API error (code, parameters, statuscode) is passed to the client verbatim, so the frontend can show a localized message explaining _why_ the workflow rejected the object; any other failure surfaces as the generic `DbPreSaveFailed` error naming the plugin.

A matching transition whose action cannot run although its plugin is enabled in the plugin manager rejects the save too, with `TransitionActionUnavailable`: the license does not permit the plugin, its files have not arrived, or it no longer has the callback. The action of a plugin that the admin switched off in the plugin manager, or removed, is skipped and logged.

## Example

The [fylr example plugin](https://github.com/programmfabrik/fylr-plugin-example) registers `fylr_example:set_comment` (manifest above). The program reads the action's `info` for its parameter:

```javascript
// server/set_comment.js — shared by db_pre_save, transitions and webhooks
let input = "";
process.stdin.on("data", (d) => (input += d));
process.stdin.on("end", () => {
  const payload = JSON.parse(input); // { info, objects }
  const comment = payload.info.comment; // ← the transition action's info

  if (comment === undefined) {
    console.log(JSON.stringify({ objects: [] })); // nothing to do
    return;
  }

  const objects = payload.objects.map((obj) => ({
    ...obj,
    _mask: "_all_fields",
    _comment: comment,
  }));
  console.log(JSON.stringify({ objects }));
});
```

## See also

* [db\_pre\_save](db-pre-save.md) — payload and response rules in detail.
* [Workflow Webhooks](../../../for-administrators/readme/workflow-webhooks.md) — the same transition hook over plain HTTP, without a plugin.
* [The callback contract](contract.md) — `info` fields, tokens, `plugin_user`, errors.
