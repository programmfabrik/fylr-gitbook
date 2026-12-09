# /api/v1/publish

Record **publishings** of records in external systems. **fylr** has no publishing layer of its own: the publication itself (for example a DataCite DOI, an external gallery page or a share link) is produced and hosted elsewhere. A publish entry is **fylr**'s note of such a publication: it ties a record's `system_object_id` to the **collector** it was published through (a target configured in the base config, for example `datacite`), to the external `publish_uri` where the publication lives and to a link back into **fylr** (`easydb_uri`). These endpoints create, update, list and delete the entries; they do not produce or serve the publications.

Only `GET` and `POST` are served on `/publish`: `PUT`, `PATCH`, `DELETE` and `HEAD` answer `400` `UnknownEndpointMethod`, and so does `/api/v1/publish/` with a trailing slash. `OPTIONS` answers `200` with an empty body.

The parameters `get`, `post` and `delete` of the system right `system.api.publish` are independent: each one allows only its own method, `get` both `GET` operations.

### `GET /publish` — List publish records.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/publish" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /publish` — Record one or more publishings.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/publish" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /publish/{publishId}` — Retrieve a publish entry.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/publish/{publishId}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /publish/{publishId}` — Delete a publish record.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/publish/{publishId}" method="delete" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
