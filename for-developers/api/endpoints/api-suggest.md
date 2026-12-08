# /api/v1/suggest

Suggestions for what the user is typing: terms of the indexed records (`tokens`), values of chosen fields (`fields`) and records of chosen objecttypes (`linked_objects`). Each kind is requested on its own, see `SuggestRequest`. The request only reads.

The endpoint needs a user but no system right. An anonymous session (a token of the `client_credentials` grant) has a user, an anonymous user: it gets what the rights of its groups, such as `system::anonymous`, allow, and nothing without a right. The kinds are scoped differently:

* `tokens`: the terms of the pools and objecttypes the user has a mask right for, in the user's best mask for each, from the columns that mask offers for suggestions: a standard order, fulltext or expert search, each alone is enough; facet search is not. The best mask is chosen per pool, the first of the user's masks in the pool's `_standard_masks` order. Unless the right for it is limited by a tag filter, the other masks add nothing: with rights for `object__all_fields` and `object__public` in one pool, a column only `object__public` offers gives no terms; with `object__public` in a pool and `object__all_fields` in a sub-pool, a column only `object__all_fields` offers gives the terms of the sub-pool's records only. A user without any mask right gets no tokens. `objecttypes`, `pool_ids`, `languages` and `fields` narrow them further.
* `fields` and `linked_objects`: a search with the user's read rights and best masks, as `POST /search` runs it, also for the records that reference a linked object (see `linked_objects_referenced_by_objecttypes`). A field the user's best mask leaves out, or holds without fulltext, expert or facet search (a standard order is not enough), gives no values, not an error. `pool_ids` does not apply to them.

Only `GET` and `POST` are served: `PUT`, `DELETE`, `PATCH` and `HEAD` answer `400` `UnknownEndpointMethod`, and so does `/api/v1/suggest/` with a trailing slash. `OPTIONS` answers `200` with an empty body.

### `GET /suggest` — Auto-suggest with the request encoded in the URL.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/suggest" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /suggest` — Auto-suggest with the request as a JSON body.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/suggest" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
