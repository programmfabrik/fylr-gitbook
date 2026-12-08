# /sendmail

Sends an email through the mail server of the base config (`email_server`). A mail the server accepted answers `200` and writes an `EMAIL_SENT` event, a failure answers `400` `EmailSent` and writes an `EMAIL_SENT_FAILED` event. The `info` of both events carries `Template` (empty), `To`, `Cc`, `Bcc`, `Subject` and `Attachments` (`Filename`, `ContentType`, `Size`, `Filesize`); the failed one also the `Error`, and no `Subject` when the base config `server_addr` has no port.

### `POST /system/sendmail` — This endpoint sends an mail using the fylr server infrastructure. The mail is composed as multipart mail with separate HTML and text bodies. The user needs the `system.sendmail` or `system.root` system right. After sending an email `EMAIL_SENT` or `EMAIL_SENT_FAILED` event is written.

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/system/sendmail" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
