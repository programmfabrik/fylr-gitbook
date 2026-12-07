---
description: >-
  In this section you can make settings for so-called deep links, IIIF and the
  OAI/PMH interface, upload XSLT files for exports and set how long signed file
  URLs stay valid.
---

# Export & Deep Links

## Use system object ID (instead of UUID)

If enabled the URL of the detail view uses the system object ID instead of the UUID. From fylr 6.36.0, the links of [workflow emails](../permissions/tags-and-workflows.md#action) to the detail view follow it too.

## Deep Link Settings

If enabled, deep links can be used to access records in the system. The deep link releases are technically solved via the API interface `/api/objects`.

{% hint style="info" %}
Please note: you have to assign permissions to the system user "Deep Link" so the links are working. Users also need the system right "Deep Links" to access the links in the detail view.
{% endhint %}

### Access by ID

Allows direct access by the object ID. Example: https://\<your-fylr-url>/api/v1/objects/id/\<id>.

{% hint style="info" %}
Caution: Because these object IDs are continually assigned, it can be a security risk to enable this option. A user who is made aware of a deep link can guess further deep links. For all deep links, however, the system user "Deep Link" must have access to the records for them to work.
{% endhint %}

### Access by Column

Allows access by specific values in object type columns (they have to be unique). Example: https://\<your-fylr-url>/api/v1/objects/column/\<object-type>/\<name-of-unique-column>/\<value>.<br>

### Embed Linked Records

Decide whether you want to embed linked records in the xml that can be accessed via a deep link or not. Linked records are for example persons, locations, keywords. If you want to include not only the standard text and the id of those linked records but all the data from these object types (like name and contact information of the photographer), you need to choose an option that's not "No records".

| OPTION                                                  | DESCRIPTION                                                                                                                                                                                    |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All                                                     | The data of the linked records of all object types will be included in the xml file that can be accessed via a deep link.                                                                      |
| Records not included in the main search                 | Only data of the linked records of object types that are not shown in the main search will be included in the xml file that can be accessed via a deep link.                                   |
| Records not included in the main search, unless reverse | Only data of the linked records of object types that are not shown in the main search, unless they are reverse records, will be included in the xml file that can be accessed via a deep link. |
| No records                                              | The data of the linked records will never be embedded.                                                                                                                                         |

### Depth of Linked Records (1-9)

Define how many levels of linked records should be embedded. Choose "1" if you for example want to embed all the fields from the object type "Photographer" that is linked to your images (like name, contact information, etc.). If the photographer record itself links to another object type (i.e. locations) and you want this data in the xml of the image record, choose a depth of "2".

### IIIF REQUIRED STATEMENT

When IIIF is used, FYLR supports the [Presentation API 3.0](https://iiif.io/api/presentation/3.0). The manifest is assembled automatically depending on the mask requested. See [https://iiif.io/api/presentation/3.0/#requiredstatement](https://iiif.io/api/presentation/3.0/#requiredstatement) for  details. You should use the required statement for copyright information and general information about your database.

#### Label

The label of the required statement.

#### Value

The text for the required statement, this is formatted as [Markdown](https://commonmark.org) with Table, Strikethrough, Linkify and TaskList enabled.

From fylr 6.35.0, label and value may contain [placeholders](#iiif-placeholders).

### IIIF RIGHTS (URL)

From fylr 6.35.0. The URL of a license or rights statement, for example `https://creativecommons.org/licenses/by/4.0/` or `http://rightsstatements.org/vocab/InC/1.0/`. It becomes the manifest's [`rights`](https://iiif.io/api/presentation/3.0/#rights) property. The value may contain [placeholders](#iiif-placeholders); a localized field resolves in the first database language.

The Presentation API allows only a URI there. From fylr 6.36.0, the value has to result in exactly one `http` or `https` URL once its placeholders are replaced:

* The base configuration marks a value that can never do so, such as text next to the URL, and refuses to save it. A value stored earlier stays until it is changed.
* A record for which the value results in anything else shows `http://invalid/?error=rights+is+not+a+single+url&value=<value>` as the rights of its manifest, with the value it got. The standard of a weblink is its link text when one is entered, so use `%foto.rights_link.url%` for its URL.
* Text for the viewer, such as the name of the license, belongs in the [required statement](#iiif-required-statement).

Up to fylr 6.35, a value that does not start with `http://` or `https://` is left out.

### IIIF MASK

From fylr 6.35.0. The name of the mask whose fields fill the metadata of the IIIF manifest. An object type without a mask of that name uses the best mask of the requesting user. A mask named in the deep link (`mask/<name>`) takes precedence.

### IIIF PLACEHOLDERS

From fylr 6.35.0, the required statement and the rights may contain placeholders in the form `%<object type>.<field>%`, for example `%foto.rights%`. They are replaced with the values of the record:

* On the manifest, a placeholder resolves against the fields of the record itself.
* On a canvas (one file of the record), it also resolves against the fields along the path from the file to the record, such as the nested or reverse-nested record that holds the file.
* When the record's own fields leave the required statement or the rights empty and every canvas resolves it to the same value, the manifest takes that value. A canvas carries its own required statement or rights only where it differs from the manifest's.
* A placeholder resolves only for fields the manifest's mask shows; for an embedded object type that is the mask set for the embedding field.
* A placeholder that does not resolve is removed. Each language of the required statement is filled with the values of that database language.
* From fylr 6.36.0, a value in which no placeholder resolves counts as empty, also when it has text between its placeholders, such as `%foto.rights%, %foto.license._standard%`: the manifest then takes the value its canvases share instead of showing only `,`, and a rights URL around an empty placeholder is left out.
* From fylr 6.36.0, a field of a custom data type offers its standard as `%<object type>.<field>._standard%` and each sub field its plugin maps as `%<object type>.<field>.<sub field>%`. For a weblink, `%foto.rights_link.url%` is its URL, also when a link text is entered (the link text becomes the weblink's standard). A localized standard or sub field resolves in each language of the required statement; `%foto.rights_link._standard.de-DE%` names one language. The field alone, `%foto.rights_link%`, names no value.

## XSL Transformations

When exporting records as xml, a default FYLR structure is used. If you want to export data in a specific xml format, you can use XSLT. You can define multiple transformations that can be accessed in the xml export settings.

{% hint style="info" %}
Stylesheets run in Saxon-HE 12, which supports XSLT 1.0 to 3.0.
{% endhint %}

### XSLT File

Upload a valid XSLT file.

From version 6.35.0, the stylesheet works on the exported XML alone: it loads no other document, file or URL (`document()`, `doc()`, `unparsed-text()`, `xsl:include`, `xsl:import`) and cannot use `xsl:result-document`. Keep lookup tables in variables of the stylesheet itself. Files of a folder or URLs can be opened to stylesheets by the system administrator, see [Allowing files or URLs](../../for-system-administrators/installation/README.md#allowing-files-or-urls).

### Name

Technical name. Use letters, digits, `-` and `_`.

In the Deep-Link interface, this XSLT can be applied by using `format/xslt/<xslt-name>`.

In the OAI/PMH interface, this is used as a metadata format (`metadataPrefix=xslt-<name>`). A row without a name is offered as just `xslt-`.

From fylr 6.36.0, the field is shown when deep links or OAI/PMH are switched on. Up to fylr 6.35, it is shown only when OAI/PMH is switched on.

### Display Name

The display name will be shown in the export settings.

### Description

Description of the format (optional).

### **Custom Content-Type**

This optional field allows you to manually define the `Content-Type` header returned by a Deeplink endpoint when an XSLT transformation is applied.

In most cases, **you do not need to set anything here**.

If the field is left empty (recommended), the system assumes that the XSLT produces **XML**.

You should only provide a custom value if:

* Your XSLT transformation does **not** produce XML (e.g., JSON, HTML, plain text), **and**
* Your consuming client strictly relies on the correct `Content-Type` header.

### Use for deep links with /api/v1/objects

Allow this XSLT to be used in the [Deep Link interface](#deep-link-settings).

### Use for OAI/PMH

Allow this XSLT to be used in the [OAI/PMH interface](#oai-pmh).

{% hint style="info" %}
Please note: since the OAI/PMH standard requires XML, make sure that the XSLT produces valid XML. Otherwise an internal parsing error can occur in the OAI/PMH endpoint.
{% endhint %}

### OAI/PMH only

These settings are only relevant if the XSLT transformation is intended for use with OAI/PMH. In all other cases, these can be ignored.

#### Schema

XML Schema. Used for the namespace (`xmlns`) of the exported records.

#### Namespace

XML Namespace. Used as the namespace of the exported records.

#### XPath Query

For the OAI/PMH format, the result of the XSLT must be split into single objects, which will then each be included in the `<record>` nodes. The XPath defines the node in the *resulting XML after the XSLT* has been applied, at which each new record starts. The XPath must include the XML namespace prefix, if the XSLT includes a namespace in the output.

E.g. the resulting XML of a XSLT transformation has the following structure:

```xml
<lido:lido xmlns:lido ="http://www.lido-schema.org">
  <!-- object #0 -->
  <lido:lido>
    <lido:lidoRecID>001</lido:lidoRecID>
    <!-- [...] -->
  </lido:lido>
  <!-- object #1 -->
  <lido:lido>
    <lido:lidoRecID>002</lido:lidoRecID>
    <!-- [...] -->
  </lido:lido>
</lido:lido>
```

The XPAth to separate the distinct records is

```xml
lido:lido/lido:lido
```

This will result in the following output in the OAI/PMH endpoint for a `?verb=ListRecords` request:

```xml
<?xml version="1.0" encoding="utf-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/">
  <request verb="ListRecords" metadataPrefix="xslt-lido">/api/v1/oai</request>
  <ListRecords>
    <record>
      <!-- object #0 -->
      <header>
        <!-- [...] -->
      </header>
      <metadata>
        <lido:lido>
          <lido:lidoRecID>001</lido:lidoRecID>
          <!-- [...] -->
        </lido:lido>
      </metadata>
    </record>
    <record>
      <!-- object #1 -->
      <header>
        <!-- [...] -->
      </header>
      <metadata>
        <lido:lido>
          <lido:lidoRecID>002</lido:lidoRecID>
          <!-- [...] -->
        </lido:lido>
      </metadata>
    </record>
  </ListRecords>
</OAI-PMH>
```

This parameter is **only necessary** if the XSLT generates XML with a top level structure which contains the distinct objects. If there is no top level object, and all objects are directly on the top level, and the number of top level objects matches the number of requested records, no XPath is necessary. Fylr will match each top level object implicitly into the OAI/PMH `<record>` nodes.

E.g. three records are exported into XML, and the resulting XML of a XSLT transformation has the following structure with exactly three top level objects:

```xml
<object>
  <!-- object #0 / 3 -->
</object>
<object>
  <!-- object #1 / 3 -->
</object>
<object>
  <!-- object #2 / 3 -->
</object>
```

In this case, each top level `<object>` element will be used for `<record>`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/">
  <request verb="ListRecords" metadataPrefix="xslt-lido">/api/v1/oai</request>
  <ListRecords>
    <record>
      <!-- record #0 / 3 -->
      <header>
        <!-- [...] -->
      </header>
      <metadata>
        <object>
          <!-- object #0 / 3 -->
        </object>
      </metadata>
    </record>
    <record>
      <!-- record #1 / 3 -->
      <header>
        <!-- [...] -->
      </header>
      <metadata>
        <object>
          <!-- object #1 / 3 -->
        </object>
      </metadata>
    </record>
    <record>
      <!-- record #2 / 3 -->
      <header>
        <!-- [...] -->
      </header>
      <metadata>
        <object>
          <!-- object #2 / 3 -->
        </object>
      </metadata>
    </record>
  </ListRecords>
</OAI-PMH>
```

### **Responsibility & Support**

Please note:

* The **content generated by an XSLT** is entirely determined by the XSLT itself.
* We **cannot provide support for invalid output** caused by custom XSLT transformations.
* The correctness and validity of the transformed data are the responsibility of maintainer who created or uploaded the XSLT.

However:

* If you need assistance **creating** an XSLT or want us to develop one for you, we are happy to help on request.

## OAI/PMH

The Open Archives Initiative Protocol for Metadata Harvesting (OAI-PMH) is a protocol developed for harvesting metadata descriptions of records in an archive so that services can be built using metadata from many archives. An implementation of OAI-PMH must support representing metadata in Dublin Core, but may also support additional representations.

Enable OAI/PMH to let others harvest your data that's stored in FYLR. Harvesters get the records the system user `oai_pmh` may see, see [Rights Management](../oai.md#rights-management). The tutorial [Setting up OAI/PMH](../../help/tutorials/for-administrators/setting-up-oai-pmh.md) goes through the whole setup.

More information about the standard can be found here: [http://www.openarchives.org/](http://www.openarchives.org/).

### Repository Name

Name of the OAI/PMH repository.

This information will be provided by the `Identify` verb as `repositoryName`

### Namespace

Freely definable OAI Identifier Namespace.

Records can be requested using `oai:<namespace>:<uuid>` in the URL.

### Maximum Number of Records for ListRecords

Limit the number of records per page for the verb `ListRecords`.

### Embed Linked Records

As for the XML export, linked records are not loaded and embedded in the XML Document:

* If the option "All" is selected, all linked records are loaded and embedded during the export.
* If "Not included in main search" option is selected, all linked records that are not included in the main search are loaded.
* If "None" is selected, no linked records are loaded, but only the standard is exported.

### Depth of Linked Records (1-9)

When linked records are loaded and merged, this depth defines how many levels of linked records are loaded (`1` - `9`). See [above](export-and-deep-links.md#depth-of-linked-records-1-9).

### TAG-SETS

Tag filters can be used to specify more sets for OAI/PMH. Each tag filter specifies a set. If a tag filter set is requested, all records are returned where the tag filter matches.

Tag filter sets have the prefix `tagset:`, for example `<setSpec>tagset:sample_tagfilter</setSpec>` for all records that match the tag filter `sample_tagfilter`. Harvesters request the set with the prefix, `set=tagset:sample_tagfilter`.

To get a list of all available sets, use the verb `listSets` (see [http://www.openarchives.org/OAI/openarchivesprotocol.html#ListSets](http://www.openarchives.org/OAI/openarchivesprotocol.html#ListSets)).

#### Set Name

Technical name of the set.

#### Tag Filter

Definition of the tag filter.

### Administrator Email

This information will be provided by the `Identify` verb as `adminEmail`.

## URL Signature

The file URLs in the answers of the API, such as the URLs of the files of a record, are signed. A signed URL loads its file without a login and without a further check of the permissions until it expires. The settings below give the validity in days, counted from the next full hour. `0` leaves the URLs unsigned.

### Maximum Expiration in Days (Export)

Default: `7`. The most days an API request can ask for with the parameter `file_url_expire` of `/api/v1/db`, the search and `/api/v1/eas`. A request asking for more gets URLs signed for this many days; users with the system right `system.root` get the days they ask for. An export made through the API signs the file URLs of its records for at most this many days (`file_url_expire_days`), also for `system.root`; an export asking for more is not saved.

With `0`, a request that asks for a validity gets unsigned URLs, except for `system.root`, and an export can only have unsigned URLs. This maximum does not cap the [default expiration](#default-expiration-in-days), which applies to the requests that do not ask for a validity.

{% hint style="warning" %}
The web DVD player needs signed URLs. It uses the URL the record has, signed for the [default expiration](#default-expiration-in-days), or else asks for a URL signed for one day, which this maximum caps. With both settings at `0`, the player cannot show a web DVD to users without the system right `system.root`: it says that the web DVD was not found.
{% endhint %}

### Default Expiration in Days

Default: `1`. The validity of the file URLs in the answers of `/api/v1/db`, the search and `/api/v1/eas` when the request does not ask for one with `file_url_expire`. These are the URLs the web frontend gets with the records. The [maximum](#maximum-expiration-in-days-export) does not cap it. `0` leaves these URLs unsigned.

### Expiration in Days for File Link over OAI/PMH

Default: `0`. The validity of the file URLs in the records [OAI/PMH](#oai-pmh) delivers. `0` leaves them unsigned.

### Expiration in Days for File Link over /api/objects

Default: `0`. The validity of the file URLs in the records a [deep link](#deep-link-settings) delivers. `0` leaves them unsigned.
