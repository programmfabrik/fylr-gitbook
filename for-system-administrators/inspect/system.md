---
description: >-
  The /inspect/system dashboard — re-index and purge the instance, and inspect
  the janitor, queues, execserver, backups, locations and runtime status.
---

# System

The **System** page (`/inspect/system/`) is the maintenance dashboard for a running instance. It surfaces the runtime state and hosts the two most consequential actions — **re-index** and **purge**.

{% hint style="danger" %}
Re-index and purge are **instance-wide**. In the browser (webapp port) they require `system.root`; on the backend port they need the instance's backend secret from fylr 6.36.0, and nothing before, so keep that port on a private network.
{% endhint %}

## Actions

### Re-index

Rebuilds the search index for every object from the database. Reachable as `GET /inspect/system/?reindex=1`; add `&blockFrontend=1` to put the instance into the `reindex` status until the new index is built and switched in: the web frontend and the API answer `503`, apart from the login, `/api/v1/settings`, `/api/v1/system`, `/api/oauth2` and, from 6.35.1, the file downloads of `/api/v1/eas/download`, and `/inspect/` stays reachable. From 6.35.1 a re-index that fails lifts the block again, and its `REINDEX_ERROR` event names the reason. Use it after a change that alters what is indexed (the release notes call these out) or to recover a corrupted index.

Without `blockFrontend` the re-index runs in the background and users can keep working, including creating, editing and deleting records; no change is lost. While it runs, fylr indexes every change into the new index, but searches still use the old one until the re-index is finished and the new index is switched in. Until then, new and changed records are not found by their new values, and filters and hit counts can be out of date. A record always shows its current state, as its content comes from the database, not from the index. The re-index also adds load, so the instance can respond more slowly. To keep users out for the whole run, start it with `blockFrontend=1`.

### Purge

`POST /inspect/system/purge` **permanently wipes all data** — objects, datamodel, users, configuration, everything. The button appears only when `fylr.allowpurge` and the base-config purge flag are both set; otherwise the endpoint answers `PurgeNotAllowed`. Through the webapp port it requires `system.root`. On the backend port it needs the instance's backend secret in the `X-Fylr-Backend-Secret` header from fylr 6.36.0, a request without it is answered `403`; before 6.36.0 it needs nothing there. There is no undo.

## Status & subpages

The dashboard also links the read-only runtime views:

| Subpage | Shows |
| --- | --- |
| `system/janitor/` | the clean-up janitor's state — file deletion, trash draining, idle-user archiving, and from 6.35 the next batch of orphaned terms and custom data, each runnable by hand (optionally with a `run_time` that the run treats as "now"); every section folds under its *Next batch* heading |
| `system/queues/` | the file and index job queues; from 6.36.0 the index queue counts its jobs by action as well as by type and status, lists the jobs of one action and says how many saves wait for an index worker to queue the records that show them (the `pre_index` actions, explained on the page) |
| `system/execserver/` | the execserver running inside this process, if it runs one ("This execserver"): its pool of slots with the fast reserve and the memory budget, each service with its `maxSlots`, learned class, mean runtime and memory, and the connected fylr servers with their callback URL check, parked wants and running jobs. Below that, this fylr's connections to the execservers in `fylr.execserver.addresses` — connected or not, host, slots, parked wants and jobs awaiting their receipt. The same as JSON: `system/execserver/broker/` and `system/execbroker/` |
| `system/topology/` | from 6.35: the whole installation on one live page — see [Fleet topology](#fleet-topology) below |
| `system/locations/` | the storage locations and their status |
| `system/backups/` | the on-disk backups |
| `system/console/` (+ `/stream`) | a live server-log console |
| `system/status/` | server statistics |

## Fleet topology

`/inspect/system/topology/` (from version 6.35) shows the whole installation on
one page: every fylr server, every execserver, the load balancer when there is
one, and the work moving between them — jobs running, jobs parked waiting for a
slot, what finished and what failed, with throughput and bytes moved. The page
streams over a websocket and updates itself; the same data is served as JSON at
`/inspect/system/topology/data`.

<figure><img src="../../.gitbook/assets/topology-fleet.png" alt="The topology page of a fylr installation with three servers, two execservers and a load balancer"><figcaption><p>Three fylr servers — two replicas and one of another installation — sharing two execservers, reached through one load-balanced address. The counters across the top are installation-wide; the lists below are the jobs running, finished and failed right now.</p></figcaption></figure>

Every box leads with its role — **fylr**, **fylr (other db)** for a fylr of
another installation that shares an execserver, **execserver**, **balancer /
proxy** for an address that spreads the connections over several execservers
(a load balancer, or a Kubernetes Service, also with a single pod) — and one
dot in its corner carries the colour
the legend in the header explains: white is the fylr serving the page, pink a
fylr on the same database, purple one on another database; an execserver is
green, yellow when busy, red when full with jobs waiting, grey when down or
unreachable. The same dot marks the chips in the server list and the cards.
Execservers are shown by their hostname, which stays the same across a
restart; the instance id, fresh with every process, stays next to
the address. An address nothing answers on is drawn as its own box, with the
error on its card. From version 6.36, an execserver behind a Docker port
mapping or another port-forward outside Kubernetes has no balancer box: it is
drawn as reached directly, and its card names the address fylr reaches it
through.


It is the page to open when the installation has more than one moving part:

* **Is every execserver actually connected?** An execserver that fylr cannot reach receives no work at all in 6.35 — there is no polling fallback that would eventually pick the job up.
* **Does a load-balanced address reach the whole fleet?** An address that several instances answer is shown as a balancer. A Kubernetes Service is shown as one even while only one pod is behind it, as the execserver tells fylr that it runs in Kubernetes.
* **Will the callbacks come back to the right process?** Every fylr registers the callback base it announces, and the execserver checks at connect time that the server answering it is the one that registered. A callback address pointing at a load balancer in front of several fylr replicas is reported here, at connect time, instead of failing later inside a job. The line between a fylr and an execserver is dashed while that check has no clean answer: grey as long as the execserver is still retrying — it waits out a fylr that is booting for up to ten minutes — and red once the check has failed. The reason is on the line's tooltip and on the fylr's card.

## See also

* [The /inspect Backend](README.md) — the console overview and auth model.
* [Files and version production](files.md) — the file queues in depth.
* [Backups & Restore](../backup.md).
* [Updating the execserver to 6.35](../installation/updating-the-execserver-to-6.35.md) — what the topology page is checking, and how to fix what it reports.
