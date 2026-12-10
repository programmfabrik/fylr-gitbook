---
description: The hosts fylr and its installation connect to — for firewalls, proxies and networks that restrict outgoing connections.
---

# Network Access

fylr runs without internet access. Some features fetch data from Programmfabrik or from other services. Where outgoing connections are restricted, allow the hosts of the features you use, or switch those features off. Unless noted otherwise, the connections are outgoing **HTTPS (port 443)** from the fylr server.

## Programmfabrik services

| Host | Used for |
| --- | --- |
| `pfcrm.programmfabrik.de` | [License updates](#license-updates) |
| `docs.google.com` and `*.googleusercontent.com` | The [plugin marketplace catalog](#plugin-marketplace-catalog) |
| `github.com` and `*.githubusercontent.com` | [Plugins](#plugin-downloads) published as GitHub releases |
| `programmfabrik.github.io` | Paid and private [plugins](#plugin-downloads) |

### License updates

From fylr **6.36.0**, fylr asks the Programmfabrik license server every 6 hours for a newer version of its license, see [Automatic license updates](../license-management.md#automatic-license-updates).

Without access, fylr logs a warning once a day and keeps the installed license. Switch the update off in the [License Management](../for-administrators/readme/license-management.md#automatic-updates) of the base configuration, or set `fylr.licenseServer` to an empty value in `fylr.yml`.

### Plugin marketplace catalog

The plugins the [Plugin Manager](../for-administrators/plugin-manager/README.md) offers, and the release of each, are listed in a catalog that fylr reads from a published Google sheet every 15 minutes. `docs.google.com` redirects the request to a host under `googleusercontent.com` whose name changes, so both entries are needed, the second one as a wildcard.

If fylr cannot read the catalog, the marketplace reports itself as unavailable, and plugins installed from it keep their current release until fylr can read it again: fylr only installs the release the catalog names.

With `fylr.plugin.marketplace.enabled: false` in `fylr.yml`, fylr never reads the catalog and offers no marketplace. Installed plugins are then updated from their download URL.

### Plugin downloads

fylr downloads every plugin installed from a URL, whether from the marketplace, by URL in the Plugin Manager or through `fylr.plugin.urls` in `fylr.yml`, and checks that URL regularly for a new release. The plugins of Programmfabrik are served from two places:

* **GitHub releases** — `https://github.com/programmfabrik/<repository>/releases/latest/download/<plugin>.zip`. GitHub redirects this URL to `release-assets.githubusercontent.com`, which serves the file, so `github.com` alone is not enough. A proxy that filters by path can narrow `github.com` to `https://github.com/programmfabrik/`. The paths on `release-assets.githubusercontent.com` contain no organization and cannot be narrowed.
* **GitHub Pages** — paid and private plugins come from `https://programmfabrik.github.io/`.

A plugin from another URL needs that URL's host. A plugin whose download fails is marked with a warning triangle in the Plugin Manager. To install plugins without downloads, see [Installations without internet access](../plugins/disk-to-url-migration.md#installations-without-internet-access).

## Services you configure

fylr connects to every service its configuration names. Which hosts these are depends on your setup:

* PostgreSQL, OpenSearch, the S3 locations of the file storage and separate execservers
* the mail server (SMTP)
* identity providers for single sign-on — SAML, OpenID Connect / OAuth2, LDAP, see [Authentication](integration/authentication.md)
* the webhooks of [events](../for-developers/events-and-webhooks.md) and the transports of exports
* files given by URL: the API can make fylr fetch a file from a URL, see [rput](../for-developers/api/endpoints/eas/rput.md). `fylr.eas.rput.blockedHosts` in `fylr.yml` lists the hosts it must refuse.

## Plugins

Plugins can contact services of their own, from the fylr server or from the users' browsers. Custom data types look up terms in the vocabulary they connect to, such as GND, Getty or GeoNames: the browser does that while a user searches, fylr when the plugin updates stored values on its schedule. Map plugins load map tiles in the browser. AI plugins send data to the AI service configured in them. Which hosts a plugin uses depends on the plugin and on its configuration.

## Users' browsers

Browsers load the fylr frontend from fylr itself and need no other host for it. Links to other sites, such as the help or the IIIF viewer Mirador, open those sites. Plugins can add hosts, see [Plugins](#plugins).

## Installing and updating fylr

These connections are made by the installation, not by fylr:

| Host | Used for |
| --- | --- |
| `docker.fylr.io` | The fylr container images |
| `auth.docker.io`, `registry-1.docker.io`, `production.cloudflare.docker.com`, `production.cloudfront.docker.com` | The OpenSearch and PostgreSQL images from Docker Hub. Docker serves the image layers from hosts that change over time. |
| `artifacts.opensearch.org` | The OpenSearch plugin `analysis-icu`, installed when the OpenSearch container starts |
| `raw.githubusercontent.com` | The release records `maintain update` reads, and the configuration templates of the [Linux installation](installation/linux-docker-compose/README.md) |
| `s3.eu-central-1.wasabisys.com` | The fylr archives for Windows, macOS and Linux linked in the [release notes](../releases/README.md) |

Add the package sources of your operating system, for its security updates.
