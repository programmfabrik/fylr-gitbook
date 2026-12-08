# /api/v1/plugin

The plugins enabled on this instance and their front-end assets. Every route on this page except `/plugin/extension/…` is public: no access token is required, and an invalid one is ignored.

**Bundles.** `bundle.js`, `bundle.css`, `bundle.html` and `bundle/l10n/{lang}.json` combine one asset of every enabled plugin that names it in its manifest's `webfrontend` section (the css, html and l10n concatenated, `bundle.js` as a loader that runs each plugin's script as a script of its own), dependencies before their dependents, otherwise in name order. A plugin that names a dependency that is not installed, not enabled or left out itself, or that is part of a dependency cycle, is left out of all four (`GET /plugin` still lists it). A file the `webfrontend` section names but the plugin does not ship is skipped: the bundle still answers 200 with the other plugins' assets (`bundle/l10n/{lang}.json` has `{"_error": …}` in its place), and installing such a plugin is not refused.

A bundle answers with `Cache-Control: no-cache, must-revalidate` and an `ETag` that is the current `X-Fylr-Cache-ID`, unquoted (`1791461271-33`), without the `-<host>` a trusted `Origin` adds to that header. A request whose `If-None-Match` is exactly the `ETag` gets 304 with an empty body; any other value, the same value in quotes too, gets the bundle. Saving a plugin through the manage API (enabling or disabling it, for instance) changes the cache id: the bundles are rebuilt and a disabled plugin's assets are gone.

### `GET /plugin` — List installed plugins.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /plugin/bundle.js` — Plugin JavaScript bundle.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin/bundle.js" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /plugin/bundle.css` — Concatenated plugin CSS bundle.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin/bundle.css" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /plugin/bundle.html` — Concatenated plugin HTML templates.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin/bundle.html" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /plugin/bundle/l10n/{lang}.json` — Concatenated plugin translations for a language.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin/bundle/l10n/{lang}.json" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /plugin/static/{plugin}/{path}` — Download a bundled static asset of a plugin.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin/static/{plugin}/{path}" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /plugin/extension/{plugin}/{path}` — Call a plugin-defined backend extension endpoint.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin/extension/{plugin}/{path}" method="get" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /plugin/extension/{plugin}/{path}` — Call a backend extension of a plugin with a request body.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/plugin/extension/{plugin}/{path}" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
