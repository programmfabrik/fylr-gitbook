# /.well-known

**Discovery document**: a public document in the OpenID Connect discovery format that lists the OAuth2 endpoints of **fylr** and what they accept, so that clients can configure themselves.

**fylr** is an OAuth2 authorization server, not an OpenID Provider: it issues no `id_token`, and the `openid` scope is rejected with `invalid_scope` (see the `scope` parameter of `GET /api/oauth2/auth` and the scopes of `POST /api/oauth2/token`). User information is served by the `userinfo` endpoint against the access token. The document has no `jwks_uri`, no `id_token_signing_alg_values_supported` and no `token_endpoint_auth_methods_supported`; how a client authenticates at the token endpoint is described there.

Served at the server root (`/.well-known/openid-configuration`), not under `/api/v1`, and only on the web listener (the one `fylr.externalURL` points at): the API listener answers `GET` with its HTML start page and other methods with `400` `UnknownEndpointMethod`, the backend listener answers `404`. With a trailing slash the path is not this endpoint: `GET` returns the web app's start page, other methods `400` `UnknownEndpointMethod`. `/.well-known/oauth-authorization-server` is not served (`GET` returns the web app's start page). A request whose `Host` header is not the host and port of `fylr.externalURL` is answered with `308` and a `Location` on the external URL, path and query kept.

Every HTTP method returns the same document with status `200` (`HEAD` the headers only); a request body is ignored. A token, valid or not, is ignored as well: the document is the same for every caller. The response is `Content-Type: application/json` and carries no `Cache-Control` header (`cache_seconds` has no effect) and no CORS headers (`Access-Control-*`), not even for an `OPTIONS` preflight, so a script from another origin cannot read it in a browser.

### `GET /.well-known/openid-configuration` — Fetch the OpenID Connect provider metadata.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/.well-known/openid-configuration" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
