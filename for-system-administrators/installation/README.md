---
description: >-
  As a Go program, fylr supports many platforms. For some installation
  scenarios, we prepare instructions and tools:
---

# Installation

{% hint style="info" %}
Please note: We do all of our automated and manual software testing based on Linux servers. There is no dedicated testing on Windows and almost no testing on Kubernetes.
{% endhint %}

## Linux

* Instructions and Requirements: [Linux](linux-docker-compose/)
* Uses docker-compose.
* 3rd party tools for thumbnails are pre-packaged.
* If unsure, use this method when installing yourself.
* We offer maintenance contracts and hosting contracts for this variant. Contact us at e.g. [support@programmfabrik.de](mailto:support@programmfabrik.de).

## Windows

* Instructions and Requirements: [Windows](windows.md)
* We provide a list of 3rd party tools for thumbnails but not the tools themselves.
* Some of our partners offer maintenance contracts for this variant. Ask us for more at [support@programmfabrik.de](mailto:support@programmfabrik.de).

## Kubernetes

* Instructions: See our [helm chart](https://github.com/programmfabrik/fylr-helm/blob/main/charts/fylr/README.md).
* Requirements:
  * Uses Helm charts and Linux containers.
  * Needs Helm and a Kubernetes cluster.
* Features:
  * Third-party tools for thumbnails are pre-packaged.
  * A fylr instance can be started as many times as desired. Load balancing is handled externally (e.g., by a load balancer), not by fylr itself. All instances run in parallel, equally privileged, and share a common database.
  * A fylr instance can also be configured to act only [as an execution server](https://github.com/programmfabrik/fylr-helm/tree/main/charts/execserver#as-stand-alone-execserver). In such cases, its fylr.yml does not configure an API/web server, and it does not require a database. fylr servers notify the execution server when they have jobs to process. Horizontal scaling is most beneficial in this configuration.
* Licensing Notes: You need the fylr edition Organization to run fylr in a kubernetes environment.
* Monitoring: Every fylr instance shows how many others are currently connected in parallel.
* Updating to 6.36: stop all fylr pods before the new ones start, see [Updating an instance with several fylr to 6.36](#updating-an-instance-with-several-fylr-to-6.36).
* Support: We offer no support for this variant, only bug fixes for issues reported to [​support@programmfabrik.de](mailto:support@programmfabrik.de).

## Topics for all variants

### Software Versions

* We are regularly testing fylr with **Opensearch 3** and **PostgreSQL 18** and recommend them with fylr. Customers with problems and earlier versions may be asked to upgrade first.
* From 6.36 a fylr with a single server can do without OpenSearch and keep its search index itself, see [Search without OpenSearch](native-search.md).

### Fonts

From fylr **6.36**, the Docker image has no Microsoft fonts. Microsoft's license allows passing them on only inside their original installer, so we cannot ship them in our image. The image has free fonts with the same metrics instead, which take their place when a document asks for a Microsoft font:

| A document asks for | It is rendered with |
| ------------------- | ------------------- |
| Arial               | Liberation Sans     |
| Times New Roman     | Liberation Serif    |
| Courier New         | Liberation Mono     |
| Calibri             | Carlito             |
| Cambria             | Caladea             |

The letters have the same widths, so office documents, PDF Creator templates and SVG files keep their line and page breaks, but the letters look slightly different. Captions on renditions ask for Arial as well and get Liberation Sans.

If you need the original Microsoft fonts, install them in your own environment. By installing them you accept Microsoft's license yourself. With Docker, build your own image on top of ours:

```dockerfile
FROM docker.fylr.io/fylr/fylr:<version>
USER root
# the second line accepts Microsoft's license in your name
RUN echo "deb http://deb.debian.org/debian $(. /etc/os-release; echo $VERSION_CODENAME) contrib" > /etc/apt/sources.list.d/contrib.list \
    && echo "ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true" | debconf-set-selections \
    && apt-get update \
    && apt-get install -y --no-install-recommends ttf-mscorefonts-installer \
    && rm -rf /var/lib/apt/lists/*
USER fylr:fylr
```

Office conversion, PDF Creator, SVG files and captions then use the Microsoft fonts. On a host without Docker, install `ttf-mscorefonts-installer` from Debian's `contrib` the same way. Windows has the Microsoft fonts.

### OpenSearch user per instance

From fylr **6.35.1**, fylr runs with an OpenSearch user whose rights cover only the instance's own indices, so several fylr instances can share one OpenSearch without reaching each other's indices. fylr names every index it creates `<fylr.name>-<uuid>-…`, with `fylr.name` from `fylr.yml` and the UUID of the instance's database. A role for such a user, for the security plugin of OpenSearch, with `EXAMPLE` replaced by the instance's `fylr.name`:

```json
{
  "cluster_permissions": [
    "cluster:monitor/main",
    "cluster:monitor/health",
    "cluster_composite_ops",
    "indices:data/read/point_in_time/delete"
  ],
  "index_permissions": [
    {
      "index_patterns": ["/EXAMPLE-[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}-.*/"],
      "allowed_actions": ["indices_all"]
    }
  ]
}
```

fylr logs in with `fylr.elastic.username` and `fylr.elastic.password` of its `fylr.yml`. Such a user may not read the cluster settings: fylr then keeps `fylr.elastic.maxMem` (25mb by default) as configured and logs a warning at startup, instead of lowering it below the cluster's `http.max_content_length`. On a cluster whose `http.max_content_length` is set below `maxMem`, lower `maxMem` yourself.

### Download binaries

From fylr **6.34.0**, the downloadable macOS, Windows and Linux binaries are compiled without cgo: they are **statically linked** and use the pure-Go SQLite driver, so they run on any host of their platform without a C toolchain or extra system libraries. The official **Docker image is unchanged** — it keeps cgo and the C-based SQLite driver — and PostgreSQL deployments are unaffected either way.

### Updating an instance with several fylr to 6.36

This is for every installation in which several fylr work with one database, such as replicas in Kubernetes or servers behind a load balancer, whether they run from the Docker image, the Helm chart or the archives.

**Update all fylr of the instance together.** Stop every fylr of the instance, then start them with 6.36. A fylr of 6.36 must not run beside one of an earlier version, as it does in a rolling update. From 6.36 the server-wide locks of fylr are PostgreSQL advisory locks: the locks of the start, which updates the database, and of the purge, of saving the base config, of indexing, re-indexing and the term recalculation, of WebDAV locks, of share links and of plugin updates. A fylr before 6.36 does not see these locks, and a fylr of 6.36 does not see those of the earlier version, so neither waits for the other. The same holds for the rebuild of the re-index dependencies, which the start and a datamodel commit run.

**With the Helm chart**, `helm upgrade` replaces the pods in a rolling update: the chart's default `strategy` is `RollingUpdate`, which starts a new pod before it stops an old one, also with a single replica. For the update to 6.36, set the strategy in your values so that Kubernetes stops all pods first:

```yaml
strategy:
  type: Recreate
  rollingUpdate: null
```

`rollingUpdate: null` removes the rolling update settings of the chart's defaults, which Kubernetes does not accept together with `Recreate`.

**Starting beside a running fylr.** Every fylr registers in the database when it starts and renews its registration every 5 seconds; a registration that is not renewed for 20 seconds is removed. A fylr that starts while the registration of another one is younger than 20 seconds waits, before it registers itself, until the other one renews it or it expires. From 6.36 this is the next renewal of a running fylr, a few seconds, instead of a fixed 21 seconds. After a fylr was killed or crashed, the next start waits until its registration has expired, at most 21 seconds; a fylr that stops normally removes its registration. The log tells what the start waited for:

```
1 other backend(s) synced within 20s, waiting up to 21s until each syncs again or goes stale
waited 4.1s for the other backend(s): "SyzRaj" synced again
```

### Updating a self-installation to 6.36

This is for fylr run from the downloadable archives or [built from source](from-source.md), with the third-party tools installed by you. The Docker image and the Helm chart bring this change with them.

**rsvg-convert renders SVG.** From 6.36 fylr renders the versions of SVG files with `rsvg-convert`, in a fraction of the memory Inkscape needed; Inkscape is left with WMF and with SVG output. An SVG that `rsvg-convert` cannot read gets failed versions, Inkscape does not take over. `rsvg-convert` is one of the execserver's `commands` in `fylr.default.yml`, so the execserver checks for it at startup and does not start without it. On Linux install the `librsvg2-bin` package, on macOS `brew install librsvg`. A `fylr.yml` that lists the `commands` itself, without `+`, as the [Windows](windows.md) one does, replaces the defaults: there `rsvg-convert` must be added, or every version of an SVG fails, see [rsvg-convert](windows.md#rsvg-convert) for Windows.

### Updating a self-installation to 6.35

This is for fylr run from the downloadable archives or [built from source](from-source.md) on Linux, macOS or [Windows](windows.md), with the third-party tools installed by you. The Docker image and the Helm chart bring these changes with them. For Windows, the steps are listed in [Updating from 6.34 to 6.35](windows.md#updating-from-6.34-to-6.35).

**Ghostscript renders EPS, AI and PS.** fylr runs Ghostscript itself, as `gs`; Inkscape is left with SVG and WMF. Without Ghostscript these files get no previews. On Linux install the `ghostscript` package, on macOS `brew install ghostscript` (Homebrew's ImageMagick does not bring it along). On Windows the program is called `gswin64c.exe`, see [Ghostscript](windows.md#ghostscript).

**XSLT runs with `saxon.xml` and needs Saxon-HE 12.** Saxon 9.9, the version of Debian's and Ubuntu's `libsaxonhe-java`, ignores the file's `allowedProtocols`. See [XSLT with Saxon](./#xslt-with-saxon).

**The archives no longer contain the plugins.** The `easydb-plugins` folder is gone: the upgrade converts the enabled plugins to their marketplace releases, which fylr then downloads, see [Disk to URL plugin migration](../../plugins/disk-to-url-migration.md). Remove the `easydb-plugins` entries from `plugin.paths` in your `fylr.yml` and delete the folder; otherwise fylr warns about the old copies at every start, keeps loading the plugins the upgrade would remove and adds the old copy of a renamed plugin, switched off, next to its successor.

**Check `fylr.yml` before the restart.** `fylr config check fylr.yml` names the keys 6.35 no longer knows or ignores, among them several execserver settings, see [Updating the execserver to 6.35](updating-the-execserver-to-6.35.md). The `fylr.yml` of the Windows archive was corrected in 6.35. If yours started from an earlier one, take over:

* `db+:` instead of `db:` — a bare `db:` drops the connection pool defaults,
* delete a `services:` line under `execserver+:` that has nothing below it — it replaces the shipped service list with an empty one, so the execserver converts nothing and runs no plugin,
* `update_policy` instead of `update` in the per-plugin entries under `plugin.defaults`; `plugin.default`, the setting for all new plugins, already uses `update_policy`.

`fylr config check` warns about the first two and reports `update` as an unknown key.

**Building from source needs Go 1.27.**

**Coming from 6.34.0**, two patch releases changed the tool requirements:

*   **mutool needs ICC color management** (6.34.1); without it, CMYK PDFs render with oversaturated colors. Debian's and Ubuntu's `mupdf-tools` are built without it, Homebrew's `mupdf-tools` has it. A build without it prints `warning: ICC support is not available` when it renders a PDF:

    ```bash
    mutool draw -o /tmp/check.png any.pdf
    ```

    On Debian and Ubuntu build mutool the way the Docker image does:

    ```bash
    sudo apt-get install build-essential pkg-config curl
    curl -fsSL -o mupdf.tar.gz https://mupdf.com/downloads/archive/mupdf-1.28.0-source.tar.gz
    mkdir mupdf && tar -xzf mupdf.tar.gz -C mupdf --strip-components=1
    make -C mupdf -j"$(nproc)" HAVE_X11=no HAVE_GLUT=no tools
    sudo install -m 0755 mupdf/build/release/mutool /usr/local/bin/mutool
    ```

    Previews produced before keep their colors until the files are produced again.
* **Writing HEIC** (6.34.2) needs libheif with its x265 encoder: the `libheif-plugin-x265` package on Debian and Ubuntu; Homebrew's `libheif` includes it. The ImageMagick and libvips builds for Windows have no HEVC encoder, so fylr on Windows does not write HEIC, see [ImageMagick](windows.md#magick.exe-imagemagick).

### XSLT with Saxon

The stylesheets of exports, deep links and OAI/PMH formats run in Saxon-HE, the `saxon` command of the execserver. From fylr 6.35.0, Saxon runs with the configuration file `saxon.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration xmlns="http://saxon.sf.net/ns/configuration" edition="HE">
  <global allowedProtocols="none" allowExternalFunctions="false"/>
</configuration>
```

* `allowedProtocols="none"`: a stylesheet opens no URI, neither a file nor a URL. `document()`, `doc()`, `unparsed-text()`, `json-doc()`, `collection()`, `xsl:include`, `xsl:import`, `xsl:source-document` and external DTDs and entities fail. `none` is not a URI scheme, so no scheme is allowed; an empty value would allow all of them.
* `allowExternalFunctions="false"`: no extension functions and no `xsl:result-document`; `environment-variable()` and the Java properties of `system-property()` return nothing.

The stylesheet itself and the exported XML, which Saxon reads from standard input, load as before. A lookup table read with `document('')` from the stylesheet itself goes into a variable of the stylesheet instead.

The Docker image brings Saxon-HE 12.9 and `saxon.xml` and passes the file itself. A self-installation sets it up:

1. **Saxon-HE 12** and Java 11 or newer. Saxon 9.9, the version of Debian's and Ubuntu's `libsaxonhe-java`, ignores `allowedProtocols`.
   *   Linux: the jars from Maven Central, the ones the Docker image uses:

       ```bash
       sudo mkdir -p /opt/saxon && cd /opt/saxon
       sudo curl -fsSLO https://repo1.maven.org/maven2/net/sf/saxon/Saxon-HE/12.9/Saxon-HE-12.9.jar
       sudo curl -fsSLO https://repo1.maven.org/maven2/org/xmlresolver/xmlresolver/5.3.3/xmlresolver-5.3.3.jar
       sudo curl -fsSLO https://repo1.maven.org/maven2/org/xmlresolver/xmlresolver/5.3.3/xmlresolver-5.3.3-data.jar
       ```
   * macOS: `brew install saxon`; the jars are in `/opt/homebrew/opt/saxon/libexec`.
   * Windows: SaxonJ-HE 12, see [Saxon](windows.md#saxon).
2. **`saxon.xml`** with the content above, here `/opt/saxon/saxon.xml`.
3.  **The `saxon` command in `fylr.yml`** names the jars and the file:

    ```yaml
    fylr+:
      services+:
        execserver+:
          commands+:
            saxon:
              prog: java
              args: ["-cp", "/opt/saxon/*", "net.sf.saxon.Transform", "-config:/opt/saxon/saxon.xml"]
    ```

    On macOS the class path is `/opt/homebrew/opt/saxon/libexec/*`. fylr passes the `*` to Java unchanged, and Java reads every jar of the folder.
4. **Restart fylr**, or the execserver where it runs on its own host.

#### Allowing files or URLs

`saxon.xml` allows URI schemes as a whole, not single files or hosts. Where stylesheets need more than their input, a changed `saxon.xml` and `saxon` command open it, for every stylesheet of the instance and on every execserver that runs XSLT:

*   **Files of one folder:** put the files into a folder of their own, add the folder to Java's class path and allow the scheme `classpath`:

    ```xml
    <global allowedProtocols="classpath" allowExternalFunctions="false"/>
    ```

    Stylesheets address the files relative to the folder:

    ```xml
    <xsl:include href="classpath:common.xsl"/>
    <xsl:variable name="countries" select="document('classpath:lookup/countries.xml')"/>
    <xsl:variable name="codes" select="unparsed-text('classpath:codes.txt')"/>
    ```

    A `classpath:` URI reaches the files of the folder and its subfolders and the resources inside the Saxon jars, nothing else.
* **URLs:** `allowedProtocols="classpath,https"` lets stylesheets load every `https` URL the execserver's host reaches, internal services included. To limit that to certain hosts, send Java through a proxy that forwards only those, with `-Dhttps.proxyHost=<proxy>` and `-Dhttps.proxyPort=<port>` in front of `-cp` (`-Dhttp.…` for `http`).
* **Not `file`:** it opens every file the execserver's user may read, fylr's configuration included.

The `saxon` command with the folder `/opt/saxon/files` on a self-installation:

```yaml
fylr+:
  services+:
    execserver+:
      commands+:
        saxon:
          prog: java
          args: ["-cp", "/opt/saxon/*:/opt/saxon/files", "net.sf.saxon.Transform", "-config:/opt/saxon/saxon.xml"]
```

In Docker, the changed `saxon.xml` and the folder go into the mounted `/fylr/config` (on the host for example `/srv/fylr/config/fylr`), and the command names the image's jars:

```yaml
fylr+:
  services+:
    execserver+:
      commands+:
        saxon:
          prog: java
          args: ["-cp", "/usr/share/java/saxon/*:/fylr/config/xslt", "net.sf.saxon.Transform", "-config:/fylr/config/saxon.xml"]
```

On Windows, `-cp` takes the place of `-jar` and the class path separator is `;`: `"-cp", "C:\\fylr\\utils\\saxon\\saxon-he-12.5.jar;C:\\fylr\\utils\\xslt", "net.sf.saxon.Transform"`.

### ImageMagick policy

From fylr 6.36.0, `fylr convert`, `fylr metadata` and `fylr iiif` run ImageMagick under a policy that is built into fylr. It holds for `magick` and for `vips` where it reads a file through ImageMagick, it is the same on every installation, and the `policy.xml` of the system does not change it:

* ImageMagick starts no other program and loads no filter modules.
* It opens no URL, and reads no script and no text file as an image. File names that begin with `@` or `|` are refused.
* PostScript, PDF and XPS are written but not read: fylr reads them with Ghostscript and MuPDF itself.
* An image is at most 1,000,000 pixels wide and high. What does not fit into the memory of the conversion, see [Execution limits](../../for-developers/execserver.md#execution-limits), is kept in files on disk, up to 32 GiB, in ImageMagick's temporary path.

A recipe of your own that calls `magick` directly goes by the policy ImageMagick finds itself, the one `magick -list policy` shows. In the Docker image that is `/etc/ImageMagick-7/policy.xml`, which holds the first three rules as well. Where such a recipe needs more, mount a `policy.xml` of your own over it, in the `volumes` of the fylr container:

```yaml
- "/srv/fylr/config/fylr/imagemagick-policy.xml:/etc/ImageMagick-7/policy.xml:ro"
```

A self-installation has the policy of its ImageMagick package.

### Troubleshooting

[fylr log messages that can be ignored](../symptom-and-solution/log-messages-that-can-be-ignored.md)

[Waiting for a database lock](../symptom-and-solution/waiting-for-a-database-lock.md), for a start that does not finish
