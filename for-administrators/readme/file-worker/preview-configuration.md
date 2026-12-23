---
description: >-
  Whenever a file is uploaded to fylr, preview formats are generated. This
  article describes the options for the configuration of preview formats.
---

# Preview Configuration

## Use Default Settings

If this checkbox is enabled, the default formats are used. These are:

| CLASS | FORMAT | DESCRIPTION |
| ----- | ------- | ----------- |
| Image | small | 250 px thumbnail (JPEG; PNG for formats with transparency) |
| Image | preview | 1000 px preview (standard) |
| Image | preview\_watermark | 1000 px preview carrying the pool watermark |
| Image | huge | 2000 px preview |
| Image | full | the full-size image, re-encoded |
| Image | zoom | very large preview (up to 32000 px) for deep-zoom viewers |
| Audio | small / preview | 250 px / 1000 px preview image of the embedded cover art (files without cover art get no preview image) |
| Audio | aac | the audio re-encoded as AAC in an MP4 container (`.m4a`) |
| Video | small / preview / huge | 250 px / 720 px / 1080 px thumbnail image |
| Video | 360p / 720p / 1080p | the video transcoded to that resolution |
| Office | small / preview | 250 px / 1000 px preview image of the first page |
| Office | pdf | the document converted to PDF |
| Office | pages | one preview image per page |

Each class also has a `preview_watermark` format (the preview with the pool watermark). Which formats count as *standard*, and which are for *rights management* or carry a *watermark*, is explained under [Format Settings](#format-settings) below.

If you want to use other formats, you have to disable the checkbox and then you'll be able to define your own set of preview formats. You can always go back to the default formats by enabling the checkbox. Your settings for the custom formats will not be overwritten, so you can also go back to your custom formats at any time.

{% hint style="warning" %}
Please note: when changing format settings, these changes are only applied for newly uploaded files, already existing preview formats are not updated automatically. You have to go to /inspect/files and start a re-sync.
{% endhint %}

## Allow Upload of Unknown File Types

Enable this checkbox, if you want to allow the upload of files with extensions not explicitly listed below. Otherwise these unknown or not supported file types are declined during the upload process.

## Max. upload file size

The largest size a single uploaded file may have. It applies to every file class that does not set its own limit under [Extensions](#extensions).

Enter the size as a number with a unit suffix — `b`, `k`, `m` or `g` (bytes, KB, MB, GB), for example `500m` or `2g`. Leave it at `0` (the default) for **no limit** — any file size is then accepted.

A file larger than the limit that applies to its class is rejected during upload with a "file too large" error naming the maximum, and nothing is stored.

## Extensions

For each file class (3D, Audio, Image, Office and Video) you can (de-)activate the allowed file types: only activated extensions may be uploaded, and formats are generated only for them.

The file type a format is written in does not need to be activated here. From version 6.35.0 a format belongs to the class its recipe produces: a PNG or WebP format is an image even if PNG or WebP uploads are not activated.

Each class also has its own **Max. upload file size**, in the same `b`/`k`/`m`/`g` format. A non-zero value here applies to that class only and overrides the global limit above. `0` (the default) makes the class fall back to the global limit — so for a class `0` means "use the global setting", whereas the global `0` means "no limit at all".

## Formats

All configured formats are shown in a table with their most important details. Hover over a format and click the little pencil button to edit the format settings (see below) or select a format and click the minus button on the bottom of the table to delete the format. You can add new formats by clicking on the plus button.

<figure><img src="../../../.gitbook/assets/file-worker-renditions.png" alt="The FORMATS table for the Image file class"><figcaption>The formats of the <strong>Image</strong> class: each row is one format with its allowed extensions, display name, format name and file type.</figcaption></figure>

### Override original

If enabled, the original file won't be saved in fylr. Instead it will be replaced by the biggest format.

### Format Name

Internal name of the format.

### Recipes

Recipes define the options available for generating the preview formats. Each file class brings their own recipes.

<table><thead><tr><th width="241">RECIPE</th><th width="559">DESCRIPTION</th></tr></thead><tbody><tr><td><strong>preview</strong> (audioconverter)</td><td>Creates preview images from audio files.</td></tr><tr><td><strong>convert</strong> (audioconverter)</td><td>Converts audio files into a browser-playable audio format. From version 6.35.0 the target format and bitrate are selectable, and embedded cover art is carried over into <code>m4a</code> and <code>mp3</code> outputs.</td></tr><tr><td><strong>vectortosvg</strong> (imageconverter)</td><td>Converts vector files to SVG files.</td></tr><tr><td><strong>browserthumbs</strong> (imageconverter)</td><td>Converts image files.</td></tr><tr><td><strong>preview_pool_watermark</strong> (imageconverter)</td><td>Creates preview images with watermarks.</td></tr><tr><td><strong>zoom</strong> (imageconverter)</td><td>From version 6.36.0: creates a zoom format, a TIFF in tiles with reduced copies that the zoomer and IIIF viewers cut their tiles from directly. See <a href="#zoom-formats">Zoom formats</a> below.</td></tr><tr><td><strong>zoom_pool_watermark</strong> (imageconverter)</td><td>From version 6.36.0: the same with the watermark of the record's pool.</td></tr><tr><td><strong>browserthumbs</strong> (officeconverter)</td><td>Creates preview images for InDesign (indd) files from their embedded previews.</td></tr><tr><td><strong>font</strong> (officeconverter)</td><td>Creates preview images for font files.</td></tr><tr><td><strong>pdf</strong> (officeconverter)</td><td>Creates a pdf file from a document.</td></tr><tr><td><strong>preview</strong> (officeconverter)</td><td>Creates preview images from office documents (spreadsheets, presentations, text documents).</td></tr><tr><td><strong>pdfpages</strong> (pdfconverter)</td><td>Creates preview images for all pages in a pdf file.</td></tr><tr><td><strong>resize</strong> (videoconverter)</td><td>Converts video files.</td></tr><tr><td><strong>thumbnail</strong> (videoconverter)</td><td>Creates preview images from videos.</td></tr></tbody></table>

### Extensions

Each recipe brings its own extension options. Enable all extensions you want the preview format to be generated for.

### Recipe Configuration

Each recipe brings its own recipe options.

<table><thead><tr><th width="150">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>format</td><td>File type of the format — for example <code>jpg</code> or <code>png</code> for images. For audio conversion (from version 6.35.0): <code>m4a</code> (AAC in an MP4 container, the default), <code>mp3</code>, or <code>aac</code> (a raw ADTS stream, which cannot carry cover art).</td></tr><tr><td>bitrate</td><td>For audio conversion (from version 6.35.0): the audio bitrate in kbit/s (128–320). Leave empty to use the encoder's default.</td></tr><tr><td>size</td><td>Target size in pixels, interpreted according to <code>resize_mode</code>. <code>0</code> keeps the original size (the image is only re-encoded).</td></tr><tr><td>size_minimum</td><td>Only generate this format if the source is at least this many pixels. This prevents upscaling and lets the larger formats (huge, full, zoom) be skipped for smaller originals.</td></tr><tr><td>resize_mode</td><td><ul><li><strong>max:</strong> Maximum length allowed for either the width or the height. The image is resized so its longest side equals size.</li><li><strong>min:</strong> Minimum length required for either the width or the height. The image is resized so its shortest side equals size.</li><li><strong>width:</strong> Sets the exact width of the image. The height is automatically adjusted to preserve the aspect ratio.</li><li><strong>height:</strong> Sets the exact height of the image. The width is automatically adjusted to preserve the aspect ratio.</li></ul></td></tr><tr><td>quality</td><td>JPEG and WebP quality from 1 to 100; no effect on PNG. The default formats use 80. Up to version 6.35 the option was called <code>jpegquality</code> and applied to JPG formats only; the update to 6.36.0 renames it in the stored configuration.</td></tr><tr><td>strip</td><td>Remove embedded metadata (EXIF, XMP, IPTC, …) from the generated image. A color profile chosen for the format stays in the file, in a PNG format from version 6.36.0.</td></tr><tr><td>clip</td><td>Remove the background outside the clipping path of the original (TIFF, JPEG and PSD can carry one). A PNG or WebP format keeps it transparent, a JPG format is filled with the <code>background</code> color, white by default. From version 6.35.0. See <a href="#clipping-paths">Clipping paths</a> below.</td></tr><tr><td>background</td><td>Fill a transparent background with <code>white</code> or <code>black</code>. Empty keeps it transparent, except in a JPG format: JPG cannot be transparent and is filled with white (from version 6.35.0).</td></tr><tr><td>raw_source</td><td>From version 6.36.0, for camera raw files only: what the format is made from. <code>auto</code> (default): the smallest embedded preview that is big enough for the format, otherwise the developed raw data. <code>preview</code>: the embedded preview, also when it is smaller than the format. <code>preview_or_skip</code>: the embedded preview; a format it is too small for (by <code>size_minimum</code>) is not produced. <code>raw</code>: always the developed raw data. A file without an embedded preview is always developed. See <a href="#camera-raw-files">Camera raw files</a> below.</td></tr><tr><td>raw_colors</td><td>From version 6.36.0, for camera raw files only: how the raw data is developed. <code>preview</code> (default): with the tones and colors of the embedded preview, for a file without one with the camera's white balance. <code>camera</code>: with the white balance the camera recorded. <code>auto</code>: with an automatic white balance.</td></tr><tr><td>height / height_minimum</td><td>For video: the target height in pixels (for example 360, 720, 1080). <code>height_minimum</code> skips the format for smaller source videos.</td></tr><tr><td>font_text</td><td>From version 6.35.0, on the recipes a <code>ps</code> file goes through (browserthumbs, vectortosvg, postscripttopdf): the sample text of the specimen drawn when the file is a PostScript Type 1 font program. The same lines as the <code>text</code> of the font recipe by default; no effect on any other file.</td></tr></tbody></table>

### Clipping paths

An image can carry Photoshop paths, and one of them can be *designated* as the
clipping path — the outline the background is cut away along. The `clip` recipe
option honors that designation: a file that carries paths but designates none
of them is converted whole. Which path is used is decided by the name recorded
with it, not by taking the first one, so a name with an umlaut in it finds its
path whether the file was written on macOS or on Windows. A clipping path saved
without a name means the first path.

TIFF, JPEG and PSD carry this metadata; PNG has real transparency instead and
no clipping path. A format with `clip` clips into any file type: PNG and WebP
keep the background transparent, JPG fills it with the `background` color,
white by default. From version 6.35.0.

The default formats of TIFF and PSD files are PNG and set `clip`. The default
formats of a JPEG are JPEG and do not set it, so the clipping path of a JPEG
is reported but not applied unless a format asks for it.

The name of the clipping path is reported in the technical metadata as
`clipping_path_name`.

{% hint style="info" %}
Files already in an instance keep the clipping they were produced with. They
pick up a change here when their metadata is read again — for example by
[regenerating their preview images](../../../help/tutorials/for-system-administrators/regenerating-preview-images.md).
{% endhint %}

### Camera raw files

A camera raw file (`arw`, `cr2`, `cr3`, `crw`, `dng`, `nef`, `raf`, `rw2`)
usually carries previews the camera rendered: a full size JPEG, a smaller one,
a thumbnail. From version 6.36.0 each format is made from the smallest preview
that is big enough for it. A format no preview is big enough for, and every
format of a file without a preview (the DNG of many phones), is developed from
the raw data, by default with the tones and colors of the embedded preview, so
that the large formats look like the small ones. Up to version 6.35 a file
without a preview produced no formats, and the large formats of a file with a
small preview stayed at the size of the preview.

The options `raw_source` and `raw_colors` of the `browserthumbs` recipe change
this per format, see [Recipe Configuration](#recipe-configuration). With
`raw_source` set to `preview_or_skip`, the format is made from a preview only,
and `size_minimum` is measured on the largest preview instead of the file: a
format the preview is too small for is not produced.

A preview of a picture shot in Adobe RGB is converted from Adobe RGB. A heavily
compressed preview (JPEG quality below 70) of a picture taken at ISO 800 or
below serves no format close to its own size; that format is developed.

The technical metadata lists the previews of a raw file as `embedded_previews`
and the ISO speed of a picture as `iso`.

{% hint style="info" %}
Raw files already in an instance keep their formats until these are produced
again, for example with `produce versions` when
[regenerating their preview images](../../../help/tutorials/for-system-administrators/regenerating-preview-images.md).
A format with `preview_or_skip` needs their metadata read again first
(`resync with metadata`).
{% endhint %}

### Zoom formats

The zoomer of the web frontend and IIIF viewers show an image in tiles. From
version 6.36.0 every tile is cut from a TIFF stored in tiles with reduced
copies of the picture, so a tile of the whole picture is read from a small copy
and a detail from the full size, each as fast as the other. A format that is
such a TIFF is cut directly; the technical metadata marks it as `zoomable`. Any
other format is first copied into one in the cache of the execserver, which the
first tile waits for: about a second for a photo, 20 seconds and more for a
picture of a gigapixel. Later tiles come from the copy. Up to version 6.35 the
copy was a BMP, and a format of more than 32000 pixels on a side could not be
zoomed.

The recipe `zoom` produces such a TIFF as a format: tiles of 512 pixels, WebP
compressed (deflate where the server's libtiff has no WebP), transparency kept.
Its options are `size` (`0` keeps the size of the original), `size_minimum`,
`quality` (of the WebP tiles, 85 by default) and `clip`. The recipe
`zoom_pool_watermark` puts the watermark of the record's pool on it, like
`preview_pool_watermark` does for a preview.

The default `zoom` format uses the recipe for images from 10000 pixels, also
when the original is zoomable itself, as a user may be allowed to see the zoom
format but not the original. Up to version 6.35 it was a PNG of at most 32000
pixels. The zoomer of the web frontend starts on a zoomable format; an
alt-click on its start button lists every format it can zoom and marks those
whose first tile waits for a copy.

A format has a `zoom_url` and an `iiif_url` when it is a `png`, `jpg`, `jp2`,
`webp`, `tif` or `tiff` and the user may show it. The right `asset_download`
alone is no longer enough.

{% hint style="info" %}
Files already in an instance keep their PNG zoom format, which zooms through a
copy. An instance on the default configuration offers the changed `zoom`
format for
[producing again](README.md#producing-the-formats-of-existing-files-again)
after the update.
{% endhint %}

### Format Settings

Furthermore you have the following settings for formats:

<table><thead><tr><th width="208">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Standard</td><td>If enabled, this format is used as the standard for an object type. The format is then shown in the search result for example. Please note, that "standard" needs to be enabled in the data model for the file field.</td></tr><tr><td>Rights Management</td><td>If enabled, the format can be used in the permissions for pools etc. Otherwise the format is always accessible to all users.</td></tr><tr><td>Watermark</td><td>If enabled, watermarked formats can be generated automatically and used for rights management. This needs additional configuration for the format and rights management.</td></tr><tr><td>Display Name</td><td>Name of the format that is used in fylr. Shown in the download manager for example.</td></tr><tr><td>Group</td><td>Choose a group that is used when exporting URLs to a CSV or XML file.</td></tr></tbody></table>
