---
description: >-
  Map metadata between the XMP/IPTC/EXIF tags in a file and the fields of a fylr
  record — on upload (import) and on download (export).
---

# Metadata Mapping

A **metadata mapping** connects the metadata **tags** embedded in a file (XMP, IPTC, EXIF) with the **fields** of a fylr record. It works in both directions:

* **Import** — when a file is **uploaded**, the mapping reads tags from the file and writes them into the record's fields.
* **Export** — when a file is **downloaded**, the mapping writes the record's field values into the file's metadata.

A mapping is a named **profile** of individual rules, each pairing one field with one metadata tag. A profile can be chosen by the user when uploading or downloading a file, or set as a default per object type or pool — see [How to Set Default Metadata Mappings](../help/tutorials/for-administrators/default-export-metadata-mappings.md).

{% hint style="info" %}
Using a mapping needs the system right **Import Metadata** / **Export Metadata** (at least _Standard Profile Only_).
{% endhint %}

## Tags

Each rule targets a metadata tag. Standard XMP, IPTC and EXIF tags can be picked from the list. From fylr **6.34.0**, an **export** mapping can additionally write a **custom XMP tag**: type any `XMP-<group>:<tag>` path into the tag field.

* For a **known group** (for example `dc`), fylr extends the built-in table so the tag lands in its real namespace.
* For an **unknown group**, fylr defines the tag on the fly with an ExifTool-convention namespace named after the group.

Only XMP is extensible — custom EXIF or IPTC tags cannot be created. Custom tags typed starting with a lower-case letter are matched case-insensitively on import, so a round-trip mapping reads back what it wrote (ExifTool stores every tag with its first letter capitalized).

### Digital Source Type

The tag `XMP-iptcExt:DigitalSourceType` says how a file was made, for example that an image was created or edited with generative AI. From fylr **6.36.0**, the profiles **EXPORT (replace)**, **EXPORT (merge)** and **IMPORT** offer it as **Digital Source Type** in the **Rights** tab, under **Origin**. In earlier versions, add the tag as a custom field of the mapping: click **+** below the mapping and pick the tag.

The fylr field has to hold the full term of the [IPTC vocabulary](https://cv.iptc.org/newscodes/digitalsourcetype/), for example:

| Term                                                                                  | Meaning                     |
| ------------------------------------------------------------------------------------- | --------------------------- |
| `http://cv.iptc.org/newscodes/digitalsourcetype/trainedAlgorithmicMedia`              | Created using Generative AI |
| `http://cv.iptc.org/newscodes/digitalsourcetype/compositeWithTrainedAlgorithmicMedia` | Edited using Generative AI  |

## Value shape — the _Typ_ selector

A tag can hold a single value, a list of values, or values localized per language. The mapping editor's **Typ** selector picks how a field's value is written:

* **single value** — one joined string.
* **list** — one entry per value (an XMP _Bag_ or _Seq_).
* **localized** — one value per language (an XMP _lang-alt_ structure).

From fylr **6.34.0** the offered options follow the selected tag's real capability: a built-in tag shows its fixed shape as pre-set, locked checkboxes (only the list opt-out — write a single joined value instead of a list — stays selectable where the tag supports lists), while a custom tag offers the options freely.

## Field types

Most field types round-trip through a mapping. A few notes:

* **Date ranges** (`daterange`) — from fylr **6.34.0** a daterange can also be **imported**, completing the export that already existed. The import reads the "from – to" form fylr's own export writes (including a single date and open-ended ranges), so a daterange survives an export/re-import cycle. Arbitrary external date-range metadata is not parsed, as there is no standard representation for it.
* **Linked and nested fields** — a mapping can target a field of a linked object through the linked object type's **preferred mask**, which governs how the linked record is loaded and mapped.

### Multi-column linked objects (import)

An import mapping can address **several columns of the same linked object** — for example a nested keyword's name and its localization. The columns zip positionally into one linked object per row:

* the **first** mapped column is the **lookup key**;
* a **key match** links the existing object (the file's further columns are discarded — a file import never edits a shared vocabulary record);
* an **unmatched key** creates the linked object with all imported columns;
* when several existing objects share the key name, the further columns pick the one the file agrees with.

Localized values are compared only for the languages both sides have, since exported files fill missing translations with the fallback language. All addressed columns must be part of the linked object type's preferred mask.

## Recipe parameters

A metadata recipe can take parameters, for example the prompt of an AI recipe of a plugin. When one does, a button next to the import mapping opens **Recipe Parameter Configuration**, where their values are set: in the metadata mapping, for the standard import mapping of an [object type](permissions/object-types.md) and of a [pool](permissions/pools.md), in the [upload settings of a collection](../for-users/quick-access/collections-and-presentations.md#upload-settings), in the [metadata task](../for-users/additional-features/background-tasks.md#metadata) and in the upload. The upload, the collection and the task offer only the parameters the recipe marks as user editable. The values are merged per parameter: those of the object type override those of the mapping, those of the pool override both, and those of the collection, the task or the upload override all.

### Placeholders

A text value can contain placeholders, which are replaced with the values of the record when the metadata task maps a file onto it and when a file uploaded into a collection creates a record. Surrounding spaces of the result are removed, and a placeholder `%<object type>.…%` without a value is replaced by nothing. From fylr **6.36.0**, so are an empty standard text and the IDs that the record a collection upload creates does not have yet.

From fylr **6.36.0**, a **?** next to the title **Recipe Parameter Configuration** lists the placeholders of the object type, where the object type is known, for example in a metadata mapping for one object type and in the settings of an object type. The upload dialog shows none: a file mapped there has no placeholders replaced.

| Placeholder | Value |
| ----------- | ----- |
| `%_system_object_id%` | The system object ID of the record. |
| `%_global_object_id%` | The global object ID of the record. |
| `%<object type>._id%` | The object ID of the record. |
| `%<object type>._version%` | The version of the record. |
| `%<object type>._pool.name%` | The name of the pool of the record; `%<object type>._pool.name.<language>%` in one frontend language. |
| `%_standard.1.text%`, `%_standard.2.text%`, `%_standard.3.text%` | The standard texts of the record; with `.<language>` (`%_standard.1.text.de-DE%`) in one database language. |
| `%<object type>.<field>%` | The value of a field of the record: text, string, number, date, date range, date and time, or boolean (`true` or `false`). Dates and numbers are formatted as in the first database language. A multilingual field gives the value of the first database language that has one, with `.<language>` (`%foto.title.de-DE%`) the value in that language. |
| `%<object type>.<field>._standard.1.text%` (`2`, `3`) | The standard texts of the record a link field links to; with `.<language>` in one database language. |
| `%<object type>.<field>._standard%`, `%<object type>.<field>.<sub field>%` | For a field of a custom data type, its standard and each sub field its plugin maps, for example `%foto.rights_link.url%`; localized ones also with `.<language>`. |

Only the fields of the record itself are offered, not those inside nested fields or reverse-nested records.

## Warnings from a recipe

A metadata recipe's mapping configuration can declare `json_warnings` next to `json_error` (from **6.35.0**): a gjson path to a list of strings in the metadata the recipe produced. Unlike an error, a warning does not fail the mapping — the values apply, and the background task writes one **WARNING** line per warning, naming the recipe. The task log links the event of every recipe run as `event #<id>`, and that event's **Run** section on `/inspect` shows the exact command that was executed, its arguments and its output.
