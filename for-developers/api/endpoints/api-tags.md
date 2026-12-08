# /api/v1/tags

Manages the complete set of tag groups and tags. `GET` returns the tag groups and the tags the user sees and requires only an authenticated user; `POST` replaces the entire set from the request body, deleting any group or tag absent from it, writes the `taggroup` and `tag` tables directly in the request transaction (effective immediately, no working copy or commit step), and requires the `system.tagmanager` system right.

Only `GET` and `POST` on `/tags` are served. `PUT`, `PATCH`, `DELETE` and `HEAD` on `/tags`, and every method but `OPTIONS` on `/tags/` or a path below it, answer `400` `UnknownEndpointMethod` (`endpoint`, `method`), also without a token; `OPTIONS` answers `200` with an empty body.

### `GET /tags` — Get all tags

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/tags" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /tags` — Create, update or delete taggroups and tags

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/tags" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
