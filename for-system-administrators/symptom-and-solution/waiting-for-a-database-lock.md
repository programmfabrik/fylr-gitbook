---
description: >-
  A start, a request or a background job of fylr does not finish: the view
  pg_act shows which PostgreSQL session it waits for.
---

# Waiting for a database lock

## Symptoms

* fylr does not finish its start, for example while it updates the database to a new version.
* Requests or background jobs, such as the indexing, do not finish.
* In the view `pg_act`, a statement has the `wait_event_type` `Lock` and pids in `blocked_by`.

## Cause

A statement waits for a lock that another PostgreSQL session holds, and that session does not end.

The other session can belong to a fylr that is no longer running. Up to fylr 6.35, PostgreSQL went on running a statement after the fylr that sent it had stopped or crashed, until the statement ended by itself, and kept its locks until then. So a stopped fylr of an earlier version can hold back the start of the new version at an update. From 6.36, fylr sets `client_connection_check_interval` to 5 seconds on its connections: during a statement PostgreSQL checks every 5 seconds that fylr is still connected and ends the statement when it is not. The check needs PostgreSQL 14 or newer.

## Solution

### Find the blocking session

`pg_act` is a view in fylr's database on PostgreSQL; fylr does not create it on SQLite and CockroachDB. Connect to fylr's database, with the `docker-compose.yml` of the [Linux installation](../installation/linux-docker-compose/README.md):

```bash
docker exec -it postgresql psql -U fylr fylr
```

Elsewhere use `psql` with the connection of `fylr.db.dsn` in `fylr.yml`. Then list the sessions:

```sql
SELECT * FROM pg_act;
```

| Column | Content |
| ------ | ------- |
| `pid` | The process id of the session in PostgreSQL. |
| `datname` | The database of the session. `pg_act` lists the sessions of all databases of the PostgreSQL server. |
| `runtime` | How long the statement in `query` has been running; for a session that is not `active`, the time since its last statement started. |
| `state` | `active` while a statement runs. `idle` for a connection that waits for its next statement, such as the open connections of fylr, whose `runtime` can be long. `idle in transaction` for a session with an open transaction between two statements. |
| `wait_event_type` | What the session waits for: `Lock` for a lock that another session holds, `Client` for its client. Empty when it does not wait. |
| `blocked_by` | The `pid`s of the sessions the statement waits for, `{}` when it waits for none. |
| `query` | The statement; for a session that is not `active`, its last statement. |

`pid`, `wait_event_type` and `blocked_by` are in `pg_act` from fylr 6.36.

A session in `blocked_by` can be waiting itself, for example for the same lock, ahead in the queue. The session that holds the lock is at the end of the chain and waits for no other one:

```sql
SELECT * FROM pg_act
 WHERE cardinality(blocked_by) = 0
   AND pid IN (SELECT unnest(blocked_by) FROM pg_act);
```

Its `query`, `state` and `runtime` tell what it is, such as a statement that has been running for hours or a session `idle in transaction`.

### End the blocking session

End the session with its `pid`:

```sql
SELECT pg_terminate_backend(12345);
```

PostgreSQL rolls back the open transaction of that session and releases its locks, and the waiting statement goes on. If the session belongs to a running fylr, the request or background job that runs the statement gets an error. A database user that is not a superuser may end only its own sessions and those of roles it is a member of.
