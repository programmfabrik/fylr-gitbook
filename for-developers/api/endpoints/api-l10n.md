# /api/v1/l10n

The static translations of **fylr** for one language, as `{<lang>: {key: text}}`: the server's texts, the texts of the enabled plugins and the names and labels **fylr** generates from the base config. The front end loads it for its UI language.

The endpoint needs no authentication and ignores any token sent with the request, valid or not: every caller gets the same body, and a rejected token is not answered with `401` here.

### `GET /l10n/static/{lang}.json` — Static UI translations for a language.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/l10n/static/{lang}.json" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /l10n/user/{version}` — Datamodel translations for a version.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/l10n/user/{version}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /l10n/user/HEAD` — Datamodel translations of the working copy (`HEAD`).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/l10n/user/HEAD" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /l10n/user/HEAD` — Update HEAD datamodel translations.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/l10n/user/HEAD" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
