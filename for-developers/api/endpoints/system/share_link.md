# /share\_link

A share link maps a short id, and optionally an alias, to a path on this **fylr**: `GET /system/share_link/{id}` redirects to the external URL of the instance plus that path. The web frontend route `/share/{id}` redirects to `/api/v1/system/share_link/{id}` (`308`), so `<external URL>/share/<share_id>` is the link to hand out.

* Any authenticated user creates share links; resolving one needs no authentication.
* There is no API to list, change or revoke a share link.
* A share link stays when the user who created it is deleted.
* A link expires at `expires_at`. Expired links are removed by the next create, which frees their alias for a new link.

### `POST /system/share_link`

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/share_link" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /system/share_link/{id}`

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/share_link/{id}" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
