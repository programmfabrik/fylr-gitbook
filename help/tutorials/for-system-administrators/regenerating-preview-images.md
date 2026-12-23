---
description: >-
  How to regenerate preview formats for one or many assets — for example after
  changing the preview format.
---

# Regenerating preview images

If you need to regenerate formats created in the Fylr [file-worker](../../../for-administrators/readme/file-worker/ "mention") for a given asset (or many assets), follow these steps:

{% hint style="info" %}
* To use Fylrs inspect mode root access is required
* **Hover the individual actions** for more information on the action
{% endhint %}

## A single file

In an assets detail view, open the "info" panel and in the "general" tab follow the link to `/inspect/files` (next to your assets ID)

<figure><img src="../../../.gitbook/assets/Screenshot 2024-12-17 at 16.32.00.png" alt=""><figcaption></figcaption></figure>

1. select the file you want to regenerate formats for - mostly you want to use the original as the source for generated formats
2. select the action that suits your needs, often a basic resync will suffice
3. confirm the the action

{% hint style="info" %}
Hover the select options for more detail on what an action produces
{% endhint %}

<figure><img src="../../../.gitbook/assets/Screenshot 2024-12-17 at 16.34.18.png" alt=""><figcaption></figcaption></figure>

Now new formats will be generated. To confirm the creation look in the detail view where we started the process and find your newly created formats.

## Multiple files

#### Generating a newly created format for existing records

After adding a new format to the fileworker, the new format is not produced automatically and will be generated for each new file uploaded to the instance.

To produce the new format for existing records, follow this list:

1. open the `/inspect/files` page of your Fylr instance
2. apply a class filter to only target files of the newly created formats file class
3. use the  `Version` select to filter only for original files.  select only `Parents`  to only show originals and not the existing formats.
4. Refresh the result list by clicking `search`  (list should show only Originals now)&#x20;
5. either select all on page, the entire search result or select the files you need
6. select action `resync`  to generate missing formats for the selected files
7. confirm the the action

{% hint style="info" %}
**To select all records in the action panel, deselect the `Parents` and `Children` checkboxes.**
{% endhint %}

#### Generating formats for all files

If formats turn out erroneous it's best to produce a new set of formats using the action `produce versions` . **This will produce formats for all selected files**.&#x20;

## Changing the file type of a preview

The recipe that generates a preview format also determines its **file type** — for example whether an image preview is produced as PNG or JPEG. To change the file type:

1. Open the base configuration and go to **File Worker → [Preview Configuration](../../../for-administrators/readme/file-worker/preview-configuration.md)**.
2. Edit the format and adjust its recipe options so it is produced in the desired file type (for example JPEG instead of PNG), then **save**.
3. The new file type applies to **newly uploaded files only**. Re-generate the files that already exist with a **resync** as described above.

{% hint style="info" %}
A resync only re-creates formats that are missing or out of date — correct formats are left untouched. If a format is **derived from another** (for example a `small` format produced from the `preview` format), re-generating the source also re-generates everything derived from it. While a file is re-processed its formats update one by one, so for a short moment not all of them are available; the file of the old type is removed as soon as the new one has been produced.
{% endhint %}

***

&#x20;

Depending on the number of selected files the resync can take some time. To confirm the successful generation of new formats find a record in the Fylr frontend and inspect the formats in the details Info tab.&#x20;

Alternatively inspect the detailed logs in the Fylr console located at the URL `<fylr url>/inspect/system/console` .

You can also watch the outstanding jobs in the **Queue Manager** at `/inspect/system/queues` — select the **`file`** queue.
