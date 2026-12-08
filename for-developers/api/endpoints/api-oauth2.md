# /api/oauth2

OAuth2 **authorization endpoint** (RFC 6749 §3.1) for the authorization-code flow. It logs the end user in — by password, as guest, via LDAP or SAML, or with an action code — and redirects back to the client's `redirect_uri` with an authorization `code`, which the client exchanges at `POST /api/oauth2/token`.

Served at `/api/oauth2/auth` — **not** under `/api/v1`. No access token is needed; a browser calls it without one.

**Clients** come from two places:

* `fylr.yml` (`fylr.services.api.oauth2Server.clients`), among them `fylr-web-frontend`, the public client of the web frontend. Such a client without registered redirect URIs uses `<externalURL>/oauth2/callback`, the web frontend's callback.
* The base config (`oauth2` → `clients`): always confidential (a bcrypt secret), always allowed all scopes, with the redirect URIs of their table and no default.

A save of the base config (`POST /api/v1/config`) refuses a client with `400` `BaseConfigMap`, not savable (`save=ignore_errors` does not skip it), naming the first problem found:

* no name, a space before or after it, a character other than printable ASCII or a colon, the name `system-plugin-user`, the name of a `fylr.yml` client (such as `fylr-web-frontend`), or a name used twice;
* a redirect URI that is empty, no absolute URI, has a fragment, has no host (`http`, `https`), uses plain `http` where the authorization endpoint refuses it (see `redirect_uri` below), or is listed twice.

A section the save does not carry is not checked. A load of a stored base config logs the first problem and still uses the clients. A client stored by an older **fylr** under the name of a `fylr.yml` client is ignored: the `fylr.yml` client is used.

**`redirect_uri`** must be an absolute URL registered for the client, compared as an exact string (a trailing slash or an added query does not match). It may be omitted when the client has exactly one. For a loopback IP address (such as `127.0.0.1`) the port is ignored (RFC 8252); `localhost` must match exactly. Plain `http` is refused except for `localhost`, `*.localhost` and loopback addresses, unless **fylr** allows http redirects (`fylr.services.api.oauth2Server.allowHttpRedirects`).

The checks run in this order: `response_type`, `client_id`, `redirect_uri` (all `400`, see there), `scope` (a redirect with `error=invalid_scope`), `code_challenge_method` (a redirect with `error=invalid_request`), then the login.

### Session binding (anti-hijacking)

Since fylr 6.34.0, an access/refresh token issued to the browser via this endpoint is bound to the browser's long-lived, HttpOnly `fylr-browser-id` cookie (a "Stay logged in" cookie is bound the same way). That cookie must then accompany the `Authorization: Bearer` token on every API request; a token presented from a different browser — i.e. without the matching cookie — is rejected as invalid (`InvalidToken`), so a stolen bearer token on its own cannot be replayed. Binding is silent and always on.

**API clients are not affected:** a token obtained at `/oauth2/token` via the password or client-credentials grant is issued **unbound** when the request carries no `fylr-browser-id` cookie — such integrations keep working unchanged. A login whose token is consumed on a different origin than the fylr itself — a third-party OAuth client (a cross-origin `redirect_uri`) or a cross-server _webOnly_ frontend — is likewise issued an unbound token, since that origin's requests would not carry the cookie.

**The refresh is bound too.** Since fylr 6.34.4, `/oauth2/refresh` requires the cookie the session was bound to. Without it the refresh is rejected with `InvalidToken` instead of returning a new pair — a session that has lost its binding ends there rather than being renewed into an endless retry loop. Unbound sessions are unaffected, and a refresh presented together with the right cookie works as before. A client that meets `InvalidToken` should therefore discard the session and start a new login, not retry.

**A cross-site login does not re-identify the browser.** The `fylr-browser-id` cookie is `SameSite=Lax` and does not accompany a cross-site top-level POST — the assertion an [external identity provider](../../../tutorials/auth/) posts to `/api/saml/acs` is exactly that. Since fylr 6.34.4 such a request never mints a new browser id: the browser keeps the identity it already had, and the sessions bound to it survive the login. The same-site steps that follow the assertion carry the browser's own cookie and establish the identity for a browser that has none yet.

### `GET /oauth2/auth` — Begin an authorization request (interactive login).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oauth2/auth" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /oauth2/auth` — Submit the login form / authorization request.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oauth2/auth" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /oauth2/token` — Issue an access token.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oauth2/token" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /oauth2/revoke` — Revoke a token (logout).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oauth2/revoke" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /oauth2/introspect` — Introspect a token.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oauth2/introspect" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /oauth2/userinfo` — Get claims for the access-token user.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oauth2/userinfo" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /oauth2/userinfo` — Get claims for the access-token user (form POST).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oauth2/userinfo" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
