# /api/v1/oai

[OAI-PMH](https://www.openarchives.org/OAI/openarchivesprotocol.html) endpoint. Implements the Open Archives Initiative Protocol for Metadata Harvesting (version 2.0) so external harvesters can pull metadata from **fylr**. The protocol uses a single URL with a `verb` query parameter and returns XML. Only `GET` and `HEAD` are served; a `POST` (which OAI-PMH allows) is answered with `400` `UnknownEndpointMethod`.

Must be enabled in the base config (`fylr.oai_pmh.enabled = true`), otherwise every request returns HTTP 400 with `code: OAIpmhNotEnabled` in a JSON error envelope, whatever the token. This is checked first, before every parameter, and on every request: a base config change applies to the next request.

**Response document.** A `text/xml; charset=utf-8` document with the root element `<OAI-PMH>`, which declares `xmlns` (`http://www.openarchives.org/OAI/2.0/`), `xmlns:xsi` and `xsi:schemaLocation`, and with `metadataPrefix=oai_dc` on any verb also `xmlns:oai_dc` and `xmlns:dc`. `xsi:schemaLocation` names the OAI-PMH namespace and its schema; for `GetRecord` and `ListRecords` with an `xslt-…` format it adds the namespace and the schema of the format's XSLT row, where the row sets them. It holds `<responseDate>`, the current time in UTC to the second (`YYYY-MM-DDThh:mm:ssZ`), then `<request>`, which holds the base URL (as `baseURL` of `Identify`) and whose attributes echo the arguments `verb`, `identifier`, `resumptionToken`, `from`, `until`, `set` and `metadataPrefix` of the request (never `limit` or `offset`); a request with a `resumptionToken` echoes `verb` and the token, not the `from`, `until`, `set` and `metadataPrefix` the token carries. Then the element named after the verb or an `<error>`. An error response holds `<responseDate>` and `<request>` as well; for a `badVerb` or `badArgument` error `<request>` holds the base URL only, without attributes.

**Errors.** Protocol-level errors are returned inside the XML response body as an `<error code="…">message</error>` element, the message its only content, AND carry the matching HTTP status: `badArgument` / `badVerb` / `cannotDisseminateFormat` / `badResumptionToken` → 400, `idDoesNotExist` / `noSetHierarchy` → 404, internal failures (`internalServerError`) → 500. Only a successful harvest is `200 OK`, also a `ListIdentifiers` or `ListRecords` harvest that selects no record: an empty list element, never `noRecordsMatch`. The request is checked in this order, the first failing check answers:

1. `fylr.oai_pmh.enabled` (JSON `OAIpmhNotEnabled`)
2. `event.info`, when given, is a JSON object or `null` (`badArgument`)
3. no argument is sent more than once (OAI-PMH 3.6), also not with the same value: `verb` (`badVerb`, naming the values), then `identifier`, `metadataPrefix`, `from`, `until`, `set`, `resumptionToken`, `limit`, `offset` and `event.info` (`badArgument` `<argument> must not be repeated`); other query arguments are ignored
4. `resumptionToken`: only with `ListIdentifiers`, `ListRecords` and `ListSets` (`badArgument`), then its own checks
5. `offset` is an integer and not negative (`badArgument`)
6. `metadataPrefix`, when given, is a published format (`cannotDisseminateFormat`)
7. `verb` (`badVerb`); `metadataPrefix` present for `GetRecord` and `ListRecords` (`badArgument`)
8. `GetRecord`: `identifier` present (`badArgument`) and naming a readable record (`idDoesNotExist`)
9. `limit` is an integer (`badArgument`)
10. the checks of the verb

**Users and rights.** The endpoint requires no rights and accepts anonymous requests: when no user can be derived from the session — no token, or a token that is rejected, such as an unknown or a revoked one (which endpoints that require a user answer with `401` `InvalidToken`) — the built-in `system:oai_pmh` user is used, so what an anonymous harvester gets is governed by the rights of that user. A valid token runs the request as its own user, with that user's rights only. There is no read-only-mode guard. A `ListRecords` or `GetRecord` harvest logs an `OBJECT_DOWNLOAD` event per record (see `event.info`; written in a background transaction, not for `HEAD`), but the request itself runs in a read transaction — nothing else is persisted.

### `GET /oai` — OAI-PMH protocol entry point.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oai" method="get" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}

### `HEAD /oai` — HEAD on the OAI-PMH endpoint.

{% openapi src="../../../.gitbook/assets/fylr-openapi.yml" path="/oai" method="head" %}
[fylr-openapi.yml](../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
