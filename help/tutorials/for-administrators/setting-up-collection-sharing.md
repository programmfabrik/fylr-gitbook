---
description: >-
  This tutorial explains how to configure fylr so that users or user groups can
  share collections with other users, groups, or external recipients.
---

# Setting Up Collection Sharing

## **Prerequisites for the Sharing User**

Before a user can share a collection with others, they must have the appropriate **permissions** configured. These are set in three main steps:

### **1. Allow Sharing**

To enable a user to share collections:

* Navigate to: **Users or Groups → \[**_**Select the User or Group**_**] → System Rights → Frontend Features**.
* Enable the following options depending on the desired functionality:
  * **Allow Sharing to Users/Groups** – enables sharing with internal users or groups.
  * **Enable Sharing Links for External Access** – allows sharing with external recipients (skip step 2 if this is enabled).
  * **Create Email User** – allows creating external email users for sharing (skip step 2 if this is enabled).

### **2. Allow Finding Recipients**

To allow a user to select other users or groups when sharing collections:

* Navigate to: **Users or Groups → \[**_**Select the User or Group That Should Be Accessed**_**] → Permissions Tab**.
* Add a new **permission row**.
* Select the **user or group** that should see the users of the previously selected group.
* Assign **at least "Read" permissions** for the users.

{% hint style="info" %}
If **User A** should be able to share collections with **User B**, you must edit **User B** (or the group they belong to) and add **User A** (or the group User A belongs to) in the permissions tab. This ensures that User A can find and share collections with User B. From fylr 6.36.0 the server checks this as well: a share, an export recipient or a workflow that names a user or group the saving user cannot find is refused as if it did not exist, also through the API. A share saved before stays, and an email address can always be shared with.
{% endhint %}

{% hint style="info" %}
A **user invited by email** is found by root, by the owner of every collection shared with it, as long as the share exists, and by the users and groups with "Read" on the system group "Users Invited by Email". That permission shows them every invited address. From fylr 6.36.0, an email user belongs to root: a user who creates an address that another user has already invited shares with that existing email user, and the user who invited it can no longer change or delete it. Before, it belonged to the user who invited it, and the share of another user with the same address failed with a duplicate key error.
{% endhint %}

### **3. Allow Granting Access**

To share records with other users, the sharing user must be authorized to **grant permissions**. This requires the **Granable** permission for all access rights the user intends to assign to others for the records in the collection:

* Go to: **Rights Management > Pools > \[**_**Select Pool**_**] > Permissions Tab**

## **Requirements for the Invited User/Group**

Invited users must have the **minimum required permissions** to view the shared content.

If the **object type is pool-managed**, configure permissions under

* Rights Management → Pools → \[Select the Pool] → Permissions.

If the **object type is not pool-managed**, configure permissions under

* Rights Management → Object Types → \[Select the Object Type] → Permissions.

At least **one mask** must be granted for the users or groups that should be able to receive shared collections (for email users use the system group "Users Invited by Email", and for the link for external access use the system group "Anonymous Collection Users"). This is required so users can **see fields** when viewing records.

{% hint style="info" %}
If you want users to **access records only through the shared collection** and not see records outside of it, do **not** grant the "**View Records"** permission at the pool or object type level.
{% endhint %}

## **Sharing the Collection**

When sharing a collection, the recipient must be **granted at least the following permissions**:

* View Records
* View Collection

These permissions can be assigned in one of the following ways:

* **Using a collection preset**, which applies a predefined set of permissions configured by an administrator.
* **Granting custom permissions directly in the sharing dialog**. This option is only available to users who have the system permission "**Allow to Set Custom Sharing Permissions"**.

If the invited user or group should be able to **add records** to the collection, the permission "**Add Records to Collection**" need to be granted.



#### Changing permissions that shared collections rely on

From fylr **6.35.0**, editing or removing a permission of an object type, a pool or a tag asks for confirmation when a collection that shares the affected records can no longer be shared after the change.

#### Opening a shared collection without needing to login again

While creating a new share row, the "Force Login" checkbox toggles the `?login`  parameter in the created share link URL.&#x20;

When opening a new tab and pasting a received collection share link, a user doesn't need to login again when that link has no present  `?login`  parameter in the share link URL and the user choose to "Stay logged in for 7 days" during login.





