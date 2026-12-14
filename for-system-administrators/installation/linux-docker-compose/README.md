# Linux

How to install fylr on a linux server via docker compose

## Requirements

### Network

* A domain name (like **fylr.example.com**). Not just a subpath (like **example.com/fylr**).
* Either an HTTPS certificate. Or Port 443 or Port 80 for registering and renewing a certificate with letsencrypt. Or the decision to operate fylr with HTTP only (insecure for passwords etc.).
* No firewall software on the same linux. Firewall software tends to delete the firewall rules needed for docker to work at all. So firewalling should be done on a separate host.\
  To be precise: linux firewall scripts _can_ be crafted in a way to not interfere with docker, but we cannot recommend any firewall software package doing it reliably.
* If _we_ shall install fylr on _your_ server, also see [that page](if-we-install-on-your-server.md).

### Hardware

* 16 GB of RAM to get going. Add memory if you need to answer more than a few simultaneous requests, or to generate more than a few preview images simultaneously. With more than 16 GB, also raise the [memory settings of PostgreSQL](#postgresql-memory-settings).
* Start with 4 CPU cores and then adjust to your use case.
* amd64 Architecture, for this method.
*   **Storage**

    Circa two times the storage space of you assets. So if you want to manage 1 TB of assets with fylr, have _another_ 1 TB for preview images. If you tend to have big assets, you might need much less, as the previews then are much smaller in comparison to your asset files.\
    Add fast storage (SSD/NVME) for database and indices: 4% of what your assets need. So for 1 TB of assets have 40 GB. Most installations need a lot less than 4%.\
    The following also benefits from fast storage, especially during asset processing:\
    Ca. 100 GB for temporary file systems of containers and 40 GB for container images. (default `/var/lib/docker` and `/var/lib/containerd`, we tend to change both of these to `/srv/`)
*   **Network Storage**

    At most, put assets, previews and database dumps on network storage. Do not put other data on network storage as features may collide (e.g. overlay file system by docker).\
    If you use network storage then we recommend the NFS protocol.\
    CIFS can also work, but we have seen performance problems on some Windows servers without remedy and even data corruption - thus we do not support CIFS/SMB. Also NFS on a Windows server has been observed to have poor performance compared to Linux servers.

### Software

* The below mentioned containers are linux containers, so you need a linux server or linux virtual machine.
* fylr requires a running container engine. In this instructions, we use docker. So install docker according to its documentation: [how to install docker](https://docs.docker.com/engine/install/#server).
* We are regularly testing fylr with PostgreSQL 17. Customers with problems and PostgreSQL 14 (or even earlier versions) may be asked to upgrade PostgreSQL first.

The following commands assume a Debian or Ubuntu server and a bash shell.

* Get docker compose to use our provided example. Apparmor is required for docker in newer Debian and Ubuntu Versions:

```bash
apt-get install docker-compose-plugin apparmor
```

* currently (2023-06), docker needs a restart before it is really up and running:

```bash
systemctl restart docker.service
```

* Memory setting needed for the indexer: (opensearch or elasticsearch)

```bash
echo "vm.max_map_count=262144" >> /etc/sysctl.d/99-memory_for_indexer.conf
sysctl -p /etc/sysctl.d/99-memory_for_indexer.conf
```

* Indexer developers strongly recommend to disable swap. If you do not want to disable it on the whole system, at least make sure that the index does not use swap. We recommend to disable swap globally.

## Installation

Let us assume that you will install fylr in `/srv/fylr`:

```bash
mkdir /srv/fylr ; cd /srv/fylr
```

Create the following directories for the persistent data:

```bash
mkdir -p config/fylr postgres assets backups sqlbackups indexer migration
chown 1000 assets backups indexer migration
chown  999 postgres sqlbackups
```

The download is done below, with `docker compose`

## Configuration

We suggest that you use our example configuration as a starting point:

```bash
curl https://raw.githubusercontent.com/programmfabrik/fylr-gitbook/main/_assets/fylr.yml -o config/fylr/fylr.yml
```

Edit `config/fylr/fylr.yml` and replace strings with `EXAMPLE`.

If unsure about wasting your quota with letsencrypt, start with `useStagingCA: true`. A staging certificate will not be enough, though. Even some components of fylr will not trust each other. So do not use the frontend without a valid certificate (`useStagingCA: false`).

## Download

### docker compose

Much of the setup is encapsulated in a yaml file for docker compose. Get it like this:

(We still assume that you are in the `/srv/fylr` directory.)

```bash
curl https://raw.githubusercontent.com/programmfabrik/fylr-gitbook/main/_assets/docker-compose.yml -o docker-compose.yml
```

In `docker-compose.yml`, replace EXAMPLE with some string to make a better password. But this is not as critical to security as "password" sounds, because OpenSearch cannot be reached directly, in this setup. Still, the password has to be good enough for OpenSearch to accept it or else it will not start.

Get the `maintain` script and let it pull the container images. It pulls the image of fylr by the digest of its release record, see [How maintain updates fylr](#how-maintain-updates-fylr):

```bash
curl https://raw.githubusercontent.com/programmfabrik/fylr-gitbook/main/_assets/maintain -o maintain
chmod a+x maintain
./maintain pull
```

Then, use `docker-compose.yml` like this:

```
docker compose up -d postgresql opensearch ; docker compose logs -f opensearch
```

`Ctrl` + `c` stops the display of new messages. We suggest you stop checking new messages when OpenSearch is done with its startup. Either when it quiets down or when you catch the message `Cluster health status changed` \[...] `reason: [shards started`.

So now postgres and OpenSearch are running.

Start fylr, with the image `maintain pull` has pulled:

`docker compose up -d fylr; docker compose logs -f fylr`

fylr outputs `INF 🤓 FYLR started`\[...] when it managed to start and the Web-Frontend is online. Again, `Ctrl` + `c` stops the display of new messages.

We recommend to set `restart: always` for fylr in `docker-compose.yml` and restart fylr with:

```bash
docker compose up --force-recreate --no-deps -d fylr
```

From fylr 6.36.0, fylr gets the stop signal itself and uses the stop timeout of the container to finish running requests and execserver jobs (`drainTimeoutSec`, 20 seconds by default) before it exits. The `docker-compose.yml` above gives it 30 seconds with `stop_grace_period`; with `docker stop`, pass the time with `-t 30`.

### Result

You can now surf to your fylr webfrontend.

Default login is `root` with password `admin`. Please replace with a secure password: Click on `root` in the upper right corner.

### automate SQL dumps and update installation

To have consistent and complete snapshots of your SQL data, and to keep fylr up to date, we strongly recommend a cron job with the `maintain` script from above, like `/etc/cron.d/fylr-sql-backup-and-update`:

```
#MAILTO=you@example.com
PATH=/bin:/usr/bin:/usr/local/bin:/sbin:/usr/sbin

#m h  dom m dow user command

43 3  *  *  *  root /srv/fylr/maintain backup && /srv/fylr/maintain update

35 4  *  *  7  root /srv/fylr/maintain cleanup
```

With this setup you will find nightly sql dumps and pg\_dump's log files in `/srv/fylr/sqlbackups`.

Log files of the cron job will go to `/var/log/fylr-maintain.log`.

You can change the maintain script's config in `/etc/default/fylr`, using bash syntax.

### How maintain updates fylr

`maintain update` does not pull the fylr image by what its tag points to in the registry. Every tag of fylr from 6.35.3 on, such as `latest`, `v6` or `v6.35.3`, has a release record: a small file that names the digest of each of the tag's images. The release records are published in another place than the images, at [\_assets/releases](https://github.com/programmfabrik/fylr-gitbook/tree/main/_assets/releases). `maintain update` reads the release record of the tag in your `docker-compose.yml`, pulls the image with exactly that digest, which docker checks the download against, and gives it the tag here on the host. Your `docker-compose.yml` stays as it is.

For this, the host must reach `raw.githubusercontent.com`. Behind a proxy, add `export https_proxy=http://proxy.example.com:3128` to `/etc/default/fylr`.

When `maintain` cannot get the release record, the tag has none, or the registry does not have the image the record names, fylr is not updated and keeps running its current version. The error is in the mail of the cron job and in `/var/log/fylr-maintain.log`.

* Use `/srv/fylr/maintain update` or `/srv/fylr/maintain pull` to update, not `docker compose pull`, which pulls by the tag.
* A tag without release records, such as `main` on a test system or a release before 6.35.3, is pulled by its tag when you name it in `/etc/default/fylr`: `UNVERIFIED_TAGS="main"`.
* To go back to an older release on purpose: `MAINTAIN_ALLOW_DOWNGRADE=1 /srv/fylr/maintain update`.

The script does not update itself. A release can need a newer `maintain` than the one you have. Then the script stops updating fylr and says in the mail of the cron job, and at every call, that it is deprecated. Download the current script as shown above; your settings in `/etc/default/fylr` stay.

## PostgreSQL memory settings

The `docker-compose.yml` above starts PostgreSQL with memory settings for a host with 16 GB of RAM, on which PostgreSQL shares the memory with OpenSearch and fylr:

```
-c shared_buffers=2GB
-c effective_cache_size=6GB
-c work_mem=64MB
-c maintenance_work_mem=256MB
```

PostgreSQL does not adapt these values to the host. If the `command` of the `postgresql` service in your `docker-compose.yml` has no line for `shared_buffers`, PostgreSQL runs with 128 MB, whatever the size of the host and of the database. Add the lines above then.

### Values for a larger host

| Setting                | Meaning                                                                                                                                                                              | Value                                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `shared_buffers`       | The memory PostgreSQL reserves as its own cache of tables and indexes.                                                                                                               | About 1/8 of the RAM, as long as PostgreSQL shares the host with OpenSearch and fylr. On a host that runs PostgreSQL only: 1/4 of the RAM.    |
| `effective_cache_size` | The size of the cache the query planner assumes for a query: `shared_buffers` plus the file cache of the operating system. It reserves no memory.                                    | About three times `shared_buffers`.                                                                                                           |
| `maintenance_work_mem` | The most memory one maintenance operation uses, such as `VACUUM`, `CREATE INDEX` or the restore of a dump. Each of the up to three autovacuum workers may use as much.               | 256 MB with 16 GB of RAM, 512 MB with 32 GB, 1 GB from 64 GB.                                                                                  |
| `work_mem`             | The most memory one sort or hash step of a query uses before it writes temporary files. One query can have several such steps, and every connection runs queries of its own.         | Stays at 64 MB.                                                                                                                               |

For example:

| RAM of the host | `shared_buffers` | `effective_cache_size` | `maintenance_work_mem` |
| --------------- | ---------------- | ---------------------- | ---------------------- |
| 16 GB           | `2GB`            | `6GB`                  | `256MB`                |
| 32 GB           | `4GB`            | `12GB`                 | `512MB`                |
| 64 GB           | `8GB`            | `24GB`                 | `1GB`                  |

`docker-compose.yml` does not set `random_page_cost`, because the right value depends on the storage. PostgreSQL's default is 4, which fits hard disks. If the database is on SSD or NVMe storage, add `-c random_page_cost=1.1`: the query planner then uses an index more often.

### Change the values

Edit the lines in the `command` of the `postgresql` service in `docker-compose.yml`. PostgreSQL reads them when it starts, and `shared_buffers` cannot be changed while PostgreSQL runs. Stop fylr, let docker compose create the PostgreSQL container again with the new values, and start fylr:

```bash
docker compose stop fylr
docker compose up -d postgresql
docker compose start fylr
```

A value in `docker-compose.yml` wins over the same setting in `postgresql.conf` and over `ALTER SYSTEM`, so change these settings here and not in the database.

### Check the active values

```bash
docker exec postgresql psql -U fylr -c "SELECT name, current_setting(name) AS value, source FROM pg_settings WHERE name IN ('shared_buffers', 'effective_cache_size', 'maintenance_work_mem', 'work_mem', 'random_page_cost') ORDER BY name"
```

```
         name         | value |    source
----------------------+-------+--------------
 effective_cache_size | 6GB   | command line
 maintenance_work_mem | 256MB | command line
 random_page_cost     | 4     | default
 shared_buffers       | 2GB   | command line
 work_mem             | 64MB  | command line
```

`source` is `command line` for a value that comes from `docker-compose.yml`.

## Keep log messages

The most important step, to not throw away log messages with each container re-creation, is already done: the above downloaded `docker-compose.yml` uses `logging:` `driver: journald`.

To access them later:

```
journalctl CONTAINER_NAME=fylr --since "2026-01-13 15:00" --until "2026-01-13 17:00"
```

You _additionally_ can tune [journald](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html) to your use case.

As an example, we do:

```
mkdir /etc/systemd/journald.conf.d
vi /etc/systemd/journald.conf.d/local_limits.conf
```

and in `local_limits.conf`:

```
[Journal]
# do not fill the entire disk. Needs SystemMaxFileSize to not be 0
SystemKeepFree=10G
# rotate files after ...
MaxFileSec=1day

# Generous other limits, so not much can be lost:

# Increase SystemMaxUse/MaxRetentionSec if you have lots of space in /var/log/journal.
SystemMaxUse=10G
# keep for ...
MaxRetentionSec=2month
# NOTE: SystemMaxFileSize=0 does NOT mean "unlimited":
# instead it rotates every ~0.5 MB and also disables the SystemKeepFree
# check (that check only runs once a file grows past 512 KiB).
SystemMaxFileSize=100M
# More than 7168 files would be written but then ignored when showing logs.
SystemMaxFiles=7000
# rate limits: upstream defaults. per unit and per priority class; the kernel
# is exempt. effective burst is scaled up by log2(available space).
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

Load the changes:

```
systemctl restart systemd-journald.service
```

Aspects to consider if your logs need to be 100% reliable (usually overkill)

* hardcoded maximum file size is capped to 4G in compact mode (which is enabled by default), source: [https://www.freedesktop.org/software/systemd/man/journald.conf.html](https://www.freedesktop.org/software/systemd/man/journald.conf.html)
* this is using the default “blocking” mode

## Troubleshooting

* `docker compose` needs to be executed in the directory with the `docker-compose.yml`.
* When docker cannot start containers with errors referring to `shim, OCI, apparmor`:\
  Try `apt-get install apparmor apparmor-utils; systemctl restart docker`
* When the indexer does not work, make sure you used `sysctl` as shown above.

Many messages can be safely ignored, see [here](../../symptom-and-solution/log-messages-that-can-be-ignored.md).

Incase of trouble with reachability, network, redirects:

* If you set your firewall rules to Allow, does the problem (e.g. `400 Bad Request`) go away?
* Does your network use a private IP range that overlaps with docker networks?
* Ubuntu may use `ufw` as Firewall, but there are problems in combination with docker. Consider to use `shorewall` > 5.0.6 instead (https://shorewall.org/Docker.html).\
  Or **restart docker** (not just fylr) after changing your firewall. This **re-creates docker's firewall rules**.

In case assets are not processed / previews are not generated:

* Surf to [https://your-fylr-domain/inspect/files](https://your-fylr-domain/inspect/files) (replace domain) and login as root. Look for status: `failed` and `error`. Click on the IDs and e.g. `Show details` to search for error messages.

If the indexer plugin `analysis-icu` is not installed you will get errors like:

> Unable to create index "..." error="Unknown char\_filter type \[icu\_normalizer]

### More messages for debugging

```
fylr+:
  logger+:
    # trace, debug, info, warn, error, fatal, panic
    # defaults to "info"
    level: "debug"
```

## Further reading

* [multiple fylrs in one linux](multiple-fylrs-in-one-linux.md)
* [migrate a whole fylr into another](https://github.com/programmfabrik/fylr-install/blob/main/docker/further-reading/migrate-fylr-2-fylr.md)
* [Import an easydb into fylr](https://github.com/programmfabrik/fylr-install/blob/main/customization/restore-easydb5.md)
* [Use a customized Web-Frontend](https://github.com/programmfabrik/fylr-install/blob/main/customization/webfrontend.md)
