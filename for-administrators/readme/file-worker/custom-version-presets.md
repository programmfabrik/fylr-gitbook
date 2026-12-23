---
description: >-
  Format presets are named, ready-to-use download formats that users can pick in
  the download dialog. The format is produced on demand. This article describes
  how to configure them.
---

# Format Presets

{% hint style="info" %}
Format presets are available from fylr **6.34.0**. Up to fylr 6.36 they were called custom version presets, in the base config Custom Rendition Presets.
{% endhint %}

A **format preset** is a named set of on-demand format options for image files — for example "Web large (2000px JPEG)" or a square thumbnail with a watermark. Unlike the formats of the [preview configuration](preview-configuration.md), presets are **not produced on upload**: the format is created the moment a user selects the preset in the download dialog, and the downloaded file is named after the preset. From fylr **6.36.0** every preset is also a format of each image with a download right of its own, see [Permissions](#permissions).

## Configuration

Presets are configured in the base config on the **File Worker** tab, in the **Format Presets** block. The block holds a table of presets. Use the plus button to add a preset, the pencil button to edit one, and the minus button to delete the selected preset.

Each preset has the following settings:

<table><thead><tr><th width="206.66015625">SETTING</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Name</td><td>Internal name of the preset, used in the API. Must be unique within the configuration. From fylr <strong>6.36.0</strong> it is also the name of the preset's format and of its right (<code>image.&#x3C;name></code>), and exports reference the preset by it: it cannot be changed once the preset is saved, and it cannot be <code>original</code>, start with <code>_</code> or be the name of a format the produce configuration makes for images.</td></tr><tr><td>Display Name</td><td>Localizable name shown to users in the download dialog. Required.</td></tr><tr><td>Options</td><td>The format options (see below). At least one option must have an effect, otherwise the preset is rejected on save.</td></tr></tbody></table>

### Options

The option fields are the same as the custom format options in the download dialog:

<table data-search="false"><thead><tr><th width="211.109375">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Format Name</td><td>Internal name of the format.</td></tr><tr><td>Display Name</td><td>Name of the format that's shown in the download options.</td></tr><tr><td>File Type</td><td>Output file type. "Unchanged" leaves the file type of the source file unchanged.</td></tr><tr><td>Background</td><td>What fills a transparent background: "Transparent", "White" or "Black". See <a href="#background">Background</a>.</td></tr><tr><td>Size</td><td>"Unchanged" leaves the dimensions unchanged, or choose "Resize/Crop" to scale the format.</td></tr><tr><td>Color Space</td><td>Output color space. "Unchanged" leaves the color space unchanged.</td></tr><tr><td>DPI</td><td>Target DPI.</td></tr><tr><td>Color Profile</td><td>Embed one of the configured <a href="custom-.icc-color-profiles.md">.icc color profiles</a>.</td></tr><tr><td>Watermark</td><td>Apply the configured watermark to the format. It is the watermark of the pool or object type, with everything it was configured with — image, position, transparency, size (in pixels or as a percentage of the format) and tiling. See <a href="../../permissions/pools.md#watermarks">Watermarks</a>.</td></tr></tbody></table>



{% hint style="warning" %}
A preset must have a display name **and** at least one effective option. The editor disables **Apply** for an invalid preset, and the server rejects an invalid preset on save.
{% endhint %}

### Color space and color profile

From fylr **6.35.0** a **Color Space** an ICC profile can express is converted *through* that profile, and the produced file carries it: `rgb` and `srgb` through `sRGB_IEC61966-2-1_black_scaled`, `gray` and `grey` through `Generic Gray Profile`, `cmyk` through `ISOcoated_v2_eci` — so a CMYK download is what a print shop expects. An image without an embedded color profile is converted as sRGB, or, with CMYK pixels, as `ISOcoated_v2_eci`. A color space no profile expresses (`YCbCr`, `HSL`, …) is converted by channel arithmetic and leaves the file untagged, as before.

Set together, **Color Space** and **Color Profile** have to agree: a `cmyk` color space with an RGB profile is refused when the preset is saved, rather than one of the two being dropped.

`Generic XYZ Profile` and `Generic Lab Profile` are no longer offered. XYZ and Lab describe the space color management converts *through*, not image data; a file tagged with one is refused by color-managed software although the image inside it is intact. A preset that still names either does not save until it is changed to a real profile, for example `sRGB Profile` or `AdobeRGB1998`.

A format written as **BMP** is a 24 bpp TrueColor file with a classic `BITMAPINFOHEADER` and no embedded color profile, so every BMP reader, macOS included, opens it; its pixels are still converted through the chosen color profile.

### Background

From fylr **6.36.0** a custom format fills a transparent background with its `background`: `white`, `black` or a color `#rrggbb` (or `#rgb`). Empty, the default, keeps the background transparent where the file type can be; a JPG or BMP is filled with white, as they cannot be transparent. The corners of a rotation are filled the same way.

The color is an sRGB color, as a color picker gives it, and it is converted into the color space of the file, so it looks the same in an sRGB JPG, a file with another color profile and a CMYK file. A CMYK file without a color profile takes it through `ISOcoated_v2_eci`.

The preset editor sets it with the **Background** select, next to **File Type**: **Transparent** (empty), **White** or **Black**. For JPG and BMP the empty value reads **White**. The format editor of the download and the custom formats of the export manager have the same select, and the preview of the format editor shows the picture on the chosen background. The select is shown when the server's produce recipe takes a `background`, as it does from fylr **6.36.0**.

A color `#rrggbb` is set through the API, as `background` in the options of a preset (`custom_version_presets` of `POST /api/v1/config`) or of a custom format of an export; the select then offers that color too. A download can override the background with the URL parameter `background` (`background=%23996633`), and the crop tool (`POST /api/v1/eas/produce`) takes it as well.

## Permissions

{% hint style="info" %}
Available from fylr **6.36.0**.
{% endhint %}

Every preset is a format of each image, produced on demand. The permissions of pools, object types, records and collections list the presets next to the image formats in the **Download Formats** right, as `image.<name>`, and each preset is granted by itself, like every other format. This is also how users of a collection shared by link get a preset.

* A preset is **downloaded only**. The **View Formats** right does not offer it, and a pool or collection that grants a preset there is refused on save.
* The download right on the original does not grant a preset as a format. Users who may download the original still get every preset, made from the original, when they have the **Custom Formats** choice of the **Download Options** system right (see [Downloading](../../../for-users/download-and-export/downloading.md#custom-formats)).
* Users who have a preset but not the original download that preset as it is configured, in the download dialog, through a share link and in an export. The preset is made from the original for them as well, not from a format they may download, but they get only the preset and never the original. Cropping a preset, or downloading it in another size or file type, needs the download right on the original.
* A preset that crops to a fixed aspect ratio and has no pixel size is cropped by the server, around the center of the image. Every download of it has that ratio: in the download dialog, through its URL, in an export and as a saved file variant. Users who may download the original can move the crop of each image in the crop editor.
* The watermark of a preset with **Watermark** is the one of the pool that grants the preset.

### Exports

An export references a preset by its name, as it references a format. The format is made with the options the preset has in the base configuration when the export runs, so a changed preset changes the files of the next run. Once a preset is deleted, a run leaves it out, as a format the file does not have. A file for which the user of the export may download neither the preset nor the original is left out, and the export ends with warnings.

## Using a preset

When a preset applies to a file, it appears in the **Formats** list of the download options alongside the standard formats. See [Downloading](../../../for-users/download-and-export/downloading.md#custom-formats) for the user's perspective.

From fylr **6.36.0** users can also save a preset's format as a file variant of the record, from the [format editor](../../../for-users/additional-features/custom-renditions-and-crop-tool.md#saving-a-format-as-a-file-variant). The variant is the file the download gets, a preset with a watermark included, which then is part of the saved file.
