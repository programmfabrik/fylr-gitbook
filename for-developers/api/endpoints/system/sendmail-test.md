# /sendmail/test

Sends the test mail of **fylr** to one address to check the mail settings of the base config. A mail the server accepted answers `200` and writes an `EMAIL_SENT` event, a failure answers `400` `EmailSent` and writes an `EMAIL_SENT_FAILED` event. Their `info` carries the keys of the events of `POST /system/sendmail`, with `Template` `sendmail`, plus `User` and `UserID` of the caller.

Differs from easydb 5: the dedicated `system.sendmail` right grants this operation. In easydb 5 the equivalent `POST /api/v1/settings/sendmail` required "an authenticated session with the `system.root` privilege".

### `POST /system/sendmail/test` — This endpoint sends a test email to one mail address. The user needs the `system.sendmail` or `system.root` system right. After sending an email `EMAIL_SENT` or `EMAIL_SENT_FAILED` event is written.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/sendmail/test" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
