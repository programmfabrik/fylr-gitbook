---
description: >-
  This page describes the process of migrating data into fylr instances using
  the /inspect/migration page in fylr
---

# Migration

The migration using the `fylr backup` and `fylr restore` commands can also be performed in the inspect page for migrations (open `<fylr url>/inspect/migration/` in the browser). This provides a graphical overview to run these commands.

The source instance for the backup can be any **easydb5** or **fylr** instance, even the current **fylr** instance. The same is true for the target instance of the restore, this can be the same **fylr** instance.

The following example shows how a backup with the name _"example"_ would be migrated from server _"http://example.fylr.xyz"_ to server _"http://target.fylr.xyz"_.

The backup and restore processes are performed in the background. They run on the server and are independent of the browser window. The progress can be checked by opening the status page of a backup / restore process (see below).

## Backup

This uses `fylr backup` to create a backup on the **fylr** instance. Not all parameters can be set here. Some parameters are automatically set with a useful default.

See also: [Backup Parameters](../migration/backup.md#parameters)

### Parameter settings

#### Name of backup

* choose a name to identify the backup
* This sets `--dir example/`

#### URL of server

* URL of the source server **without** API base endpoint
* This sets `--server 'http://example.fylr.xyz/api/v1/'`
* From fylr **6.36.0**, a URL with HTTP Basic Auth credentials is passed in the environment instead, as `FYLR_CLI_SERVER`

#### Login

* Username in the source instance
* This sets `--login root`

#### Password

* Password in the source instance
* This sets `--password '12345'`; from fylr **6.36.0** it is passed in the environment instead, as `FYLR_CLI_PASSWORD`

#### Backup chunk size

* Select the batch size for GET requests
* Choose between: `10`, `25`, `50`, `100`, `500`, `1000`
* This sets `--chunk-size`

#### Include object history

* If set, the backup will include all versions of an object
* With this option, the full changelog of an object will be available after restore
* This option is enabled by default
* This sets `--all-versions true`

#### Include soft-deleted objects

{% hint style="info" %}
This parameter is available in fylr from version **6.33.0**.
{% endhint %}

* If set, objects that are soft-deleted in the source are included in the backup as top-level entries (in their soft-deleted state)
* Links pointing at soft-deleted targets are always written to the backup as a `lookup:_id` wrapper carrying `_latest_version_deleted_at`; this option only controls whether the target object itself rides along
* Pair with the restore-side _"Include links to soft-deleted objects"_ for a faithful round-trip
* This sets `--include-deleted true`

#### Include events

* If set, all events from the source are included in the backup
* If not set, the backup of events is skipped
* This sets `--include-events`

#### Include Files

{% hint style="info" %}
This parameter is available in fylr from version **6.34.0**.
{% endhint %}

* A selector controlling how file bytes are stored in the backup:
  * _URLs only (do not pack)_ — only the file **URLs** are stored; the bytes are fetched from the source during the restore, so the source must stay reachable
  * _Originals_ — pack each file's **original** bytes into the backup directory (`files/<id>/…`), making the backup self-contained and byte-for-byte; renditions are regenerated on the target during the restore
  * _Originals + versions_ — also pack the renditions, so that a restore with _Copy file preview versions_ uploads them from the backup byte-identical instead of regenerating them
* Files kept on the remote (_leave_) are never packed; their real upstream URL is preserved instead
* This sets [`--include-files`](../migration/backup.md#include-files)

#### OAuth2

* Select only if the source instance uses OAuth2
* **easydb5** does not use OAuth2
* this enables the following options:
  * _OAuth2 Client Id_
    * Client Id of the source instance
    * This sets `--client-id fylr-web-frontend`
  * _OAuth2 Client Secret_
    * Client Secret of the source instance
    * Leave empty if the source instance is public
    * This sets `--client-secret foo`; from fylr **6.36.0** it is passed in the environment instead, as `FYLR_CLI_CLIENT_SECRET`

#### Allow Insecure Connection

{% hint style="info" %}
This parameter is available in fylr from version **v6.14.0**.
{% endhint %}

* If set, the certificate check for the connection to the source instance is skipped

{% hint style="warning" %}
Only use this option if you can trust the remote server!
{% endhint %}

#### Purge or Continue

* **Purge**
  * The existing backup folder is purged and a new backup process is started
  * This sets `--purge`
* **Continue**
  * A previous backup process is continued
  * This sets `--continue`

#### Email

* Comma separated list of email addresses
* After the backup has finished, an email is sent to these addresses, with the status (done or the error), the command that was run and a link to the status page of the backup
* The field is disabled if no email server is configured in the base config
* This is not a parameter of `fylr backup`, the email is sent by the **fylr** server that runs the command

#### Max Parallel

* Number of parallel workers for the backup
* Choose between: _All CPUs_ (the default), `1`, `2`, `4`, `8`, `12`, `16`, `24`, `32`, `48`
  * _All CPUs_ uses as many workers as the server that runs **fylr** has CPUs; the form shows this number in brackets
* More workers put more load on the source instance. Use half or less of the available CPUs, so that the source instance stays usable during the backup
* This sets [`--max-parallel`](../migration/backup.md#max-parallel), _All CPUs_ sets `--max-parallel 0`

{% hint style="info" %}
The form preselects _All CPUs_. The command line `fylr backup` uses `--max-parallel 1` if the parameter is not given.
{% endhint %}

### Fixed parameters

The following parameters are set in the background:

```
  --compression 9            \
  --log 'example/backup.log'
```

### Progress

Click on **Backup** to start the backup process in the background. To see the progress of the backup, select the backup in the overview **List of backups**. This opens a page where you can see the status and the backup log. The generated payloads are listed under the log. When the backup was made with **Include Files**, the packed `files/` directory is shown here too — click into the nested folders to browse the stored file bytes.

You can also access this page directly under `<fylr url>/inspect/migration/<backup name>`, so in this example under `<fylr url>/inspect/migration/example`.

## Restore

After a backup was finished, it can be restored to a target **fylr** instance.

This uses `fylr restore` to upload the payloads to the **fylr** instance. Not all parameters can be set here. Some parameters are automatically set with a useful default.

See also: [Restore Parameters](../migration/restore.md#parameters)

### Parameter settings

#### Backup

* Select one of the backups
* This sets `--manifest 'example/manifest.json'`

#### URL

* URL of the target server **without** API base endpoint
* This sets `--server 'http://target.fylr.xyz/api/v1/'`
* From fylr **6.36.0**, a URL with HTTP Basic Auth credentials is passed in the environment instead, as `FYLR_CLI_SERVER`

#### Login

* Username in the target instance
* This sets `--login root`

#### Password

* Password in the target instance
* This sets `--password '12345'`; from fylr **6.36.0** it is passed in the environment instead, as `FYLR_CLI_PASSWORD`

#### File Mode

* Method used to upload files, leave empty to not upload files (this is the default)
  * _Copy files from source (through browser) - `put`_
  * _Copy files from source (via server) - `rput`_
  * _Use files from source - `rput_leave`_
    * The target server stores remote URLs, no data is copied to storage
    * Use `rput_leave` to not copy files to the restored instance if you want to only test a migration quickly
* This sets `--file-api rput`

#### File Version

* Set a version which will be used as the new original version in the restored instance
  * _original_ (the original asset, no version. This is the default)
  * _preview_
  * and other version names (depend on configurations)
* If you are not using `rput_leave` use a small version like `preview` to save disk space and process more quickly
* This sets `--file-version original`

#### Copy file preview versions

* Enable this checkbox to not produce local preview versions, but instead copy the source versions (via `put` or `rput`)
* If you are using `rput_leave`, the source version is linked as URL
* This sets `--upload-versions`

{% hint style="info" %}
When you restore a backup that was made with **Include Files**, the packed original bytes are uploaded from the local backup directory automatically. Renditions still follow _Copy file preview versions_: enable it to upload them (from the backup if it was made with _Originals + versions_, otherwise from the source), leave it off to have the target regenerate them. For an _Originals_-only backup _Copy file preview versions_ cannot be used — the renditions are not packed.
{% endhint %}

#### Rename Versions

{% hint style="info" %}
This parameter is available in fylr from version **6.33.0**.
{% endhint %}

* Rename file versions (renditions) as objects are uploaded into the target instance — useful when the source uses different version names than the target (e.g. `video.1920p` → `1080p`)
* The form shows a table with three columns: _File class_, _Source version_, _Target version_; a new empty row is appended automatically as soon as the last one is filled
* Leave _Target version_ empty to remove the version on the target
* When a backup is selected, the table is pre-populated from the restore parameters used on the previous run
* On submit, the rows are serialized into `--rename-versions <cls>.<version>:<new version>,...`

See: [renaming renditions during migration](../migration/renaming-renditions-during-migration.md)

#### File URL Validity (days)

{% hint style="info" %}
This field is available in fylr from version **6.35.0**. It replaces **Access Token for file URLs**, which is removed together with the `--file-api-access-token` parameter behind it.
{% endhint %}

Offered on the **backup** form, not the restore form. During the backup **fylr** adds a signature parameter to the file URLs (`x-fylr-signature`), and that signature is what lets the restore's target fetch the bytes from the source without a session of its own. This field says how long it stays valid — 365 days if left empty.

The horizon is fixed when the backup runs and cannot be extended afterwards. Once it has passed, the restore refuses the backup before it touches the target; take a new backup, or use **Include Files** so the bytes travel inside the backup and never expire.

This sets `--file-url-expire-days <days>`

#### Chunk size

* Select the batch size for POST requests
* Choose between: `10`, `25`, `50`, `100`, `500`, `1000`
* This sets `--chunk-size`

#### Include Password

* Enable this checkbox to include user password hashes
* If this option is `true`, the restore tool checks if there is at least one user where a password hash is present
* This sets `--include-password`

#### Include events

* If set, all events which have an event type that is known by fylr are restored
* This means if there are unknown events in the backup (from easydb5), these will not be imported
* If not set, no events will be imported
* This sets `--include-events`

#### Include links to soft-deleted objects

{% hint style="info" %}
This parameter is available in fylr from version **6.33.0**.
{% endhint %}

* If set, link wrappers pointing at a soft-deleted target are kept in the restored object instead of being stripped
* Only fully meaningful when the source backup was taken with _"Include soft-deleted objects"_ — the lookup then resolves to the restored target
* Without _"Include soft-deleted objects"_ at backup, the lookup defers and the link surfaces as `_purged_or_deferred` on read (the same shape the API serves after a real purge of the target)
* This sets `--include-deleted-linked true`

#### OAuth2

* Select only if the target instance uses OAuth2
* **easydb5** does not use OAuth2
* this enables the following options:
* _OAuth2 Client Id_
  * Client Id of the target instance
  * This sets `--client-id web-client`
* _OAuth2 Client Secret_
  * Client Secret of the target instance
  * Leave empty if the target instance is public
  * This sets `--client-secret foo`; from fylr **6.36.0** it is passed in the environment instead, as `FYLR_CLI_CLIENT_SECRET`

#### Allow Insecure Connection

{% hint style="info" %}
This parameter is available in fylr from version **v6.14.0**.
{% endhint %}

* If set, the certificate check for the connection to the target instance is skipped

{% hint style="warning" %}
Only use this option if you can trust the remote server!
{% endhint %}

#### Email

* Comma separated list of email addresses
* After the restore has finished, an email is sent to these addresses, with the status (done or the error), the command that was run and a link to the status page of the backup
* The field is disabled if no email server is configured in the base config
* This is not a parameter of `fylr restore`, the email is sent by the **fylr** server that runs the command

#### Max Parallel

* Number of parallel workers for the restore
* Choose between: _All CPUs_ (the default), `1`, `2`, `4`, `8`, `12`, `16`, `24`, `32`, `48`
  * _All CPUs_ uses as many workers as the server that runs **fylr** has CPUs; the form shows this number in brackets
* More workers put more load on the target instance. Use fewer workers than the target has CPUs
* This sets [`--max-parallel`](../migration/restore.md#max-parallel), _All CPUs_ sets `--max-parallel 0`

{% hint style="info" %}
The form preselects _All CPUs_. The command line `fylr restore` uses `--max-parallel 1` if the parameter is not given.
{% endhint %}

#### Purge or Continue

* **Purge**
  * The target instance is purged and a new restore process is started
  * This uploads the base config and the data model
  * This sets `--purge`
* **Continue**
  * A previous restore process of this backup is continued
  * This sets `--continue`
* **No Purge**
  * Does not purge the target instance
  * Data model and base config are not uploaded
  * This mode only uploads base types and user records
  * Use this after manually purging the target and manually uploading the data model and base config
  * This sets neither `--purge` nor `--continue`, but `--base-config=-` and `--datamodel=-`

See also: [Best Practice > Restoring with and without purge](../migration/best-practice.md#restoring-with-and-without-purge)

### Fixed parameters

The following parameters are set in the background:

```
  --skip-constraints              \
  --max-parallel-upload-files 1   \
  --timeout-min 15                \
  --log 'example/restore.log'
```

`--upload-ignore-files-with-errors` depends on the _File Mode_: it is set to `true` for `put`, and to `false` for all other modes.

### Progress

Click on **Restore** to start the restoring process in the background.

If _Purge or Continue_ is set to **Purge**, confirm the message _This will destroy all data on "http://target.fylr.xyz"!_. Be sure you want to **delete all data and the complete datamodel** on the target instance. With **Continue** or **No Purge** there is no confirmation, and the target instance is not purged.

The progress of the restore is the shown in a new page where you can see the log. You also access this page directly under `<fylr url>/inspect/migration/<backup name>`, so in this example under `<fylr url>/inspect/migration/example`.
