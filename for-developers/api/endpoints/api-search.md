# /api/v1/search

Run searches over the indexed objects, or over a different domain selected by the request `type` (`pool`, `collection`, `event`, `message`, `user`, `group` or `acl`). `POST /search` takes a `SearchRequest` body; `GET /search` takes the same request as a JSON string in the `BODY` query parameter so the call can be cached. Both return a `SearchResponse` with the total `count` and the requested page of `objects`, restricted to what the requesting user may read.

Every search needs an authenticated user (`401` `UserRequired`, or `InvalidToken` for a token that is not accepted). `event` needs the system right `system.api.event[get]` (`403` `SystemRightRequired`) and then finds the events of every user. `object`, `pool`, `collection`, `user`, `group` and `acl` return only what the user may read: a user without rights finds only itself with `user` and `acl`, and no group. `collection` finds the collections the user has `bag_read` on, its own top level collection among them; `read` alone is not enough, `system.root` finds every one. `pool` finds the pools the user has `bag_read` on (see `_acl` of `PoolApi`). `message` is not restricted: every user finds every message, also one whose `_groups` the user is not in, while `GET /message` needs `system.message`.

A grant counts only inside its `when` window (see `RightApi`). The grants in the `_acl` of records, collections, pools and groups reach the search through the search index, which lists a grant whose window is open when the document is indexed. A job that runs once a minute reindexes what holds a grant whose window opened or closed since its last run: until its next run and the reindex, a search still finds through a grant whose window has just closed and not yet through one whose window has just opened. A search of type `pool` leaves out at once a pool the user has no `bag_read` on (see `_acl` of `PoolApi`). The pool, tag and object type grants that let a user read a record, the grants in the `_acl` of users and the grants in the `_acl` of a group that let a user find its members (see `GET /user`) are checked when the search runs, and so are the `email` users the `_acl` of a collection the user owns names.

Differs from easydb 5: the searchable domains are `pool`, `collection`, `event`, `message`, `user`, `group` and `acl` (plus the default object search). easydb 5 has no `event` domain, and **fylr** has no `pool_management` domain (easydb 5 documents `pool_management` to search pools with `bag_write`).

From version 6.34.0, every element of the `search` array accepts a `boost` parameter (number, default `1`), with the semantics known from easydb 5: a higher boost gives objects matching that element a higher `_score`. Combine `bool: should` elements with different boosts and sort by `_score` to rank preferred matches first.

From version 6.35.0, a `term` aggregation takes an `aggregations` object like the request itself. Those aggregations run below every bucket and nest to any depth, and every bucket of the response carries their result in the same shape, with `terms`, `limit` and `has_more` per level. Only `term` aggregations nest. Example, the pools of the records per objecttype, ancestor pools included:

```json
"aggregations": {
  "ot": {
    "type": "term",
    "field": "_objecttype",
    "aggregations": {
      "pools": { "type": "term", "field": "_pool._path.pool._id", "limit": 100 }
    }
  }
}
```

### `GET /search` — Search for objects (cacheable).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/search" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /search` — Search for objects.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/search" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /search/parse` — Parse a query string into a search request.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/search/parse" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /search/parse` — Parse a query string into a search request.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/search/parse" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /search/point_in_time` — Close point-in-time search contexts.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/search/point_in_time" method="delete" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
