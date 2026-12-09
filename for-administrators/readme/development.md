---
description: >-
  In this section you will find helpful settings if you develop plugins or
  translate the frontend, for example.
---

# Development

## Localization

Specify Google Sheets with localization that should be loaded additionally to fylr.csv. This is very helpful, when you're working on the translation of FYLR. By enabling the localization you can see your translations instead of the current released translations.

### Activated

Enable/Disable loading of additional Google Sheets.

### Google Sheet

#### Key

Copy the key of the Google Spreadsheet that should be loaded. You can find the key in the sharing url.

#### GID

Copy the GID of the sheet that should be loaded. You can find the GID in the sharing url.

## Purge

### Allow /api/settings/purge

Define if the "purge" button should be enabled in /inspect/system to reset the whole fylr. Note that you may need to enable this in your `fylr.yml`:

```
fylr:
  # set to true to allow /api/settings/purge. dont use on production systems!
  allowpurge: true
```

### Delete files from storage locations

Define if the files should be deleted from the storage after the purge.

## Logging

Define the log level for the server, e.g. to get more or less information when developing plugins.

### Level

Each level also includes all the more severe levels above it — `info` for example also logs `warn` and `error` messages. The levels get more verbose from top to bottom.

| OPTION | DESCRIPTION |
| ------ | ----------- |
| empty  | No level is set here. The server uses the log level from its `fylr.yml` / command-line configuration (`info` by default). Leave empty on production systems. |
| error  | Only errors — something failed and needs attention. |
| warn   | Warnings and errors, but no regular operational messages. |
| info   | Normal operational messages plus warnings and errors. This is the usual default. |
| debug  | Detailed diagnostic messages on top of `info`. Useful when developing plugins or tracking down a problem. The log entry of a failing execserver command also lists the environment the command ran with, values included: configuration and credentials set as environment variables end up in the log. Every answered request gets a line, see [The `Response done` line](#the-response-done-line). |
| trace  | The most verbose level. Logs very fine-grained internal steps and produces a lot of output — use it only temporarily while diagnosing a specific issue. |

### Response timings

When enabled, the server additionally logs how long it took to answer requests. This is helpful when investigating slow responses, but it adds a log line per request, so leave it off in normal operation.

### The `Response done` line

At `debug`, the server logs a line `Response done` for every request it answers, with the time it took and the size of the answer. An answer with a status of 500 or higher is logged at `warn`, a successful answer to `/api/v1/event/poll/` only at `trace`.

```
2026-12-07 10:15:02+01 DBG Response done in 48.213417ms with 1.3 kB BackendID=SyzRaj Elapsed=48.213417 Env=api Method=GET Path=/api/v1/objecttype Query=access_token=ory_at_CCS...&format=short ReqBytes= ResBytes=1342 RunID=ANibqg Status=200 User=2 UserAgent="Mozilla/5.0 (X11; Linux x86_64)"
```

| FIELD | DESCRIPTION |
| ----- | ----------- |
| `Method` | The HTTP method of the request. |
| `Path` | The path of the URL. |
| `Query` | The query of the URL, its parameters sorted by name; only when there is one. The values of `token` and `access_token` are cut after 10 characters and end in `...`; the values of `password`, `new_password`, `set_password`, `secret`, `client_secret` and `action_code` are written as `...`. |
| `User` | The id of the user whose access token the request carries; only when the token is valid. |
| `UserAgent` | The `User-Agent` header of the request; only when there is one. |
| `ReqBytes` | The `Content-Length` header of the request, empty without one. |
| `Status` | The HTTP status of the answer; `-1` when the request was canceled, for example because the client closed the connection. |
| `ResBytes` | The size of the body of the answer, in bytes. |
| `Elapsed` | The time from the start of the request to the answer, in milliseconds. |
| `Env` | The port the request came in on: `webapp`, `webapi` (the API on the port of the web frontend), `api` or `backend`. |
| `RunID` | An id of the request, the same on every line the request logs. |
| `BackendID` | The id of the fylr process. |

`Query`, `User` and `UserAgent` are in the line from fylr 6.36. A request to the API through the port of the web frontend is logged twice, and only one of the two lines has `User`. With `addRemoteAddr` under `fylr.logger` in `fylr.yml` the lines of a request also have `RemoteAddr`, the address of the client; with `addHostname` every line has `Hostname`.

An answer with an error is also logged in a line of its own, usually at `warn`, a server error at `error`, with `status`, `path` and `query`. From 6.36 its `query` hides the same values as the `Response done` line.
