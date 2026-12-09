# /api/v1/transitions

Manage workflow **transitions** — rules that fire when records are inserted, updated or deleted, gated on the user, the objecttype and the record's tags, and run actions (set/unset tags, send email, call a webhook, change the owner, or invoke a plugin callback). This endpoint is the admin surface: list the defined transitions, replace them. The transitions themselves are checked when records are saved or deleted, not through a separate endpoint; `TransitionApi` says which saves and deletes a transition checks.

Both operations require the `system.tagmanager` system right, held directly or through a group (a user holding `system.root` is always granted it). The endpoint takes no path, query, or header parameters; authentication uses the standard access token (see the API overview). Any other query parameter is ignored by both methods: `POST /transitions?dry_run=1` saves the set. The `Content-Type` of a `POST` is not checked: its body is always read as JSON.

Only `GET` and `POST` on `/transitions` are served. `PUT`, `PATCH`, `DELETE` and `HEAD` on `/transitions`, and every method but `OPTIONS` on `/transitions/` or a path below it, answer `400` `UnknownEndpointMethod` (`endpoint`, `method`), also without a token; `OPTIONS` answers `200` with an empty body.

Differs from easydb 5: easydb 5 gated only the `POST`, and on the `system.rights_management` right; **fylr** gates both methods on `system.tagmanager`. easydb 5 returned `400` when the session was unauthenticated or lacked the right; **fylr** returns `401` (`UserRequired`) and `403` (`SystemRightRequired`) respectively.

### `GET /transitions` — List all defined transitions.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/transitions" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /transitions` — Replace the full set of transitions.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/transitions" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
