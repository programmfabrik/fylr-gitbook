# Custom Renditions & Crop Tool

Custom renditions let you create additional versions of images with your own settings. You can control the output size, file format, and other export options. When using **Resize/Crop**, you can also define a crop individually for each image before downloading.

{% hint style="info" %}
Please note, that the custom renditions and crop tool are currently only available to users that have the permission to download the original file. From fylr **6.36.0** a user who may download a pre-defined custom rendition but not the original gets that rendition as the administrator configured it; a rendition with a fixed aspect ratio is cropped around the center of the image.
{% endhint %}

## Using Custom Renditions

The [Download Manager](../download-and-export/downloading.md) lists all available standard renditions (pre-calculated) and pre-defined custom renditions (calculated on demand).

Pre-defined custom renditions [are created by your administrator](../../for-administrators/readme/file-worker/custom-version-presets.md) and are available to all users. From fylr **6.36.0** each one has its own download right, so you see the ones your permissions grant; with the permission to download the original you see all of them. To include a pre-defined custom rendition in the download, select its checkbox.

If the preset supports cropping, a **Crop** button becomes available after the rendition is selected. Clicking it opens the Crop Editor, where you can adjust the crop for each image. If you use a crop-enabled rendition without adjusting it, the image is cropped automatically using a centered crop. From fylr **6.36.0** the crop can be adjusted for the images whose original you may download; the other images of the download are cropped automatically.

Additionally a **Custom rendition** can be created for the current download only. Select the **Custom rendition** entry to open the Crop Editor and configure your own export settings. These settings are not saved and are available only for the current download. You can optionally start from an existing preset and modify its settings.

## The Rendition Editor

The Rendition Editor contains three sections:

* **Settings** – Configure the rendition.
* **Files** – Choose which images the rendition applies to.
* **Preview / Crop Tool** – Preview the selected image and edit its crop.

### Settings

The Settings section defines how the exported images are created.

{% hint style="info" %}
Please note that pre-defined renditions provided by your administrator cannot be modified. Only the crop can be adjusted.
{% endhint %}

<table data-search="false"><thead><tr><th width="211.109375">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Start From Preset</td><td>Select a pre-defined custom rendition and all settings will be pre-filled. You can adjust all settings individually.</td></tr><tr><td>Size</td><td>"Unchanged" leaves the dimensions unchanged, or choose "Resize/Crop" to scale the rendition. See below for more details.</td></tr><tr><td>Format</td><td>Output file format. "Unchanged" leaves the format of the source file unchanged.</td></tr><tr><td>Color Space</td><td>Output color space. "Unchanged" leaves the color space unchanged.</td></tr><tr><td>DPI</td><td>Target DPI.</td></tr><tr><td>Color Profile</td><td>Embed one of the configured <a href="../../for-administrators/readme/file-worker/custom-.icc-color-profiles.md">.icc color profiles</a>.</td></tr><tr><td>Watermark</td><td>Apply the configured watermark to the rendition.</td></tr></tbody></table>

#### Size

The selected size mode determines how the exported image is generated.

**Resize/Crop** lets you define both the crop area and the output size. The crop determines **which part** of the image is used. The size settings determine **how large** the exported image will be.

The crop can use either:

* A free aspect ratio.
* A fixed aspect ratio.

When a fixed aspect ratio is selected, the crop always maintains that ratio while it is resized.

Additionally you can specify:

* Both width and height for an exact output size.
* Only a width.
* Only a height.
* Neither, to keep the cropped area at its original resolution.

The following modes resize the entire image without cropping:

* Long side
* Short side
* Width
* Height
* Unchanged

### Files Section

The Files list shows all images included in the rendition.

For each image, you can:

* Select the image to preview and edit it.
* Exclude it from the current rendition by clearing its checkbox.
* Identify additional file variants when they are included in the download.
* See whether a crop has already been applied.

Each image can have its own crop.

### Preview / Crop Tool

The Preview displays the selected image together with the Crop Tool.

An output badge shows the final pixel dimensions that will be exported for the selected image.

{% hint style="info" %}
If the requested output size is larger than the available image resolution, the preview displays an **Upscaling** warning.
{% endhint %}

The Crop Tool is available only when the rendition uses **Resize/Crop**. It lets you select exactly which part of an image will be included in the exported file. Zooming and panning only change the view. They do not affect the crop itself.

#### Basic controls

<table data-search="false"><thead><tr><th width="185.875">ACTION</th><th>SHORTCUT / GESTURE</th><th>EFFECT</th></tr></thead><tbody><tr><td><strong>Zoom</strong></td><td>Mouse wheel / pinch</td><td>Zoom the view in/out. Crop unchanged.</td></tr><tr><td><strong>Pan</strong></td><td>Right‑drag, or left‑drag on empty canvas</td><td>Move the view. Crop unchanged.</td></tr><tr><td><strong>Move crop</strong></td><td>Left‑drag inside the frame</td><td>Reposition the crop over the image.</td></tr><tr><td><strong>Resize crop</strong></td><td>Drag the edge/corner handles</td><td>Resize; the opposite edge stays anchored (directional).</td></tr><tr><td><strong>Keep proportions</strong></td><td><strong>Shift</strong> while resizing</td><td>Locks the current ratio during the drag.</td></tr><tr><td><strong>Resize from center</strong></td><td><strong>Alt</strong> while resizing</td><td>Symmetric around the crop center.</td></tr><tr><td><strong>Crop follows view</strong></td><td><strong>Alt</strong> + wheel / <strong>Alt</strong> + drag</td><td>"Viewfinder" mode: the frame stays fixed on screen and the crop region follows the zoom/pan.</td></tr><tr><td><strong>Fit toggle</strong></td><td>Double‑click</td><td>Alternates between <em>fit the crop</em> (centered, large) and <em>fit the whole image</em>.</td></tr><tr><td><strong>Rotate 90°</strong></td><td>Toolbar rotate‑left / rotate‑right</td><td>90° steps.</td></tr><tr><td><strong>Straighten (fine)</strong></td><td>Bottom dial, or the <strong>straighten tool</strong> (draw a line along an edge that should be level)</td><td>Fine rotation; the exported result is rotated then cropped.</td></tr><tr><td><strong>Select whole image</strong></td><td>Toolbar "whole image" button</td><td>Crop = the entire image (honoring the ratio).</td></tr><tr><td><strong>Fit view</strong></td><td>Toolbar "fit" button</td><td>Fit the whole image in the view.</td></tr><tr><td><strong>Shortcuts help</strong></td><td><strong>?</strong> button (top‑right)</td><td>Opens a popover cheat sheet of these shortcuts.</td></tr></tbody></table>

#### Rotating and straightening

In **Resize/Crop** mode, you can adjust the image orientation before export.

The Crop Tool supports:

* Rotation in 90° steps.
* Fine straightening using the rotation control.
* Automatic straightening by drawing a reference line along an edge or horizon.

These adjustments are applied to the exported image before it is cropped.

### Saving a rendition as a file variant

From fylr **6.36.0** the rendition editor can save a rendition as a file variant of its record, so you do not have to crop the image a second time in the record's variant editor. This works for a custom rendition and for the crop of a pre-defined one. The **⋮** next to **Apply** offers:

* **Selected image**: *Save as variant* and *Save as preferred variant* save the selected image. The editor stays open, so you can crop and save one image after the other.
* **All images (n)**: *Apply and save as variants* and *Apply and save as preferred variants* save every image the count includes, apply the rendition and close the editor.

The variant is the file the download gets, with the size, format, quality, DPI and watermark of the rendition. It is named after the rendition and added next to the existing variants, in the file field or in the row of the nested table that holds the file. Only the *preferred* options make it the preferred file. Saving changes the record, so you need the permission to edit it; an image that could not be saved is listed with the reason. Not saved and not counted are images excluded from the rendition, images the rendition would not change, files of linked records and files in a nested table inside another nested table.

While the download dialog is open, the **Files** list marks a saved image with a green save icon (*Saved as file variant*). The download gets the files the dialog was opened with: a variant saved from it is not downloaded as well, also not with **Include File Variants**.

## Video Editor

{% hint style="info" %}
From **fylr 6.35.0**.
{% endhint %}

A video asset opens its own editor from the variant editor, next to the image one. It previews every edit in the browser and produces the new version on the server:

<figure><img src="../../.gitbook/assets/v6.35-video-editor.png" alt="The video editor with the timeline and its filmstrip"><figcaption>The video editor with the timeline and its filmstrip</figcaption></figure>

* **Trim** with snapping handles on the timeline, a range loop and keyboard shortcuts (a help sheet lists them); the timeline zooms and scrolls, and its filmstrip is drawn from the frames the server produces for the player.
* **Rotate**, **mirror**, **crop** (the preview shows only the cropped region), **mute** and **scale** to an output height.
* **Colour correction** — white balance, tone and presence controls — previewed live.
* A **variant thumbnail** picked from any frame, and an output **format**: MP4, MOV or M4V.

The preview plays the best playable rendition up to 1080p and falls back to the original for a codec the browser cannot decode. **Create and continue** keeps the editor open to derive the next version from the same source. The version is produced asynchronously; it appears in the file's versions once it is done.

The video editor is a licensed feature: it is offered only when the fylr license includes the video editor. On localhost it is always available.
