# /api/v1/mask

The **mask** endpoint reads the masks of a datamodel version: all of them, one by its name, or the all-fields mask of every objecttype. Masks project objecttypes to a subset of fields and are the unit through which the frontend renders forms and detail views.

`version` can be:

* `HEAD` — the working copy, saved and not committed yet, whose version is one above `CURRENT`; without a working copy, the masks of `CURRENT`.
* `CURRENT` — the most recently committed version.
* a positive integer — the datamodel with that `version`, committed or not: an older committed version stays readable, and the working copy is readable by its number too.

Before the first datamodel is saved, `HEAD` and `CURRENT` return an empty set: `based_on_schema_version` `0`, `max_mask_id` `0`, `masks` an empty list, also for `_all_fields`.

`HEAD` and `CURRENT` are case-sensitive. A number is read as a decimal integer, so leading zeros and a leading `+` are accepted (`01` and `+1` read version 1).

Reading requires only an authenticated user; no `system.datamodel` right is needed, also not for the working copy.

Other methods on these paths (`PUT /mask/HEAD`, `POST /mask/1`, `DELETE /mask/1`), `GET /mask/` without a version and a path with a third segment answer `400` `UnknownEndpointMethod`.

### `GET /mask/{version}` — Retrieve all masks for a datamodel version.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/mask/{version}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /mask/{version}/{mask}` — Retrieve a single mask of a datamodel version.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/mask/{version}/{mask}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /mask/HEAD` — Write masks into the working datamodel (`HEAD`).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/mask/HEAD" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
