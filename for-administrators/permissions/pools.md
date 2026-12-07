---
description: >-
  Pools can be understood as folders where you can place your files or records.
  For pools, permissions can be configured so that different user groups get
  different access to the records.
---

# Pools

## Use Cases

Pools can be used to **structure** your **files** and **data**. This can be based on **content**, **permissions** or **workflows**. Some examples include:

<table><thead><tr><th width="154">USE CASE</th><th width="193">EXAMPLE POOLS</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Content</td><td><ul><li>Events</li><li>Stock Photos</li><li>Icons</li><li>Videos</li><li>Documents</li><li>...</li></ul></td><td>Structure your files and data based on content to quickly select the content you are looking for. Use different object types or masks to have different data fields in each pool.</td></tr><tr><td>Permissions</td><td><ul><li><p>Department 1</p><ul><li>Project 1</li><li>Project 2</li><li>...</li></ul></li><li>Department 2</li><li>Department 3</li><li>...</li></ul></td><td>Most common use of pools. Create pools and user groups for each department, so you, for example, can specify that each department can only access their own records.</td></tr><tr><td>Workflows</td><td><ul><li>Upload Pool</li><li>Main Pool</li><li>Archive</li><li>...</li></ul></td><td>Sometimes it can make sense to reflect your workflows as pools. All new files will be uploaded in the "Upload Pool" and once they're finished (all data has been entered) they can be moved to the "Main Pool". This does not have to be, but can be, combined with permissions so only records in the main pool can be accessed by all users.</td></tr></tbody></table>

## Working with Pools

Each FYLR installation comes with the "Standard Pool". The pool can't be deleted but **renamed** to use it for the above mentioned purposes. Pools can be structured **hierarchical**, meaning you can have super- and subordinate pools. By default, **permissions** will be **inherited** by the subordinate pools (this can be **disabled** though, please see [below](pools.md#permissions)). You can use the system pool "**All Pools**" to assign **permissions** that should **apply to all pools**. This pool is only for **administrative purposes** though, user cannot link records to this system pool.

To **create** new pools, click on the **plus** button on the lower **left**. By **default**, the pool will be created **below "All Pools".** If you **select** a pool **before** clicking on the **plus**, you can create a new pool **below** the selected one. To **delete** a pool, select it and click the **minus** button. You can **copy** a pool by selecting it and click on "Copy" on the lower right of the pool settings (please note, that the watermark settings will not be copied). Use the **filter** to search for the **name**, **description**, **reference** and **short name** of pools.

{% hint style="info" %}
Please note, that right now it's not possible to change the hierarchical structure of the pools afterwards. In that case, please create a new pool in the desired level, move all records to the new pool and delete the old one.
{% endhint %}

{% hint style="info" %}
**Optional short name of the pool**&#x20;

* Has to be unique
* Can be used for CSV imports or the API and as a deep link: `https://<your-fylr-url>/pool/<short-name>` opens the search filtered to this pool and its subordinate pools (users need to log in if the pool is not visible for anonymous users).&#x20;
* The pool info in the search then shows this link. For the deep link use only letters without umlauts, digits, `-` and `_`. Spaces, umlauts and dots break it. Upper and lower case must match.
{% endhint %}

## Pool Settings

{% hint style="info" %}
Pool settings can be extended with custom plugins.
{% endhint %}

### General

<table><thead><tr><th width="253.5">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>ID</td><td>Pool identifier. Will be assigned automatically.</td></tr><tr><td>Superordinate Pool</td><td>Create a pool hierarchy by selecting a superordinate pool. This allows you to move a pool to another level. Users need the following permissions: "View &#x26; Edit Pool", "Edit Permissions of Pool" and "Create Subordinate Pools".</td></tr><tr><td>Owner</td><td>Owner of the pool. Will be assigned automatically.</td></tr><tr><td>Contact Person</td><td>Contact person of the pool. Users can access the contact person in the pool details.</td></tr><tr><td>Name</td><td>Name of the pool how it's displayed for users.</td></tr><tr><td>Description</td><td>Description of the pool. Users can access the description in the pool details.</td></tr><tr><td>Internal Comment</td><td>Internal comment for the pool. Will not be shown anywhere else.</td></tr><tr><td>Reference</td><td>Reference of the pool. Has to be unique. Can then be used for <a href="../tools/csv-importer/">CSV imports</a> or the API.</td></tr><tr><td>Short Name</td><td>Short name of the pool. Has to be unique. Can then be used for <a href="../tools/csv-importer/">CSV imports</a> or the API and as a deep link: <code>https://&#x3C;your-fylr-url>/pool/&#x3C;short-name-of-the-pool></code> (opens your FYLR instance and preselects the specified pool, user needs to log in if the pool is not visible for anonymous users).</td></tr><tr><td>Standard XMP/IPTC/EXIF Import Mapping</td><td>Default metadata mapping which will be used when user upload a file with the standard mapping. Can be chosen when uploading files (data will be extracted from the file and written into data fields). If a metadata recipe takes parameters, the button next to it sets their values, see <a href="../metadata-mapping.md#recipe-parameters">Recipe parameters</a>.</td></tr><tr><td>Standard XMP/IPTC/EXIF Export Mapping</td><td>Default metadata mapping which will be used when user download a file with the standard mapping. Can be chosen when downloading files (data will be written into the file itself) or when exporting records (data will be written into a XML file then).</td></tr><tr><td>Standard Dublin Core Export Mapping</td><td>Default Dublin Core metadata mapping which then will be used for <a href="../readme/export-and-deep-links.md#oai-pmh">OAI/PMH</a>. Mapping does not appear in the frontend when downloading or exporting records.</td></tr><tr><td>Created</td><td>Date and time the pool was created.</td></tr><tr><td>Last Updated</td><td>Date and time of the last update of the pool.</td></tr></tbody></table>

### Watermark & Captions

#### Watermarks

**Watermark** settings can be **inherited** by subordinate pools. If you set up a watermark for a pool, all files in subordinate pools will get a watermark version. To disable this behavior

<table><thead><tr><th width="201.5">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Activate</td><td><ul><li><strong>None:</strong> no watermarks for the current pool</li><li><strong>From Parent Pool:</strong> use configuration from parent pool</li><li><strong>Enabled:</strong> activate watermarks for this specifically the current pool.</li></ul></td></tr><tr><td>Watermark File</td><td>Upload an image that should be used as a watermark for all previews. We recommend using images with a transparent background.</td></tr><tr><td>Opacity</td><td>How visible the watermark is, from 1 (barely visible) to 100 (fully opaque). Leave it empty for 50. A watermark saved with an opacity of 0 is applied with 50 and shows the field empty. A value outside 1 to 100 cannot be saved.</td></tr><tr><td>Position</td><td>Define where the watermark image should be placed on the previews. Will be ignored if "Tiled" is enabled.</td></tr><tr><td>Size</td><td>Define the size of the watermark image, in pixels or in percent of the produced version: <code>500</code> sets its longest side, <code>800x600</code> fits it into width x height, <code>50%</code> makes its longest side half of the version's longest side, <code>50%x50%</code> fits it into half of the version's width and height. A percentage goes up to 100%. The watermark image is scaled up as well as down. Leave it empty to keep the watermark at its own size. Any other value cannot be saved.</td></tr><tr><td>Tiled</td><td>Enable to cover the whole preview image with the watermark file. It will be repeated in the specified size.</td></tr></tbody></table>

{% hint style="info" %}
Please note, that watermarked preview images are only rendered, if they are specified in the [base configuration](../readme/file-worker/).
{% endhint %}

#### Captions

In **fylr**, you can render dynamic captions directly onto **preview images**. Captions can display fixed values or values from the record, giving context and improving visual identification of files. The available options allow you to customize both the content and appearance of the captions.

<table><thead><tr><th width="206.62890625">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Field</td><td><strong>Select the file field</strong> for which you want to create captions.</td></tr><tr><td>Caption</td><td><strong>Enter the caption text</strong>. This can be static text or include <strong>placeholders</strong> to dynamically render values from the record.</td></tr><tr><td>Size</td><td>Set the <strong>font size</strong> of the caption in <strong>px</strong> or <strong>%</strong>.</td></tr><tr><td>Padding</td><td>Set the <strong>spacing</strong> around the caption in <strong>px</strong>.</td></tr><tr><td>Multiline</td><td>Enable <strong>Multiline</strong> to allow the caption to wrap onto <strong>multiple lines</strong> if the text is too long for a single line. This is especially useful for longer titles or combined field values.</td></tr><tr><td>Overlay</td><td><strong>Enable the overlay option</strong> if you want the caption to be rendered <strong>directly on the image</strong> rather than below it.</td></tr></tbody></table>

{% hint style="info" %}
Please note that a **resync of all affected records** is necessary after saving the caption configuration. It is **recommended to perform this immediately**. The resync can also be triggered later via **/inspect/files**.
{% endhint %}

For a tutorial on setting up captions, please refer to "[Configuring Captions for Image Previews](../../help/tutorials/for-administrators/configuring-captions-for-image-previews.md)".

### Masks

This tab is only interesting, if you work with **multiple masks**. If you only have one mask per object type, you can ignore the settings here.

Each **object type** with pool management activated will appear here. By **default**, all records in this pool will be **rendered** in **all masks** you created for the object type(s) in the data model. If you, for example, only want the records to be rendered in one of the masks, **disable** "From Superordinate Pool" (or "From Object Type" if you're working on the pool "All Pools") and **drag** all masks that should not be rendered for records in this pool, **below** the gray line.

Imagine you have the object type "**Files**" and one mask for **images** and one mask for **videos** and let's say, one pool for a video project where you'll never have any images. It would be a waste of storage, if there would be two documents in the **ElasticSearch** **index** for the same record as they would only be used with one mask anyway. Whereas if you work with a full mask for your editors and a reduced mask for external guests, you would want all records to be rendered in both masks.

### Tags

By **default**, **all** [globally defined **tags**](tags-and-workflows.md) are **available** in all pools. If you want to **disable** certain tags in specific pools, you have to enable "**Use Individual Tags**" in the lower right. You then see all the tags above and can disable individual tags or make them a default. For more details, please refer to ["Tags & Workflows"](tags-and-workflows.md).

Tags that are "**Persistent**" globally **can't be disable** here.

### Workflows

By **default**, **all** [globally defined **workflows**](tags-and-workflows.md) are **available** in all pools. If you want to **disable** certain workflows in specific pools, you have to enable "**Use Individual Workflows**" in the lower right. You then can set up individual workflows. For more details, please refer to ["Tags & Workflows"](tags-and-workflows.md).

Workflows that are "**Persistent**" globally **can't be disable** here.

### Permissions

Define which **user / user groups** can, for example, **view, download, edit or delete** the records in this pool.

By **default**, permissions are **inherited** from superordinate pools. If you want to **disable** this for specific pools, you have to enable "**Ignore Permissions from Superordinate Pools**" in the lower right. You then can set up **individual** permissions that only apply for this pool. Permissions that are "**Persistent**" on superordinate pools **will still be applied** to subordinate pools.

Please refer to [Permissions](./) for more details.

### Janitor

If "[Allow overwriting in pools and object types](../readme/services.md#allow-overwriting-in-pools-and-object-types)" in the Base Configuration > Services > Janitor is enabled, you can set the [settings for records](../readme/services.md#settings-for-objects) per pool.
