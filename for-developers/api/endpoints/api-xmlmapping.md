# /api/v1/xmlmapping

XML **profiles** and the **mappings** built from them. A profile is a template shipped with **fylr** (Dublin Core, TYPO3 metadata, exiftool metadata export and import); a mapping binds the fields of one profile to fields of the datamodel.

### `GET /xmlmapping/list` — List all profiles with the mappings built from each.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/xmlmapping/list" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /xmlmapping/tags` — List the metadata tags the exif-list recipe knows about.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/xmlmapping/tags" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /xmlmapping/profile/{profile}` — Retrieve a single XML profile.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/xmlmapping/profile/{profile}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `PUT /xmlmapping/mapping` — Create a new mapping.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/xmlmapping/mapping" method="put" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /xmlmapping/mapping/{mapping}` — Retrieve an XML mapping.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/xmlmapping/mapping/{mapping}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /xmlmapping/mapping/{mapping}` — Update an existing XML mapping.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/xmlmapping/mapping/{mapping}" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /xmlmapping/mapping/{mapping}` — Delete an XML mapping.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/xmlmapping/mapping/{mapping}" method="delete" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
