---
description: This is a glossary of fylr related terms.
---

# Glossary

### File Variant

Another file in a file field next to the original, uploaded or made with a tool and saved: a crop, a rotated image, a trimmed video, a retouched edit. Each variant has its own [formats](glossary.md#format). Short form: Variant.

### File Version

-> see ["Format"](glossary.md#format)

### Format

Output of a file in a given size, file type and quality, for example "Preview small", "Web JPG 1920 px" or a PDF made from a DOCX. fylr produces the formats of a file from its original after the upload, as set in the [file worker](../for-administrators/readme/file-worker/), or when it is downloaded (custom formats and [format presets](glossary.md#format-preset)). The unchanged file is the original format. Long form: Output Format.

Up to fylr 6.36 the user interface called formats versions or renditions. In the API a file lists its formats under `versions`.

### Format Preset

A custom format the administrator names and configures, offered in the download dialog and the export manager and produced when it is requested. See [Format Presets](../for-administrators/readme/file-worker/custom-version-presets.md).

### Record Version

State of a record after saving. Each time a record has been saved, a new version of the record is created. Short form: Version.

### Rendition

-> see ["Format"](glossary.md#format)

### Version

-> see ["Record Version"](glossary.md#record-version). Up to fylr 6.36 the user interface also used "version" for a [format](glossary.md#format).
