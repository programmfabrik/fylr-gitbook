# /api/v1/schema

The **schema** endpoint reads a version of the datamodel as a `SchemaApi` document, or with `?format=svg` / `?format=png` as a diagram of its objecttypes.

`version` can be:

* `HEAD` — the working copy, saved and not committed yet: `version` one above the `CURRENT` version, `based_on_version` the `CURRENT` version. Without a working copy, the content of `CURRENT` with `version` and `based_on_version` both the `CURRENT` version.
* `CURRENT` — the most recently committed version.
* a positive integer — the datamodel with that `version`, committed or not: an older committed version stays readable, and the working copy is readable by its number too.

Before the first datamodel is saved, `HEAD` and `CURRENT` return an empty datamodel: `version` `0`, `tables` an empty list. `CURRENT` stays empty until the first commit.

`HEAD` and `CURRENT` are case-sensitive. A number is read as a decimal integer, so leading zeros and a leading `+` are accepted (`01` and `+1` read version 1).

Reading requires only an authenticated user; no `system.datamodel` right is needed, also not for the working copy.

Other methods on these paths (`PUT /schema/user/1`, `GET /schema/commit`) answer `400` `UnknownEndpointMethod`, and so does `GET /schema/user/` with an empty `version`.

### `GET /schema/user/{version}` — Retrieve a datamodel snapshot.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/schema/user/{version}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /schema/user/HEAD` — Retrieve the working datamodel (`HEAD`).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/schema/user/HEAD" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /schema/user/HEAD` — Update the working datamodel (`HEAD`).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/schema/user/HEAD" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /schema/commit` — Commit the working datamodel (`HEAD`).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/schema/commit" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
