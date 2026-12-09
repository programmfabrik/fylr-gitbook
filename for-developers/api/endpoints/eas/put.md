# /put

Upload one or more files synchronously: the files are stored before the request returns, their metadata and renditions are produced in the background. `POST` and `PUT` are the same operation.

The body is `multipart/form-data`, every part is one file. The array parameters `references`, `filenames`, `produce_versions`, `id_parents`, `version_names` and `custom_produce_configs` are JSON arrays whose n-th entry applies to the n-th part; a part without an entry keeps the default. `check_for_duplicates` is true for `true`, `1` or `yes` and false for any other value.

The extension of the filename decides the class of the file, following the upload extensions of the classes in the base config's produce settings (case-insensitive, the longest matching extension wins, the content is not looked at). An extension no class enables gets the class `unknown`, accepted only if the produce settings allow unknown types.

The caller needs `system.root`, `system.config`, `system.poolmanager` or an `asset_upload` right. With `asset_upload` rights, the class must be in the `classes` of one of them (a right without `classes` allows every class), and the largest `limit` among these rights caps the file size; one of them without `limit` lifts that cap, whatever the order of the rights. The upload size of the class in the produce settings, or their general upload size if the class sets none, caps the size for every caller, also for one with a right without `limit`. Of the two caps the smaller applies, and `400 FileLimitExceeded` names it in `limit`: a right of 500 kB and a class of 100 kB refuse a file of 219 kB with `limit` `100KB`, a right of 20 kB and the same class one of 66 kB with `limit` `20KB`.

With `objecttype` and `column_id`, and `pool_id` for a new record or `object_id` for a stored one, the files are checked against the record they are for, as its save checks a new file in that column: an original needs an `asset_upload` right of the record for `column_id` that allows its class (`403 FileClassNotAllowed`), and the largest `limit` among these rights caps its size in place of the caller's other rights. This is checked for the names in `filenames` before the body is read, so a request with these names and a body with no part only runs the check and answers `[]`. Manual versions are not checked this way. A save still checks the file again, together with `create` or `write` and the mask, and refuses a class with the same `403 FileClassNotAllowed`. An upload into `collection` is checked the same way against the record its upload setting creates, see `collection`; `objecttype` sent with `collection` replaces that record.

The checks run in this order: read-only mode, the user and the upload right, the query parameters (with `produce_versions` of the manual versions), `collection`, the record of `objecttype` or of the upload setting of `collection` and the names in `filenames`, the body, then each part: manual version, filename and class, the right (with a record the record's), `custom_produce_configs`, reference, size. The parts are stored one after the other: when a part fails, the parts before it stay stored and the response is the error. Linking into `collection` runs after all parts are stored; when it fails, the files stay stored as well.

Differs from easydb 5: easydb 5 `eas/put` accepts a single file per request ("one request must not contain more than one file upload form field"); **fylr** accepts multiple files in one request (the `references` / `filenames` parameters are arrays). Also, easydb 5 reports a missing user as `400` ("not authenticated"); **fylr** rejects it with `401` (`UserRequired`).

### `POST /eas/put`

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas/put" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `PUT /eas/put`

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas/put" method="put" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
