---
description: How to install fylr on Microsoft Windows
---

# Windows

There are two ways to install fylr on Windows:

* The fully automated installer made by Attention Solutions: [https://attention.dk/docs/att/doku.php?id=winfylr:start](https://attention.dk/docs/att/doku.php?id=winfylr:start) - needs a paid subscription with Attention Solutions.
* fylr directly from the developer Programmfabrik GmbH, with the 3rd party tools downloaded by yourself. The rest of this page guides you through this.

## Download fylr.exe

* Go to the newest release in [https://docs.fylr.io/releases](https://docs.fylr.io/releases)
* Download `fylr_v6.`X.Y`_windows_amd64.zip` and unpack.

It contains:

* `fylr.exe` fylr native for Windows amd64.
* `fylr.yml` a starting configuration already adjusted with Windows path syntax and for the following instructions.
* `fylr.example.yml` most configuration parameters. Look here for reference.
* `fylr.default.yml` compiled-in default values. Just as a copy for you to look them up.
* `LICENSE` legal information on who may use fylr.
* `README.md` pointing to this page.

Up to 6.34 the archive also contained an `easydb-plugins` folder. From 6.35 plugins come from the plugin manager.

## Windows path length

The shorter the path of your fylr installation directory, the less likely your installation will fail processing files due to exceeding the [length limit](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=registry). So prefer `C:\fylr` over `C:\user\jane doe\Desktop\software-project\fylr-v6.17.0\unpacked`. fylr newer than v6.3.1 will try to use only short internal file names, but every little bit helps. Same for Libre Office installation (more about that below).

## Get the dependencies

Bare bone minimum: Elasticsearch or OpenSearch. From 6.36 not even that: fylr can keep its search index itself, see [Search without OpenSearch](native-search.md).

The versions named below are the ones tested. Other versions should also be fine, unless a section names a minimum.

### OpenSearch

OpenSearch is the default and recommended indexer.

Install OpenSearch as described in [https://opensearch.org/docs/latest/install-and-configure/install-opensearch/windows/](https://opensearch.org/docs/latest/install-and-configure/install-opensearch/windows/) (tested with version 3.6.0, downloaded and unzipped):

* Disable security and let OpenSearch listen only on localhost, which protects it, in `opensearch-3.6.0\config\opensearch.yml`:

```
network.host: 127.0.0.1
plugins.security.disabled: true
```

* Raise one limit for fylr in `opensearch-3.6.0\config\jvm.options`:

```
-Dopensearch.xcontent.depth.max=10000
```

* Install the one plugin fylr needs:

```
opensearch-3.6.0> .\bin\opensearch-plugin install analysis-icu
```

* Start OpenSearch:

```
opensearch-3.6.0> .\opensearch-windows-install.bat
```

### Elasticsearch

Elasticsearch was the default until 2023. OpenSearch is recommended instead, especially for a new instance or when Elasticsearch causes problems.

If you use Elasticsearch, use version `7.17`: versions `8.5` and newer have a <mark style="background-color:red;">problem</mark> indexing the letters _Q_ and _W_, of all things. The steps below were tested with `8.6.1`:

* Download from [https://www.elastic.co/guide/en/elasticsearch/reference/current/zip-windows.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/zip-windows.html)
* Unpack the official Windows release file `elasticsearch-8.6.1-windows-x86_64.zip`.
* Disable security in `elasticsearch-8.6.1\config\elasticsearch.yml`:

```
xpack.security.enabled: false
```

* Get the analysis-icu plugin from [https://www.elastic.co/guide/en/elasticsearch/plugins/current/analysis-icu.html](https://www.elastic.co/guide/en/elasticsearch/plugins/current/analysis-icu.html) for offline installation (for 8.6.1: https://artifacts.elastic.co/downloads/elasticsearch-plugins/analysis-icu/analysis-icu-8.6.1.zip).
* Unpack it into `elasticsearch-8.6.1\plugins\analysis-icu\` (no further subfolders).
* Start Elasticsearch, for example in a Windows PowerShell:

```
.\elasticsearch-8.6.1\bin\elasticsearch.bat
```

Elasticsearch then listens on the default address `http://localhost:9200`, which is also configured in `fylr.yml`.

### Start fylr with minimal dependencies

To test or start with minimal effort, edit `fylr.yml` to use no 3rd party tools for the moment:

```
fylr+:
  [...]
  services+:
  [...]
    execserver+:

      commands:
        fylr:
          prog: fylr.exe
```

Then start fylr in the folder where `fylr.exe` is. Most asset processing tools are still missing, so there are no previews yet:

```
.\fylr.exe server -c fylr.yml
```

Output lines with `WRN` can usually be ignored.

Harmless Errors known to appear are e.g.

* `Error occurred in NewIntrospectionRequest` and `Accepting token failed`, when a browser tries to use old credentials.

#### Access the web frontend

Browse [http://localhost](http://localhost)

Default login credentials are:

* **Username**: _root_
* **Password**: _admin_

### More than bare bone minimum

For a full installation, install all of the following and add a command for each tool to `fylr.yml`, see [Configure the tools in fylr.yml](windows.md#configure-the-tools-in-fylr.yml).

### PostgreSQL

* Install PostgreSQL from [https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) (tested with 15.2).
* In pgAdmin, create a role "fylr" (with LOGIN and INHERIT, the defaults) with the password "fylr", and a database "fylr" owned by role "fylr".
* Un-comment these lines in `fylr.yml`, that is, turn the comments into configuration:

```
    driver: postgres
    dsn: "host=localhost port=5432 user=fylr password=fylr dbname=fylr sslmode=disable"
```

* Disable the lines configuring sqlite by turning them into comments:

```
    #driver: sqlite3
    #dsn: "data\\sqlite.db"
```

* For a consistent state, also do the next step: cleanup.

#### cleanup

If you want to go back to a fresh state between two test runs:

* Stop fylr.exe and the indexer (opensearch or elasticsearch). Optionally check that java / openjdk is stopped alongside elasticsearch.
* Remove the directory `data` and elasticsearch's `data/*` .
* Start elasticsearch as shown at the beginning.
* If you use PostgreSQL, remove and recreate the database.

### pdf tools

* Download the newest release zip (tested with `Release-26.02.0-0.zip`) from [https://github.com/oschwartz10612/poppler-windows](https://github.com/oschwartz10612/poppler-windows/releases) (_not_ xpdf-tools from https://www.xpdfreader.com).
* fylr only uses `pdfinfo.exe` from poppler: PDF text extraction is done by tika, PDF page rendering by mupdf's mutool (both below).
* Unpack the release into `C:\fylr\utils`. It unpacks to the folder `poppler-26.02.0`, with `pdfinfo.exe` in `poppler-26.02.0\Library\bin`. Configure that path in `fylr.yml`, or add the directory to the PATH.

### magick.exe (ImageMagick)

* Download the newest portable archive (tested with `ImageMagick-7.1.2-26-portable-Q16-HDRI-x64.7z`) from [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows)
* Put `magick.exe` from the download into `C:\fylr\utils`. It is the only ImageMagick binary fylr needs; compositing etc. run as subcommands of `magick.exe`. (`convert.exe` and `composite.exe` are not used by fylr and are no longer part of current ImageMagick anyway.)

**Use a current ImageMagick, and fylr v6.34.0 or newer.** Version traps around ImageMagick:

* Current ImageMagick no longer accepts the deprecated `magick convert` command form. fylr up to v6.33 called ImageMagick that way, so previews fail with ``NoDecodeDelegateForThisImageFormat `convert'``. fylr v6.34.0 and newer calls `magick` in the modern form, which works with old and new ImageMagick 7.
* ImageMagick Windows builds from before mid-2024 embed a libheif older than 1.18, which cannot decode HEIC photos taken by newer iPhones (iOS 18 and later): previews fail with `Too many auxiliary image references`. To check what your magick.exe embeds, run the following — the version in parentheses is the libheif version and must be 1.18 or newer:

```
C:\fylr\utils> .\magick.exe -list format | findstr /i heic
     HEIC  r--   High Efficiency Image Format (1.23.0)
```

* **Writing** HEIC (a custom rendition, crop-tool file variant or produce request with `format=heic`, available since fylr 6.34.2) additionally needs a libheif with an HEVC encoder (x265). The official fylr docker image ships the `libheif-plugin-x265` package. The ImageMagick and libvips builds for Windows have no HEVC encoder: their libheif decodes HEIC, but encodes only AV1 (AVIF). The mode column of the HEIC line above tells: `rw+` writes HEIC, `r--` only reads it. fylr writes HEIC with [libvips](windows.md#libvips) first, which answers `heifsave: Unsupported compression`, and then with magick, which answers ``no encode delegate for this image format `HEIC'``. So fylr on Windows reads HEIC but does not write it.

Hint from the [download page](https://imagemagick.org/script/download.php#windows):

> If you have any problems, you likely need vcomp140.dll. To install it, download Visual C++ Redistributable Package(https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).

### Exiftool.exe

Download the newest 64-bit Windows Executable (tested with `exiftool-13.59_64.zip`) from [https://exiftool.org](https://exiftool.org).

Put the contents of the zip — exiftool(-k).exe and (in newer packages) the `exiftool_files` folder next to it — into `C:\fylr\utils`, and rename exiftool(-k).exe to exiftool.exe, as the ExifTool install notes recommend.

### Ffmpeg.exe and ffprobe.exe

Download a current release build (tested with `ffmpeg-n8.1-latest-win64-gpl-8.1.zip`) from [https://github.com/BtbN/FFmpeg-Builds/releases](https://github.com/BtbN/FFmpeg-Builds/releases). Avoid the LGPL version: it lacks features such as x264 and x265.

Put ffmpeg.exe and ffprobe.exe into `C:\fylr\utils`.

Two video encodes run at a time, each on every CPU; `threads` and `maxSlots` on the `ffmpeg` service change that, see [Videos take long to encode](../configuration/performance-tuning.md#videos-take-long-to-encode).

### Node

Download the current LTS version (tested with `node-v24.18.0-win-x64.7z`) from [https://nodejs.org/en/download](https://nodejs.org/en/download) and put just node.exe into `C:\fylr\utils`.

### Python

Install Python 3 with the "Windows installer (64-bit)" from [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/), for all users, here to `C:\Program Files\Python313` (tested with Python 3.13). The embeddable package has no pip, and plugins written in Python need the packages the fylr docker image ships. Install them with pip:

```
PS C:\> & "C:\Program Files\Python313\python.exe" -m pip install requests requests-oauthlib numpy cssselect tinycss2 python-pptx opencv-python-headless
```

Without `requests`, a plugin callback fails with `ModuleNotFoundError: No module named 'requests'`. OpenCV is only used by the example plugin. pip has no OpenCV for Windows on ARM; the x64 Python installs it there, and Windows runs it emulated.

Configure `python.exe` in `fylr.yml`, here `C:\Program Files\Python313\python.exe`: Windows names it `python.exe`, not `python3`, and a declared command whose program is not found keeps fylr from starting.

### Java

To extract information from assets, fylr needs a "java" command. Install Java and make sure the command `java` starts it: it has to be in the system environment variable PATH, which the Java installation usually takes care of.

### Saxon

This replaces _xsltproc_ since fylr v6.19.

Download **SaxonJ-HE 12.5** (`SaxonHE12-5J.zip`) from [https://www.saxonica.com/download/java.xml](https://www.saxonica.com/download/java.xml) and unpack the whole zip, here to `C:\fylr\utils\saxon`, so that `saxon-he-12.5.jar` has the `lib` folder next to it: without the xmlresolver jars in there, Saxon fails with `NoClassDefFoundError: org/xmlresolver/Resolver`. The single jar from Maven Central lacks them as well. From fylr 6.35.0, Saxon runs with the configuration file `saxon.xml`: save it with the content shown in [XSLT with Saxon](README.md#xslt-with-saxon), here as `C:\fylr\utils\saxon\saxon.xml`. Configure both in `fylr.yml`:

```
fylr+:
  services+:
    execserver+:
      commands+:
        saxon:
          prog: java
          args:
            - "-jar"
            - "C:\\fylr\\utils\\saxon\\saxon-he-12.5.jar"
            - "-config:C:\\fylr\\utils\\saxon\\saxon.xml"
```

### Ghostscript

From 6.35 fylr renders EPS, AI and PS with Ghostscript itself and calls it as `gs`.

Download `Ghostscript 10.05.0 for Windows (64 bit)` (tested version) from [https://ghostscript.com/releases/gsdnld.html](https://ghostscript.com/releases/gsdnld.html) and install it, here to `C:\Program Files\gs\gs10.05.0`. The installer adds the `bin` directory to the system `%PATH%`.

Copy `gswin64c.exe` to `gs.exe`, so that fylr and other programs find it in the `%PATH%`:

```
PS C:\Program Files\gs\gs10.05.0\bin> dir
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----    Mi, 12.03.2025     13:58          93696 gs.exe
-a----    Mi, 12.03.2025     13:58          93696 gswin64c.exe
```

Instead of the copy, the program can be named in `fylr.yml`. Mind the `+` of `commands+`: without it, the list replaces all the other commands:

```
fylr+:
  services+:
    execserver+:
      commands+:
        gs:
          prog: "C:\\Program Files\\gs\\gs10.05.0\\bin\\gswin64c.exe"
```

A command declared there whose program is missing keeps fylr from starting, so add it once Ghostscript is installed.

Up to fylr 6.34, `.eps` previews went through `ps2pdf` and [Inkscape](windows.md#inkscape), which also needed `C:\Program Files\gs\gs10.05.0\lib` in the system path.

### Libreoffice

Install LibreOffice ([https://de.libreoffice.org/donate/dl/win-x86\_64/24.8.4/de/LibreOffice\_24.8.4\_Win\_x86-64.msi](https://de.libreoffice.org/donate/dl/win-x86_64/24.8.4/de/LibreOffice_24.8.4_Win_x86-64.msi)) and configure it in `fylr.yml`:

```
fylr+:
  services+:
    execserver+:
      commands+:
        soffice:
          prog: "C:\\Program Files\\LibreOffice\\program\\soffice.exe"
```

The portable version works as well (tested with `LibreOfficePortable_7.4.5_MultilingualStandard.paf.exe` from [https://www.libreoffice.org/download/portable-versions/](https://www.libreoffice.org/download/portable-versions/), installed to `C:\LibreOfficePortable`); configure the path to its `soffice.exe` in `fylr.yml`.

Fair warning: If you make your installation path too long, LibreOffice will not work. Too long, for example: `C:\Users\Jane Doe\Desktop\pf\fylr_v6.2.4_windows_amd64\utils\LibreOfficePortable\`.

### Inkscape

Install Inkscape 1.4 with its default installer. From 6.36 fylr uses it for WMF and for SVG output, [rsvg-convert](windows.md#rsvg-convert) for the previews of SVG files and [Ghostscript](windows.md#ghostscript) for the PostScript family; 6.35 used it for SVG previews too, and up to 6.34 version 1.4 was needed for `.eps` previews via `ps2pdf` and Inkscape.

Add Inkscape's `bin` directory to the Windows system `%PATH%`:

1. In the Windows Start Menu, type `env`, then select `Edit the system environment variables`.
2. Click the `Environment Variables...` button.
3. In the lower section titled `System variables`, select the line starting with `Path`.
4. Click `Edit...`.
5. In the new window, click `New` and paste `C:\Program Files\Inkscape\bin`.
6. Click `OK`.
7. Close and open a new window for `fylr.exe`, so that the window, and with it fylr, knows the new `%PATH%`.

To test the integration, upload a WMF file into fylr and check that a preview is generated.

### rsvg-convert

From 6.36 fylr draws the previews of SVG files with `rsvg-convert` (librsvg); without it, every version of an SVG fails, and fylr does not fall back to Inkscape. librsvg has no Windows installer of its own; MSYS2 builds it (tested with librsvg 2.63.4). Install MSYS2 from [https://www.msys2.org/](https://www.msys2.org/) into its default folder `C:\msys64`, open the `MSYS2 UCRT64` shell from the Start Menu and run:

```
pacman -S mingw-w64-ucrt-x86_64-librsvg
```

`rsvg-convert.exe` is then in `C:\msys64\ucrt64\bin`, next to the DLLs it loads, so run it from there rather than copying the `.exe` alone. Configure it in `fylr.yml`:

```
fylr+:
  services+:
    execserver+:
      commands+:
        rsvg-convert:
          prog: "C:\\msys64\\ucrt64\\bin\\rsvg-convert.exe"
```

To test the integration, upload an SVG file into fylr and check that a preview is generated.

### tika

Download the newest tika-app jar file (tested with `tika-app-3.3.1.jar`) from [https://tika.apache.org/download.html](https://tika.apache.org/download.html) and configure it in `fylr.yml`:

```
fylr+:
  services+:
    execserver+:
      commands+:
        tika:
          prog: java
          args:
            - "-jar"
            - "C:\\fylr\\utils\\tika-app-3.3.1.jar"
```

### tesseract

From [https://github.com/UB-Mannheim/tesseract/wiki](https://github.com/UB-Mannheim/tesseract/wiki) download and start the installer (tested with `tesseract-ocr-w64-setup-5.5.0.20241111.exe`, 64 bit):

* In the installer dialogs, choose all languages and script data.
* Install to `C:\fylr\utils\tesseract`.
* Configure it in `fylr.yml`:

```
fylr+:
  services+:
    execserver+:
      commands+:
        tesseract:
          prog: "C:\\fylr\\utils\\tesseract\\tesseract.exe"
```

### mupdf tools

Download the Windows build (tested with `mupdf-1.25.2-windows.zip`) from [https://mupdf.com/releases](https://mupdf.com/releases), unpack it into `C:\fylr\utils\mupdf\` and configure it in `fylr.yml`:

```
fylr+:
  services+:
    execserver+:
      commands+:
        mutool:
          prog: "C:\\fylr\\utils\\mupdf\\mutool.exe"
```

mutool must be built with ICC color management, or CMYK PDFs render with oversaturated colors. A build without it prints `warning: ICC support is not available` when it renders a PDF:

```
C:\fylr\utils\mupdf> .\mutool.exe draw -o check.png any.pdf
```

### dot

Install Graphviz with its installer from [https://www.graphviz.org/download/](https://www.graphviz.org/download/). It installs to `C:\Program Files\Graphviz`, with `dot.exe` in its `bin` folder.

### calibre

Install calibre (64 bit) with its installer from [https://calibre-ebook.com/download\_windows](https://calibre-ebook.com/download_windows). It installs to `C:\Program Files\Calibre2`, with `ebook-meta.exe` and `ebook-convert.exe`.

### libvips

Optional but recommended. fylr requires libvips 8.16 or newer.

On [https://www.libvips.org](https://www.libvips.org/), follow `Download` and `Windows binaries` and download the newest `vips-dev-x64-all-`X.Y.Z`.zip` (tested with [vips-dev-x64-all-8.18.3.zip](https://github.com/libvips/build-win64-mxe/releases/download/v8.18.3/vips-dev-x64-all-8.18.3.zip)). Use the `all` variant — it includes the loaders (e.g. HEIF) that fylr benefits from.

Unpack it, here to `C:\fylr\utils\vips-dev-8.18`, and configure it in `fylr.yml`, with `vipsheader.exe` from the same folder: watermarks read image sizes with it, and without it they fail with ``Prog "vipsheader" not found``:

```
fylr+:
  services+:
    execserver+:
      commands+:
        vips:
          prog: "C:\\fylr\\utils\\vips-dev-8.18\\bin\\vips.exe"
        vipsheader:
          prog: "C:\\fylr\\utils\\vips-dev-8.18\\bin\\vipsheader.exe"
```

### rclone

**Optional**. Needed only for the FTP, SFTP and WebDAV export transports of the **FTP Export Transport Plugin** (`easydb-export-transport-ftp-plugin`). The plugin runs `rclone` by name, so fylr has to find it in the `%PATH%`; it cannot be configured in `fylr.yml`.

Download the Windows build (tested with v1.75.0, the version of the fylr docker image: `rclone-v1.75.0-windows-amd64.zip`) from [https://rclone.org/downloads/](https://rclone.org/downloads/), put `rclone.exe` into `C:\fylr\utils\rclone` and add that folder to the system `%PATH%`, as shown for [Inkscape](windows.md#inkscape).

### chrome

**Optional**. Needed only to render PDFs — the **PDF Creator** plugin (`pdf-creator`), installed from the plugin manager. The Linux distribution brings its own Chromium; under Windows you supply the browser.

* Install the browser **Chrome**, or use **Microsoft Edge**, which comes with Windows: it renders the PDFs as well.
* configure the location of the browser in `fylr.yml`:

```
fylr+:
  env:
    SERVER_PDF_CHROME: "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe"
```

For Edge, the location is `C:\\Program Files (x86)\\Microsoft\\Edge\\Application\\msedge.exe`.

{% hint style="info" %}
Up to fylr 6.34 the Windows `fylr.yml` installed the **PDF Server** (`server-pdf`) for this, and it did the rendering. PDF Creator renders the PDF itself from version 1.1.0, so 6.35 no longer installs `server-pdf` — and switches it off where both are enabled, because the two declare the same custom events. See [PDF Creator and the PDF Server](../../plugins/disk-to-url-migration.md#pdf-creator-and-the-pdf-server).
{% endhint %}

## Configure the tools in fylr.yml

All tools together in `fylr.yml`:

* _**before**_, the tools in `fylr.yml` look like this (minimal, no 3rd party tools):

```
fylr+:
  [...]
  services+:
  [...]
    execserver+:

      commands:
        fylr:
          prog: fylr.exe
      
```

* _**after**_ adding the tools (use the paths valid on _your_ installation):

```
fylr+:
  env:
    SERVER_PDF_CHROME: "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe"
  [...]
  services+:
  [...]
    execserver+:
      commands:
        fylr:
          prog: fylr.exe
        # ffmpegthumbnailer: not under Windows. ffmpeg is used instead as a fallback
        soffice:
          prog: "C:\\Program Files\\LibreOffice\\program\\soffice.exe"
        magick:
          prog: "C:\\fylr\\utils\\magick.exe"
        vips:
          prog: "C:\\fylr\\utils\\vips-dev-8.18\\bin\\vips.exe"
        # watermarks
        vipsheader:
          prog: "C:\\fylr\\utils\\vips-dev-8.18\\bin\\vipsheader.exe"
        exiftool:
          prog: "C:\\fylr\\utils\\exiftool.exe"
        ffmpeg:
          prog: "C:\\fylr\\utils\\ffmpeg.exe"
        ffprobe:
          prog: "C:\\fylr\\utils\\ffprobe.exe"
        node:
          prog: "C:\\fylr\\utils\\node.exe"
        python3:
          prog: "C:\\Program Files\\Python313\\python.exe"
        pdfinfo:
          prog: "C:\\fylr\\utils\\poppler-26.02.0\\Library\\bin\\pdfinfo.exe"
        gs:
          prog: "C:\\Program Files\\gs\\gs10.05.0\\bin\\gswin64c.exe"
        java:
          prog: java.exe
        inkscape:
          prog: inkscape.exe
        rsvg-convert:
          prog: "C:\\msys64\\ucrt64\\bin\\rsvg-convert.exe"
        saxon:
          prog: java
          args:
            - "-jar"
            - "C:\\fylr\\utils\\saxon\\saxon-he-12.5.jar"
            - "-config:C:\\fylr\\utils\\saxon\\saxon.xml"
        dot:
          prog: "C:\\Program Files\\Graphviz\\bin\\dot.exe"
        tika:
          prog: java
          args:
            - "-jar"
            - "C:\\fylr\\utils\\tika-app-3.3.1.jar"
        tesseract:
          prog: "C:\\fylr\\utils\\tesseract\\tesseract.exe"
        mutool:
          prog: "C:\\fylr\\utils\\mupdf\\mutool.exe"
        ebook-meta:
          prog: "C:\\Program Files\\Calibre2\\ebook-meta.exe"
        ebook-convert:
          prog: "C:\\Program Files\\Calibre2\\ebook-convert.exe"
```

Check that each indentation level is **two** spaces. (No tab characters, just space characters).

***

## Start fylr as a service

After testing, you may want to switch to

```
fylr.exe server -c fylr.yml --service install
```

## Updating from 6.35 to 6.36

One new third-party tool is required, `rsvg-convert`; the other tools on this page stay as they were for 6.35. The Windows archive has a new file, `LEGAL.md`: the license of fylr and the notices of the third-party software in it. Keep it next to `fylr.exe` and `LICENSE`. These steps are needed:

1. **Install rsvg-convert and add it to the `commands` in `fylr.yml`**, see [rsvg-convert](windows.md#rsvg-convert). fylr 6.36 draws the previews of SVG files with it instead of Inkscape, and without it every version of an SVG fails. Inkscape stays, for WMF and SVG output.
2. **Check the domains of the license before the update.** A domain now covers a host only when it matches the whole host name of `fylr.externalURL`; `*` stands for any characters, as in `*.example.com`. With no matching domain, only **root** can log in after the update. See [License management](../../license-management.md#license).
3. **Check that PostgreSQL runs transactions at READ COMMITTED**, its default. When `default_transaction_isolation` sets another level for fylr's database or user, fylr does not start and names the setting.
4. **Allow for the re-index.** The first start of 6.36 runs a full, blocking re-index. Until the new index has switched in, the web frontend and the API answer `503`, apart from the login; `/inspect/` stays available. On a copy with 495,000 records it took 21 minutes.
5. **Give scripts and monitoring that call the backend port the backend secret.** Every request to `fylr.services.backend.addr` carries it in the header `X-Fylr-Backend-Secret`; only `/`, `/healthz` and `/metrics` answer without it. A check that reads `/inspect` on the backend port reads it through the webapp with a root session or token instead. The execserver needs no change.
6. **Allow outbound HTTPS to `pfcrm.programmfabrik.de`.** fylr keeps its license current from there every 6 hours. Without internet access, switch off **Update the license automatically** in the license management of the base config, or set `licenseServer: ""` under `fylr+:` in `fylr.yml`. See [Automatic license updates](../../license-management.md#automatic-license-updates).
7. **Add a reverse proxy on another host to `fylr.trustedProxies`.** After 50 failed logins from one address within 10 minutes, fylr refuses every password login from it (`fylr.loginLimits`). Behind a proxy that is not trusted, every user has the proxy's address, so the failed logins of all of them count together. A proxy on the same server, such as IIS or nginx reaching fylr on `localhost`, is trusted without an entry.
8. **Map the WebDAV drives of collections again.** Every user has WebDAV and hotfolder URLs of their own, shown under *Filesystem Connect* in the web frontend; the URLs of 6.35 answer `404`.
9. **Make exports and backups again whose files are fetched through download links.** The update signs file, export and backup download URLs with a new secret, and a URL signed before the update answers `403`. A backup made with 6.35 cannot download its files from this instance when it is restored.

The other changes an update has to allow for, on every platform, are under **Important** in the [release notes of 6.36.0](../../releases/2026/v6.36.0.md#important). The changes for Linux and macOS: [Updating a self-installation to 6.36](README.md#updating-a-self-installation-to-6.36).

New in 6.36 and optional: a fylr on a single server can keep its search index itself instead of in OpenSearch, with a Windows path in `fylr.elastic.addresses`, see [Search without OpenSearch](native-search.md#windows).

## Updating from 6.34 to 6.35

No new third-party tool and no newer version of the tools on this page is required: an installation set up with them for 6.34 keeps them. These steps are needed:

1. **Replace `fylr.exe` and take over the corrections of the new `fylr.yml`** into yours:
   * `db+:` instead of `db:` — a bare `db:` drops the connection pool defaults,
   * delete a `services:` line under `execserver+:` that has nothing below it — it replaces the shipped service list with an empty one, so the execserver converts nothing and runs no plugin,
   * `update_policy` instead of `update` in the per-plugin entries under `plugin.defaults`; `plugin.default`, the setting for all new plugins, already uses `update_policy`,
   * no `plugin.paths` entries for `easydb-plugins` and no `server-pdf` entry under `plugin.urls`.

   Then run `.\fylr.exe config check fylr.yml`: it reports the `update` key as unknown and former execserver settings such as `waitgroups` as deprecated, and warns about a bare `db:` and an empty `services:`.
2. **Delete the `easydb-plugins` folder.** The upgrade converts the enabled plugins to their marketplace releases and downloads them, so fylr needs outbound HTTPS to `github.com`, `*.githubusercontent.com` and `programmfabrik.github.io`; without it, install them as ZIP, see [Disk to URL plugin migration](../../plugins/disk-to-url-migration.md). The PDF Server (`server-pdf`) is switched off where PDF Creator is enabled, and PDF Creator renders with the Chrome named in `SERVER_PDF_CHROME`, see [chrome](windows.md#chrome).
3. **Ghostscript must be found as `gs`.** fylr renders EPS, AI and PS with Ghostscript itself: keep the `gs.exe` copy or name `gswin64c.exe` in `fylr.yml`, see [Ghostscript](windows.md#ghostscript). Inkscape stays, for SVG and WMF.
4. **Check that mutool has ICC color management**, see [mupdf tools](windows.md#mupdf-tools). Updating MuPDF to 1.28.0, the version in the Docker image, is recommended: mutool reads every uploaded PDF, and the newer release contains security fixes.
5. **HEIC is read, not written.** Writing HEIC (since 6.34.2) needs an HEVC encoder, which the ImageMagick and libvips builds for Windows do not have, see [ImageMagick](windows.md#magick.exe-imagemagick).
6. **Saxon runs with `saxon.xml`.** Save the file next to the Saxon jar and add its `-config:` argument to the `saxon` command, see [Saxon](windows.md#saxon).

The same changes for Linux and macOS: [Updating a self-installation to 6.35](README.md#updating-a-self-installation-to-6.35).
