---
description: >-
  The /inspect/sqlquery console — run a read-only SQL query against the fylr
  database. Disabled by default.
---

# SQL Query

The **SQL Query** console (`/inspect/sqlquery/`) runs one SQL query against the fylr database and shows a page of its result. It is meant for diagnosing a problem, by people who know the fylr schema.

{% hint style="danger" %}
The console reads everything the database user of fylr may read: all of fylr's data, and for a PostgreSQL superuser more than that, such as files on the database server. Enable it only to diagnose a problem, with a database user that is not a superuser, and switch it off again afterwards.
{% endhint %}

## Enabling it

The console is **not registered** unless `fylr.debug.inspectEnableSqlQuery` is set to `true` in `fylr.yml`. On a normal instance the page does not exist. To switch it off, set it back to `false` and restart fylr.

Before you enable it, check that the database user in `fylr.db.dsn` is not a superuser. On PostgreSQL this answers `f` for a user that is not:

```sql
SELECT rolsuper FROM pg_roles WHERE rolname = '<user of fylr.db.dsn>';
```

In the [docker compose installation](../installation/linux-docker-compose/README.md#docker-compose), fylr connects as the user `fylr`, which the PostgreSQL container creates from `POSTGRES_USER` as a superuser; this answers `t` there:

```bash
docker compose exec postgresql psql -U fylr -c "SELECT rolsuper FROM pg_roles WHERE rolname = 'fylr'"
```

Leave the console off on such an instance. [Multiple fylrs in one Linux](../installation/linux-docker-compose/multiple-fylrs-in-one-linux.md) shows how a fylr gets a database user of its own that owns its database without being a superuser.

## Who can use it

* Through the webapp: users with the system right `system.root`.
* On the backend port: whoever sends the instance's backend secret, from fylr 6.36.0; before 6.36.0, whoever reaches the port.

See [Two ports, two auth models](README.md#two-ports-two-auth-models).

## What a query can do

The query runs in a read-only transaction, so it cannot change data or the schema. fylr wraps it as `WITH __q AS (<query>) SELECT * FROM __q`, adding `ORDER BY`, `LIMIT` and `OFFSET` for sorting and paging, so it has to be a statement that can stand inside `WITH`, usually a `SELECT`. A slow query still loads the database for every user of the instance.

## See also

* [The /inspect Backend](README.md) — the console overview and auth model.
* [`GET /inspect/sqlquery/`](../../for-developers/api/endpoints/api-inspect.md) — the console's JSON form in the API reference.
