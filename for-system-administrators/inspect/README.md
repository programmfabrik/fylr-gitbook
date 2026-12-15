---
description: >-
  /inspect is fylr's backend introspection and maintenance console — HTML
  dashboards and JSON dumps of the config, data model, objects, index, queues
  and system state, plus the home of several maintenan
---

# The /inspect Backend

`/inspect` is fylr's built-in **operations console**: a set of HTML dashboards and JSON dumps that show a running instance's configuration, data model, objects, search index, queues, sessions and system state — and that drive maintenance actions such as re-indexing, term recalculation and backup / restore.

## Two ports, two auth models

/inspect is reachable on two ports with very different access rules:

* **Backend port — the instance's backend secret.** From fylr 6.36.0 every request to the backend port (`fylr.services.backend.addr`) needs the instance's backend secret in the `X-Fylr-Backend-Secret` header; a user's token does not open it. Only `/`, `/healthz` and `/metrics` answer without the secret. fylr creates the secret at setup and keeps it in the database, in the system config `BACKEND_SECRET` (/inspect shows it masked); the webapp sends it when it proxies /inspect. Before 6.36.0 the backend port needs no secret, so keep it on a **private network** — never expose it publicly.
* **Webapp port — session + `system.root`.** The public webapp port reverse-proxies /inspect behind a session check: the user must hold the **`system.root`** right. The session comes from the browser login or from the access token of a root user, sent the same way as to `/api/v1`: `Authorization: Bearer <token>`, `X-Fylr-Authorization: Bearer <token>` or the `access_token` query parameter. A request without a valid session or token is redirected to `/login`, a user without `system.root` is refused.

So administrators, monitoring and tools use /inspect through the **webapp URL** with a `system.root` session or token:

```bash
curl -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" \
  https://fylr.example.com/inspect/system/status/
```

A tool that reads the backend port directly takes the secret from the instance's database:

```bash
SECRET=$(psql -X -qtA -d fylr -c "SELECT value FROM systemconfig WHERE key = 'BACKEND_SECRET'")
curl -H "X-Fylr-Backend-Secret: $SECRET" -H "Accept: application/json" \
  http://localhost:8081/inspect/system/status/
```

## HTML dashboards or JSON

Every dump renders an **HTML dashboard** by default, or returns **JSON** when the request sends `Accept: application/json` (or `?accept=application/json`). The JSON projection is whitelisted per page, so it may expose fewer fields than the HTML view — see [`/api/v1` → the /inspect endpoints](../../for-developers/api/endpoints/) for the documented JSON endpoints and their data.

## The home dashboard

Opening `/inspect/` shows the **instance overview**: the tools as tiles, then the details folded into sections: **Instance Info**, the **Database** (driver, version, size, roles), the **Indexer**, **Settings** and **System Config**, the **Index Names** in use, the connected **Backends**, the host **Environment** (shown when `fylr.debug.inspectShowEnvironment` is set) and the **Request Header**. A section opens and closes with a click on its heading, and the page remembers which ones are open. **From version 6.36.0** a click with Shift or Alt opens or closes all sections of the page, and the find of the browser also searches the closed sections and opens the one it finds a match in; this holds for every inspect page, the API documentation included. The find needs Chrome or Edge 102, Firefox 139 or Safari 26.2; in an older browser it searches the open sections only.

**From version 6.36.0** the tiles are grouped into **Sections** and **Utilities**, and any inspect page can be a **favorite**: a section, a single objecttype, user or file, or a page with its query. The star next to a page's title adds it; the favorites are a bar under the top bar of every inspect page. There a favorite is dragged to its place, renamed with a double click (or F2; an empty name brings back the page's title) and removed with the × it shows on hover. The browser remembers the favorites. The title of a sub page names its section, followed by the rest in grey, for example **Objecttypes** `ot_b`. The top bar of every inspect page names the instance, its version, the database with its size, the indexer and the number of connected backends; in 6.35 a card at the top of the home page showed these, together with the user the page renders for.

## The tools

Each tool is a page under `/inspect/<tool>/`. The ones with settings or actions worth explaining have their own page below; the rest are straightforward "browse the X" dumps.

### Data & model

| Tool                                                             | Shows                                                        | Page                          |
| ---------------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------- |
| `config`                                                         | the compiled base config                                     |                               |
| `datamodel`                                                      | objecttypes, masks, fields; **from version 6.35.0** a model explorer that draws them and what links them | [Datamodel](datamodel.md)     |
| `objects`                                                        | object dump — render an object against any datamodel version | [Objects](objects.md)         |
| `objecttypes`                                                    | objecttype list and per-type stats                           |                               |
| `files`                                                          | file-production state, filters and actions, IIIF viewer      | [Files](files.md)             |
| `collections`                                                    | the collection tree (paged, searchable)                      | [Collections](collections.md) |
| `pools`, `tags`, `transitions`, `publish`, `mappings`, `oai-pmh` | per-entity dumps                                             |                               |
| `terms`                                                          | the suggestion term list                                     |                               |
| `indexer`                                                        | search index, mappings, analyze                              |                               |
| `customdata`                                                     | custom-data-type values                                      |                               |

### Access & sessions

| Tool                                           | Shows                |
| ---------------------------------------------- | -------------------- |
| `users`, `groups`, `rights`, `presets`         | the ACL model        |
| `tokens`                                       | issued OAuth tokens  |
| `saml-sessions`                                | active SAML sessions |
| `events`, `messages`, `notifications`, `tasks` | per-entity dumps. **From version 6.35.0** an event that carries the job receipt of a produce or metadata run shows it under **Run** — the shell-quoted command line with a copy button, the arguments one per row, and stdout and stderr — and a task log links the event of each metadata recipe run as `event #<id>`. |

### System & maintenance

| Tool          | Shows / does                                                                     | Page                                        |
| ------------- | -------------------------------------------------------------------------------- | ------------------------------------------- |
| `system`      | reindex, purge, janitor, queues, execserver, topology, backups, locations, console, status | [System](system.md)                         |
| `migration`   | backup & restore in the browser                                                  | [Migration](migration.md)                   |
| `recalcterms` | rebuild the suggestion term list                                                 | [Term Recalculation](term-recalculation.md) |
| `sqlquery`    | a read-only SQL console (only when enabled)                                      | [SQL Query](sql-query.md)                   |
| `license`     | license info and the expiration-mail simulator                                   | [License](license.md)                       |
| `pages`       | render page / email templates                                                    | [Pages](pages.md)                           |
| `apidocs`     | the rendered API docs and the OpenAPI spec                                       | [API Documentation](api-documentation.md)   |

## Read-only vs mutating

Most /inspect routes are **read-only** dumps. The ones that change state are the System actions (`purge`, `reindex`), Term Recalculation, Migration (backup / restore) and the email test send; each is called out on its page. Before fylr 6.36.0 the backend port serves them without authentication, which is why it has to stay private there. The SQL Query console runs its queries in a read-only transaction, but reads all of fylr's data.

## See also

* [Architecture](../architecture.md) — where the backend sits among the services.
* [Backups & Restore](../backup.md) and the [Migration Tool](../migration/) — the CLI behind `/inspect/migration`.
