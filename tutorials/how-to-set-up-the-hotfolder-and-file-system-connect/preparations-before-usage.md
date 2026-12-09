---
description: >-
  Before using the Hotfolder or File System Connect, some preparations are
  necessary. Most settings can be made by an administrator, but in some cases
  also a system administrator is needed.
---

# Preparations Before Usage

## Hotfolder

In a **typical** installation of FYLR, this is already **done**. But in some instances this still has to be done by a **system administrator**. There is no harm in trying to use the Hotfolder without this step first and if FYLR refuses to give you the Hotfolder URL and points out this requirement instead, you know that this needs to be done.

You need **access** to the **configuration** of FYLR, typically a file called `fylr.yml` and you need to **restart** FYLR to make it re-read its **configuration**.

Here is the entry, that **needs** to be set in the **configuration**: (with some hierarchy above the entry for orientation)

```
fylr+:
  services+:
    api+:
      webDAVHotfolderPath: "/srv/hotfolder"
```

The **path** given needs to make sense inside the _**container**_**&#x20;filesystem** hierarchy.

Typically, the path is mapped to the outside of the container to the server file system, for space requirements or persistence. The [docker-compose.yml](../../_assets/docker-compose.yml) given in our [installation instructions](../../for-system-administrators/installation/linux-docker-compose/) does this implicitly by mapping an outside directory to `/srv` inside the container.

## File System Connect

In contrast to `Hotfolder`, the method `File System Connect` **does not need preparation** by the **system administrator** and can be **set up** and **used directly**. It uses no real file system directory but relies only on **WebDAV**.

{% hint style="warning" %}
From fylr **6.36.0**, every **user** has a **File System Connect URL** and a **Hotfolder URL** of their **own** for each collection. The URLs of **earlier versions** answer `404`: whoever mounted a collection or points a client at a hotfolder **connects again** with the URL in the collection's **Upload Settings** (see [Importing Files](importing-files.md)). A file is imported as the user who put it there.
{% endhint %}

## Activate Services

**Additionally** the **upload** needs to be **enabled**: Go to **Base Configuration** > **Services** and enable "**Activate Hotfolder**" and / or "**Activate File System Connect**".

<div data-full-width="false"><figure><img src="../../.gitbook/assets/Base Configuration  Services  WebDAV" alt=""><figcaption></figcaption></figure></div>

## Permissions

In order for **users** to be **able** to use the **Hotfolder** or **File System Connect**, a few **permissions** still need to be **assigned**.

The **users** (or user groups) **need** the **system rights** "**Access Search**" with "**Create Collections**" or "**Access Quick Access Only (No Search)**". For more details please refer to the [permissions](../../for-administrators/permissions/).

The **permissions** on the **collection** decide which **URLs** a user gets:

* **File System Connect URL**: the owner of the collection, users with `system.root` and users with "**View Collection**". Through it, users see and change the collection with their own permissions.
* **Hotfolder URL**: if the collection has complete upload settings, the owner, users with `system.root` and users with "**Create Records Directly in Collection**", provided the owner may create records with the upload settings, and users with "**Add Records to Collection**" who may create such records themselves.

**Additionally** users who add records with "**Add Records to Collection**" also **need** the permission to **create new records**, **upload files** and **read permissions** in the **pool** of the upload settings. This can be defined under "**Pools**". With "**Create Records Directly in Collection**", the records are created on behalf of the collection's owner, who needs these permissions instead. For more details please refer to [permissions](../../for-administrators/permissions/) and [Who can upload](../../for-users/quick-access/collections-and-presentations.md#who-can-upload).
