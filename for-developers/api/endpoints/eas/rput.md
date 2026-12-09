# /rput

Register a file from a URL. The request returns once the file is registered; unless `leave` is set, **fylr** copies the file into its storage in the background (`status` `sync` until the copy is done) and then produces metadata and renditions. A copy that fails later leaves the file with `status` `failed`. Use **eas/put** to send the file itself, **eas/rput/bulk** for many URLs in one request.

Before any request to the URL, the host is checked against the blocked hosts (see `url`). Then **fylr** sends a `HEAD` request to the URL, and a `GET` request (without reading the body) if the `HEAD` is not answered with `200`, or is answered without a `Content-Length` or with one of `0`. That answer decides the filename (see `filename`) and the size (`Content-Length`); the extension of the filename decides the class, as for **eas/put**. The upload right and the size limits are those of **eas/put**, with the size from the `Content-Length`.

A file without a known size (`skip_head_request`, or an answer without `Content-Length`) is registered without `filesize`, whatever its size. Its copy stops at the same upload limit, the smaller of the upload size of the produce settings (that of the class, else the general one) and the `limit` of the uploader's `asset_upload` right: the file ends with `status` `failed` (`class_version_status` `<class>.original.failed`, no `filesize`), and the event `FILE_MOVE_ERROR` carries the error (`Unable to copy remote file "<url>": Allowed filesize <limit> exceeded`).

The checks run in this order: read-only mode; the query parameters; with `generate_metadata=false` the body; the user and the upload right, before the url is looked at; `produce_versions` of a manual version; `url`; the blocked hosts; `generate_metadata`; the request to the URL and the filename; manual version; class, right, `custom_produce_config` and size; `leave` for a produced original; the reference.

Boolean parameters are true for `true`, `1` or `yes` and false for any other value.

### `POST /eas/rput`

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas/rput" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### Sources that throttle

A public source may refuse an anonymous client (Wikimedia answers `403` to Go's default `User-Agent`) or rate-limit one that fetches many files (`429 Too Many Requests`). From **6.35.0** the download identifies fylr the same way the reachability check does, and an answer that means *ask again later* — `429`, `502`, `503`, `504` — is told apart from a final one (`403`, `404`): the check inside the request asks again up to twice, and the download in the file worker hands the job back to the queue for the delay the source names in `Retry-After`, leaving the file `pending` instead of `failed`. A job that is turned away this way for an hour is given up on.
