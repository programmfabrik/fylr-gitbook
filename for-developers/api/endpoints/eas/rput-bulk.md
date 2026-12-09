# /rput/bulk

Register many files from URLs in one request: **eas/rput** for every item of the body, in one transaction. The response lists one file per item, in item order. One failing item fails the request, and no file of it is registered.

The item keys are the query parameters of **eas/rput** (see there for what they do and which errors they raise). From the query, only `priority`, `skip_duplicate_reference` and `file_url_expire` are used; item keys sent in the query are ignored, and so is `skip_duplicate_reference` in an item.

The checks run in this order: read-only mode (`400 ReadOnlyMode`); the query parameters and the body (`400 ServerGeneric`, also for a request without a token); the user and the upload right; then each item in item order as in **eas/rput**, up to the reference; then the references of all items together.

### `POST /eas/rput/bulk`

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas/rput/bulk" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
