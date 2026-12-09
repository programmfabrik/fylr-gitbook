# /objects

The records linked to the collection `collectionId`. `GET` reads them in position order, `POST` replaces them. A link names a record of this instance or a foreign record by its global object id (see the `objects` items).

### `GET /collection/objects/{collectionId}` — Retrieve the records linked to a collection.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/collection/objects/{collectionId}" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /collection/objects/{collectionId}` — Replace the records linked to a collection.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/collection/objects/{collectionId}" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
