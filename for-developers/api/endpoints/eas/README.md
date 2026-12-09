# /api/v1/eas

Fetch the [file](https://docs.fylr.io/for-developers/system-data-types/file) renderings for several files at once. The file `ids` are passed as a JSON array in the query; the response is a map keyed by file `_id`. Use `GET /eas/{fileId}` to address a single file.

A file is shown to a user with `system.root`, to its uploader, and to a caller who holds `asset_show` or `asset_download` on the original or on at least one of its versions through a record that uses the file and that the caller may read in a mask showing the file column. A version without rights management (the image version `small` in the default produce settings) counts for every such reader. One file the caller may not see fails the whole request with `403`.

A system file, one that a base config value, the `custom_data` or the `watermark` image of a pool, the `custom_data` of an objecttype, the `frontend_prefs` of a group, or the `custom_data`, `frontend_prefs` or `picture` of a user names, is shown with all its versions to these callers, in addition to `system.root` and its uploader. A file that several of them name is shown to the callers of each.

| file named by | shown to |
|---|---|
| a base config value in a section visible without login (`appearance`: logo, favicon, login background) | everybody, also a request without a token |
| a base config value of such a section in a parameter not shown without login (`unauthenticated_visible: false` in `GET /config/list`; `languages`: the synonyms file of a database language's analyzer) | every user |
| a base config value in another section without a required system right (`export`: XSLT) | every user |
| a base config value in a section that requires `system.config` (`publish`: collector logo) | users with `system.config` |
| the `custom_data` or the `watermark` image of a pool | users with `bag_read` on the pool |
| the `custom_data` of an objecttype | every user |
| the `frontend_prefs` of a group | users who may read the group (`bag_read`, which its members have) |
| the `custom_data`, `frontend_prefs` or `picture` of a user | that user (a version as `picture`: that version only) |

Without a signature, the download (`/eas/download`), the IIIF service (`/eas/iiif`) and the zoom tiles (`/eas/zoom`) follow these rules, with the asset right of the requested version.

There is no login gate: a request without a token, or with an invalid one, is anonymous. It gets the system files visible without login. For any other file it is served as the system user `deep_link`, with that user's rights, if `system.deep_link_access.enabled` is set, and rejected with `403` otherwise; `deep_link` counts as a user for the system files shown to every user. The endpoint answers in read-only mode.

Differs from easydb 5: easydb 5 requires an authenticated user on `GET /eas` ("The user must be authenticated."); **fylr** has no login gate here — a missing token is served as the anonymous `deep_link` user, and a denied request is `403` (`InsufficientRights`), never `401`.

Since fylr 6.35, the file URLs in the responses of `GET /eas`, `PUT`/`POST /eas/put`, `POST /eas/{fileId}`, `/eas/rput` and `/eas/produce` are signed like those of `/db` and search, so they load without an access token. `file_url_expire` sets the validity in days, `0` returns unsigned URLs. Since fylr 6.36, the signature is a path segment in front of the version (`/eas/download/<id>/<hash>/<signature>/<version>`) and a signed URL from `/eas` has no query; a parameter appended to it starts with `?`. To reach into a zip, append the path: `…/<signature>/original.zip/index.html`; relative links between the files of the zip keep the signature. The query parameter `x-fylr-signature` is still accepted.

Since fylr 6.36, `/eas/download` delivers every file in a Content-Security-Policy `sandbox`: a browser that opens an uploaded file as a page runs it in an origin of its own, without scripts. A file of a zip loaded into a frame of a fylr page, such as a page of a web DVD in its player, may run scripts, still in an origin of its own and without the user's session.

### `GET /eas/{fileId}` — Get information about a file. The file is shown if the caller holds `RIGHT_ASSET_SHOW` or `RIGHT_ASSET_DOWNLOAD` on the original or any version.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas/{fileId}" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /eas/{fileId}` — Change information about a file. The caller must be allowed to produce the file (its uploader, or a user with write access to a linked object).

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas/{fileId}" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /eas` — Get information about a file.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
