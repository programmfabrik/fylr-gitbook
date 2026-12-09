# /api/v1/system

System-administration endpoints for operating a fylr instance: statistics and status, search-index rebuild, backups, storage locations, share links, sending mail, and wiping the instance (factory reset). Most operations require a `system.*` right (often `system.root`).

Since fylr 6.35, a backup downloads without a session: `GET /system/backup/list`, `GET /system/backup/{id}` and `PUT /system/backup/new` with `?sign_url=1` return a `download_signature`, valid for one day, which `GET /system/backup/{id}/download` accepts as `?x-fylr-signature=`.

### `GET /system/status` — System object/index/file statistics.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/status" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/legal` — Get the license and the third-party attribution

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/legal" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/errortest` — Trigger a test error (for error-handling validation).

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/errortest" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/openapi/spec.json` — The OpenAPI specification for the v1 API (JSON).

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/openapi/spec.json" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /system/reindex` — Rebuild the search index from scratch.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/reindex" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /system/purgeall` — Wipe and re-initialize the entire instance (factory reset).

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/purgeall" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `PUT /system/backup/new` — Create a new backup.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/backup/new" method="put" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/backup/list` — List backups on file.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/backup/list" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/backup/{id}` — Retrieve a backup descriptor.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/backup/{id}" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /system/backup/{id}` — Delete a backup.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/backup/{id}" method="delete" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/backup/{id}/download` — Download a backup archive.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/backup/{id}/download" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /system/location/new` — Create a new storage location.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/location/new" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/location/list` — List configured storage locations.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/location/list" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/location/{id}` — Retrieve a single storage location.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/location/{id}" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `PUT /system/location/{id}` — Update a storage location.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/location/{id}" method="put" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /system/location/{id}` — Delete a storage location.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/location/{id}" method="delete" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
