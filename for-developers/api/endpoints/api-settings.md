# /api/v1/settings

What a client needs to know about the running **fylr** before it logs in: version and build, the instance and its search index names, and the effective `capabilities`.

The endpoint needs no authentication and ignores any token sent with the request, valid or not: every caller gets the same body, and a rejected token is not answered with `401` here. The `x-fylr-status` response header carries the system status, so the endpoint also serves as a status probe: `200` while **fylr** is `ready` or runs a blocking `reindex`, `503` `ServerUnavailable` while it starts up, purges or is `busy`.

### `GET /settings` — Get all settings

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/settings" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
