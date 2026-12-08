# /produce

Produce a new original from an original file: crop, rotate, mirror and scale images, and trim, crop, rotate, scale, mute and color-correct videos. The new file gets a new id, `eas_parent_id` set to the parent, `is_original` `true` and the name `<parent base name>-produced.<format>`. It produces its own versions, also when the parent was uploaded with `produce_versions` false.

With `custom`, or a `custom_version_preset` naming one, the new file is the image a download of that custom version gets from the parent, as `/export` delivers it: crop and rotation, format, size, quality, DPI, color space and profile, background and, with `watermark`, the watermark and caption of the `obj_uuid` record. The file keeps these options: a resync that produces it anew (`resync_force_metadata`) makes the same image, with the watermark and caption the record has then.

Checked in this order: read-only mode (`ReadOnlyMode`), the body (`RequestParseError`), `eas_parent_id` (`EasNoParentID`), the custom version (see `custom`), `eas_parent_id` again (an id that matches no file `404` `ResourceNotFound`, a version `ProduceOriginalOnly`), the parent's class and extension (`ProduceExtensionNotSupported`, before the rights), the rights, the `obj_uuid` record of a watermark (`ServerGeneric`), `format` (`ProduceFormatNotSupported`), `colorspace` and `colorprofile` (`RecipeParamUnsupportedValue`), `background` (`RecipeParamRegexMatch`, `RecipeParamUnsupportedValue` for a video parent).

The caller must see the parent's original and may produce from it if it uploaded the parent, has `system.root` (also for a parent no record uses) or holds `write` plus `asset_upload` with `allow_update_and_remove` on a record using it, as for `POST /eas/{fileId}`. There is no `401`: a missing or invalid token is an anonymous request (served as `deep_link` if deep linking is enabled) and is rejected with `403`.

The file is produced asynchronously: the response returns the new file in `processing` state, poll `GET /eas/{fileId}` until its `status` is `done` or `failed`. The transformation itself is checked by that job: an invalid one (see `transform`, `trim`, `color`, and a `colorprofile` for another color space than `colorspace`) is answered with `200`, and the file ends `failed`.

Differs from easydb 5: easydb 5 accepts a `description` field (optional l10n) in the produce body; **fylr** ignores it — the request only reads `eas_parent_id`, `format`, `transform`, `trim`, `mute`, `color`, `height`, `colorspace`, `colorprofile`, `background`, `custom` and `custom_version_preset` (the last five are fylr-only).

### Image and video parents

From version 6.35.0 the parent file may be a video; before that, only images were accepted. Which options apply — and which target formats are valid — depends on the class of the parent:

* **Image parents** accept `format` (`jpg`, `jpeg`, `jp2`, `png`, `tif`, `tiff`, `bmp`, `gif`, `psd`, `webp`) and `transform` (`rotate-z` by any angle, `rotate-x` / `rotate-y` to mirror, `crop`).
* **Video parents** accept `format` (`mp4`, `mov`, `m4v`) and `transform` with the same semantics, but restricted to rotations in steps of 90 degrees and with crop width and height rounded down to even values (a codec requirement). In addition they accept `trim` (`start` / `end` in seconds on the source timeline), `mute` (drop all audio streams), `height` (scale to that height, keeping the aspect ratio) and `color`.

`color` is the classic set of grading controls — `temperature`, `tint`, `exposure`, `contrast`, `highlights`, `shadows`, `whites`, `blacks`, `saturation`, `vibrance` and `hue`. Every one of them is neutral at `0`, omitted ones keep the source value, and unless documented otherwise the valid range is `-100` to `100`. They are applied after the transformations, in the order white balance, tone curve, saturation and hue, vibrance.

Producing from a video needs a license with the **video editor** capability. Without it a video parent is refused with `LicenseNoVideoEditor`, and `GET /api/v1/settings` reports `capabilities.video_editor: false`, so the web frontend does not offer the video editor. An instance on localhost always has the capability.

Which extensions can be produced at all is decided by the produce recipes of the file worker, one per class; from version 6.35.0 that recipe's extension list is the only gate, which also makes `webp` sources producible.

### Custom versions

From version 6.36.0 the request takes a custom version: `custom` with the options of an [export custom version](../../../../for-administrators/readme/file-worker/custom-version-presets.md#options), or `custom_version_preset` with the name of a preset. The new file is the image a download of that custom version gets from the parent, with its crop and rotation, format, size, quality, DPI, color space and profile and background. Only `eas_parent_id` goes with them, any other property is `400` `RequestParseError`; a custom version needs an image parent.

A custom version with `watermark` needs `obj_uuid`, a record that holds the parent: the new file gets the watermark and caption of that record. The file keeps its options, a resync that produces it anew makes the same image, with the watermark and caption the record has then.

### `POST /eas/produce`

{% openapi src="../../../../.gitbook/assets/fylr-openapi.yml" path="/eas/produce" method="post" %}
[fylr-openapi.yml](../../../../.gitbook/assets/fylr-openapi.yml)
{% endopenapi %}
