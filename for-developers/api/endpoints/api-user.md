# /api/v1/user

Manage user accounts. The required rights differ per operation: listing and reading users need no system right, but a requester sees only the users the rules of **Visibility** in `GET /user` allow (reading the password hash via `include_password` requires `system.root`); deleting a user requires the `system.user` system right (or `system.root`); changing the password requires the `system.user.change_password` system right (or `system.root`).

Saving users (`POST`, `PUT`) is checked per user of the payload; the **Rights** of the `POST` operation list the rules.

A method without a route here (`PATCH /user`, `DELETE /user`, `POST`, `PUT` or `PATCH /user/{id}`, `POST /user/session`, `GET /user/change_password`) is answered with `400` `UnknownEndpointMethod`, not `405`.

### `GET /user` — List all users visible to the authenticated user.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/user" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /user` — Create or update one or more users.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/user" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `PUT /user` — Create or update one or more users (alias for POST).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/user" method="put" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /user/session` — Information about the current session.

#### Automatic groups

From **6.35.0** a user's `_groups` (in `GET /user/{id}` and after a `POST /user`) and the session's `groups` include the memberships that follow from the user's type — *all users*, *local users*, *LDAP users* and the like — marked `_automatic_auth` with the type `implicit`, so they stay distinguishable from a membership an administrator assigned and from one a group rule confers (`system`). Nothing is stored behind these entries; backups and the search index are unchanged, and a restore drops them again.

#### No access token

From **6.36.0** the session has no `access_token`. Up to 6.35 it repeated the token the request carried; a client knows its token from the [OAuth2](../oauth2.md) grant that issued it. An instance that connects to fylr 6.36 or later with the connector plugin needs fylr 6.35 or later.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/user/session" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /user/change_password` — Change the authenticated user's password.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/user/change_password" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /user/{id}` — Retrieve a single user by id.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/user/{id}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /user/{id}` — Delete a user by id.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/user/{id}" method="delete" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
