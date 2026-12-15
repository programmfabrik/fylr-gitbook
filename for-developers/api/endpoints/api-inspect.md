---
description: >-
  The whitelisted /inspect JSON endpoints — the backend console's machine-readable
  projection, used by the test suite and by monitoring.
---

# /inspect

`/inspect` is fylr's backend introspection and maintenance console. Every page
renders an HTML dashboard by default and returns **JSON** when the request sends
`Accept: application/json` (or `?accept=application/json`). The JSON projection
is **whitelisted per page** — the operations below expose exactly the whitelisted
fields, never more.

These endpoints are **not** under `/api/v1`. On the public **webapp port**
/inspect is reverse-proxied behind a session check and requires the
**`system.root`** right; a client sends a root user's access token as it does to
`/api/v1` (`Authorization: Bearer <token>`), and a request without a valid token
is redirected to `/login`. On the **backend port** every request needs the
instance's backend secret in the `X-Fylr-Backend-Secret` header from fylr 6.36.0,
a token does not open it (before, it is mounted without authentication and must
stay on a private network). For the console itself
— the dashboards, filters and actions — see
[The /inspect Backend](../../../for-system-administrators/inspect/README.md).

## Instance

### `GET /inspect/` — Instance overview (home dashboard).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

## Data & model

### `GET /inspect/config/` — Compiled base configuration.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/config/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/plugins/` — Installed plugins.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/plugins/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/tags/` — Tags and tag groups.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/tags/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/objecttypes/{objecttype}/` — Statistics for one objecttype.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/objecttypes/{objecttype}/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/pools/{pool}/` — Statistics for one pool.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/pools/{pool}/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/objects/` — Paged object id list for an objecttype.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/objects/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/objects/{objecttype}/` — Stored versions of one objecttype.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/objects/{objecttype}/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/objects/sid:{systemObjectId}/` — One object.

The API panel cannot show this path, as `sid:` and the parameter share a segment. Its parameters:

| Parameter | In | Description |
| --- | --- | --- |
| `Accept` | header | Exactly `application/json`, without parameters, selects the JSON projection; any other value, or none, the HTML page. |
| `accept` | query | `application/json` selects the JSON projection, whatever `Accept` says. Any other value is answered with `400`. |
| `pretty` | query | `1` or `true` indents the JSON by four spaces. |
| `systemObjectId` | path | The system object id; the page shows its latest version. |
| `datamodel` | query | The id of the datamodel version to render against, also one not committed yet. An id that is no datamodel, or a datamodel without the object's objecttype, renders against the current one and sets `Warning`; `0` or a value that is not a number is the current one. |
| `latest_linked` | query | Whether linked objects are rendered in their latest version (`true`, `1` or `yes`, any case) or in the version stored with the object (any other value). Without it, or empty, `true` when rendering against the current datamodel, else `false`. |
| `reindex` | query | Queues the object for indexing; the JSON does not show it. The parameter counts whatever its value, also empty or `0`. |
| `mask` | query | HTML only: the mask to render with; `_all_fields:<mask>` loads all fields and renders with `<mask>`. Without it, or for a mask the objecttype lacks, the preferred mask. On the `searchindex` page it selects the index document. |
| `format` | query | HTML only, the output format of the record; the `render` page ignores it. Any other value is answered with `400`. |
| `merge_linked_objects` | query | HTML only: which linked objects the record embeds, the values of `merge_linked_objects` of the deep-link exports (see `/objects`). Any other value is answered with `400`. |
| `merge_max_depth` | query | HTML only, the link levels to embed. |
| `include_parents` | query | HTML only, `true`, `1` or `yes` adds the parents' values. |
| `LangData` | query | HTML only, the first data language of the record, a language tag such as `de-DE`. A tag that is not well-formed, names no known language (`xx`), or names one that is no database language and has no locale data in CLDR (`zxx`) is answered with `400`. |
| `exportFormat` | query | HTML only, `csv` or `xml` adds the record in that format. |

### `GET /inspect/objects/sid:{systemObjectId}/searchindex/` — The index document of one object.

The API panel cannot show this path, as `sid:` and the parameter share a segment. Its parameters:

| Parameter | In | Description |
| --- | --- | --- |
| `Accept` | header | Exactly `application/json`, without parameters, selects the JSON projection; any other value, or none, the HTML page. |
| `accept` | query | `application/json` selects the JSON projection, whatever `Accept` says. Any other value is answered with `400`. |
| `pretty` | query | `1` or `true` indents the JSON by four spaces. |
| `systemObjectId` | path | The system object id. |
| `mask` | query | The mask of the document, also as `_all_fields:<mask>`; without it, or for a mask the objecttype lacks, the preferred mask. The system mask `_all_fields` has no index document. |

### `GET /inspect/collections/` — Paged, searchable collection tree.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/collections/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/users/` — Users (ACL).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/users/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/customdata/{id}/` — Custom-data-type event.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/customdata/{id}/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

## System & maintenance

### `GET /inspect/system/status/` — Server statistics.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/system/status/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/system/janitor/` — Janitor events.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/system/janitor/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/sqlquery/` — Run a read-only SQL query (only when enabled).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/sqlquery/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/recalcterms/` — Term-recalculation status.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/recalcterms/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /inspect/recalcterms` — Start a term recalculation.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/recalcterms" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/migration/` — List backups.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/migration/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /inspect/migration/{backup}/` — One backup and its file listing.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/inspect/migration/{backup}/" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
