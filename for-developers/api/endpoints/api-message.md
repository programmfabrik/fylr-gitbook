# /api/v1/message

Messages that administrators write for the users of **fylr**. The `webfrontend_type` of a message decides what **fylr** does with it:

* `null`: a **login message**. A login through `/api/oauth2/auth` stops at `/api/page/showMessage` for each login message addressed to the user that the user has not confirmed, one after another, lowest `_id` first. The page shows the `title`, the `message` and, when set, the `confirmation` text with a checkbox; the login goes on only when the user confirms. A login message is addressed to the user when all of these hold:
  * one of the user's groups is in its `_groups`, so a message without `_groups` reaches nobody;
  * its `client_ids` is empty or holds the `client_id` of the login;
  * the login is not before its `start_time` and not after its `end_time`.

A confirmation is per user. It counts until the next update when `confirm_every_version` is set, and for 60 seconds when `show_always` is set. The password grant of `POST /api/oauth2/token` issues tokens without showing login messages.
* `login_page`: listed in the footer of the server's HTML pages, such as the login form, with the `message` in a popover.
* `self_register`: listed on the self-registration form (`/api/page/register`), as a checkbox when it has a `confirmation` text.
* Any other value: stored and returned only. `POST /search` with `type: message` finds messages of every kind for every user.

`login_page` and `self_register` messages are listed by their kind alone: `_groups`, `client_ids`, `start_time` and `end_time` do not apply to them.

All operations require the `system.message` or the `system.root` system right, held by the user or one of its groups; a user who holds it sees and manages every message, also those addressed to groups it is not in — there is no per-user sender/recipient scoping.

Differs from easydb 5: the fields keep their names, `show_always` and `client_ids` are new, there is no `_owner` and `reference` is not unique. A login message is shown during the browser login instead of being listed in the `pending_tasks` of the session.

### `GET /message` — List all messages.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/message" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `POST /message` — Create or update one or more messages.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/message" method="post" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `PUT /message` — Create or update one or more messages (alias for POST).

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/message" method="put" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `GET /message/{id}` — Retrieve a single message by id.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/message/{id}" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `DELETE /message/{id}` — Delete a message by id.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/message/{id}" method="delete" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
