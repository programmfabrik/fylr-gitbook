# Downloading

## General Info

The **download functionality** in fylr allows users to retrieve files from records in different contexts, including **single records**, **selections**, and **entire collections**. All downloads follow the configured **rights management rules**, ensuring that users can only download files and formats they are authorized to access. Downloads may include the original file, one or more formats, metadata, and file variants, depending on system configuration and user permissions. The file is then downloaded to your device according to the selected settings.

{% hint style="info" %}
Users need the system right "Download" and "Download Formats" to be able to download files.
{% endhint %}

## Download Options

When downloading, users can configure several **download options**. These options apply consistently whether downloading a single file, a selection of files, or an entire collection.

<figure><img src="../../.gitbook/assets/v6.35-download-options.png" alt="The download dialog with the file name, file variants and custom format sections"><figcaption>The download dialog with the file name, file variants and custom format sections</figcaption></figure>

<table><thead><tr><th width="188.7734375">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Formats</td><td>All files are grouped in file classes. Select which <strong>format(s)</strong> should be downloaded, such as the original file or a specific preview or watermarked format. Only those with appropriate <strong>download permissions</strong> are shown.</td></tr><tr><td>Metadata Mapping</td><td>Choose between <strong>Default</strong>, which applies the metadata mapping configured by the administrator, <strong>Unchanged</strong>, which downloads the file with its original embedded metadata, <strong>Delete</strong>, which removes metadata from the file, or a <strong>specific metadata mapping</strong>.</td></tr><tr><td>File Name</td><td>For <strong>file naming</strong>, choose between the <strong>standard template</strong> configured by the administrator, the <strong>original file name</strong>, or enter a <strong>custom static text</strong>.</td></tr><tr><td>Download as ZIP</td><td>When downloading multiple files, choose to <strong>download the files as a ZIP archive</strong>, which bundles all files into a single compressed file.</td></tr><tr><td>Include File Variants</td><td>If records contain <strong>file variants</strong>, decide whether these variants should be included in the download.</td></tr></tbody></table>

{% hint style="info" %}
From fylr **6.35.0**, an administrator can hide individual download options per user or group with the **Download Options** system right (under *Frontend Functions*). Its three choices control whether the **File Name** section, the **Include File Variants** option, and the **Custom Formats** / **Custom Format** section are offered. Removing a choice hides that option only — the remaining formats and the download itself keep working. Existing instances keep all three enabled after the update.
{% endhint %}

### Custom Formats

{% hint style="info" %}
Format presets are available from fylr **6.34.0**. Up to fylr 6.36 they were called custom version presets, and custom formats custom renditions.
{% endhint %}

Besides the formats produced for every file (such as the original or a preview), administrators can configure **format presets** — named, ready-to-use download formats, for example "Web large (2000px JPEG)" or a square thumbnail with a watermark. Presets are produced **on demand** (the format is created the moment you download it). Up to fylr 6.35 they are offered to every user who can download the original file. From fylr **6.36.0** every preset is a format with its own download right: you get the presets your permissions grant, and if you may download the original and have the custom formats option, all of them, made from the original. A preset is for download only. Without the permission to download the original you get it as it is configured; cropping it needs the original. See [Format Presets → Permissions](../../for-administrators/readme/file-worker/custom-version-presets.md#permissions).

When a preset applies to a file, it appears in the **Formats** list of the download options alongside the standard formats. Select it like any other format; the file is produced on the fly and named after the preset. Presets are set up by administrators in the base configuration under [File Worker → Format Presets](../../for-administrators/readme/file-worker/custom-version-presets.md).

Additionally, if you have the permission to download the original file, you can create your own custom formats by clicking on "Custom Format". You can control the output size, file type, and other export options. When using **Resize/Crop**, you can also define a crop individually for each image before downloading. More info: [Custom Formats & Crop Tool](../additional-features/custom-renditions-and-crop-tool.md).

## Downloading of Single Files

Single files can be downloaded directly from a record, for example from search results (right click on a record), a collection view, or the detail view. The download action opens the download options, allowing you to select the desired format, metadata profile, and file name before starting the download.

## Downloading of Selections

To download multiple files at once, you can create a **selection** in search results or within a collection by using the lasso or CMD+Click. After selecting the desired records, the download action opens the same download options available for single files.

## Downloading of Collections

Downloading a collection allows you to retrieve **all accessible files** contained in that collection. The download can be initiated from the collection detail and uses the same set of download options as other download types. Only files and formats you are authorized to access are included.

## Download Message and User Confirmation

fylr supports displaying a **custom message before downloading** for specific users or user groups. This message appears as part of the download process and must be acknowledged before the download can proceed. It can be used to display **copyright notices**, **license terms**, or to ask users to **confirm the intended use** of the downloaded files. This can be configured in the "[Messages](../../for-administrators/messages.md)".
