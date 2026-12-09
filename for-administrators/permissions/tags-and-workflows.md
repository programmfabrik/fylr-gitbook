---
description: >-
  Tags are labels that can be assigned to records. They can be used to reflect
  (editorial) workflows or give users access to selected records.
---

# Tags & Workflows

## Use Cases

Tags & workflows can be used for several different use cases. Some common use cases are:

| USE CASE | DESCRIPTION |
| --- | --- |
| Editing Status | Imagine finishing records takes longer because the necessary data has to be gathered over a longer period of time, or you want to quickly upload files with just a minimal set of data and then work on the details later. To keep track of status of the records simply create tags for each state (i.e. "new", "in progress" or "finished"). Using permissions with tag filters, you could even define that specific user groups can only access or download finished records. |
| Publish Records | Imagine you want to offer a frontend for external users that don't have to log in to see parts of your records. Simply create a tag to flag records that should be accessed by anonymous users (i.e. "External" or "Published") and use permissions and tag filters to make sure they only see what you want them to see. |
| Editorial Workflow | Imagine records need to be reviewed and approved by someone before they can be published. Then set up a group (i.e. "Editors"), a tag (i.e. "For Review") and define a workflow so that the editors get an email whenever a new record was tagged. Also make sure, that not all users can set the "Published" tag by defining a workflow that forbids certain groups to set the tag. |
| Automatic Exports | Imagine you want regularly to export a part of your records to external websites or portals. Then simply create a tag (i.e. "Export to portal 1"), tag your records and set up an export with a schedule for all tagged records. |

### System Tags

Additionally to user defined tags, fylr uses 4 **system tags** that cannot be modified and are assigned when the data models integrity is violated.

| TAG | DESCRIPTION |
| --- | --- |
| UNIQUE_KEY_VIOLATION | This tag is set when a UNIQUE index was added in the data model and there are records that violate this UNIQUE key. |
| NESTED_UNIQUE_KEY_VIOLATION | This tag is set when a UNIQUE index was added to a nested/repeatable field in the data model and there are records that violate this UNIQUE key. |
| CHECK_VIOLATION | This tag is set when a NOT NULL index or a range was added in the data model and there are records that have no values set or values outside of the specified range. |
| TAGS_CHOICE_VIOLATION | This tag is set when a record has multiple tags from the same tag group with type "choice". |



## Tags

**Tags** are always structured in so called **tag groups**. It's essential to create a tag group first by clicking on the **plus** button on the lower left. To add a tag, a tag group has to be selected, only then you can click on the plus button and choose "Tag". To **remove** tags or tag groups, select them and click on the **minus** button in the lower left.&#x20;

{% hint style="info" %}
Please note, that tags / tag groups can only be deleted when they're not used in any records or permissions.

From fylr 6.36, a tag that the *Tags* action of a workflow or a task sets or unsets does not block the delete: fylr names these workflows and tasks first and removes the tag from them when you confirm.
{% endhint %}

By **default**, the tags that are defined here, will be **available** for **all object types** with enabled tag management and in **all pools**. For object types and pools you can use the option "**Use individual tags**" to only use some of the tags.

A tag is **seen** only by the users its **permissions** grant "**View Tag**", for example the system group "All users". Root and users with the system right to manage tags see every tag. For all other users a tag they do not see does not exist: it is not shown in the editor, detail, search, filters, pools, object types or upload settings, searching for it finds nothing, setting it fails like setting a tag that does not exist, and saving a record, pool, object type or collection keeps it. A task sets and unsets only the tags its user sees. With the update to fylr 6.36 every existing tag got "View Tag" for "All users", so did the tags restored from a backup of an older fylr; a new tag needs it.

If you want to **hide** all tags from specific **users**, you can define a **mask** and set the tags to "**Hide**". In case you only want to **prevent** specific **users** to **set/unset** a tag, please define a **workflow** (see below).

The **order** of tag groups and tags can be changed by using the little **drag handle** in front of the display name. They will be displayed in this order when assigning tags to records or viewing tags of records.

Use the following **options** to set up tags and tag groups:

| OPTION | DESCRIPTION |
| --- | --- |
| Display Name | Add a name of the tag group and the tags. |
| Type | For the tag groups choose if the tags should be radio buttons (only one tag of the tag group can be set for a record) or checkboxes (multiple tags of the tag group can be set for a record). <br>For tags you can choose between "Individual" and "All Versions". This only makes a difference if you want to give users access to an older (tagged) version of records. This needs be set up for object types, otherwise only the current version of a record will be relevant for the permissions. Whereas individual tags are only active on individual versions, all version tags can be used to make sure users cannot access records, even though they once were tagged otherwise. |
| Display | Choose whether the tag should be shown in the editor, detail, search and/or filter. Choose "hidden" when you want to work with hidden tags in workflows or you only need them for the API. |
| Additional Info | Define a reference or short name for a tag group or tag. Both have to be unique. This can be helpful when importing data with tags or working with the API. For tags you can additionally add a description which will be shown when hovering over the tag. |
| Enabled | Only enabled tags can be used. Disable a tag to hide it from the tag selection. This setting can be overwritten by individual tags for pools or object types. |
| Default | Activate if the tag should be set automatically when creating new records. |
| Persistent | Activate if the tag (settings) should not be overwritten by individual tags for pools or object types. |
| Icon | Choose an icon from the list (the list can be extended in the base configuration under [General > Tags & Labels](../readme/general.md#font-awesome-icons)). The icon will be shown together with the name of the tag in the editor and detail. In the standard search result only the icon will be shown. If no icon is set, the first letter of the tags name will be used. |
| Color | Choose a color from the list (the list can be extended in the base configuration under [General > Tags & Labels](../readme/general.md#custom-colors)). The tag and the tag icon will be shown in this color. |
| Permissions | Add permissions to a tag. Those permissions apply to all records where this tag is set. For example, if you assign read access to a group here, these users will be able to see all records with this tag, no matter in which pool the records are. "View Tag" lets users see the tag itself. |



## Workflows

A workflow is triggered when:

* the operation matches,
* the currently logged in user matches the defined user / group,
* the state before and after saving matches,
* and the user confirms the workflow (if configured)

By **default**, the workflows that are defined here, will be **available** for **all object types** with enabled tag management and for **all users** in **all pools**. For object types and pools you can use the option "**Use individual workflows**" to define workflows that are only available in that context.

To **add** a workflow, click on the **plus** on the lower left and on the **minus** to **delete** a selected workflow. To **copy** a workflow, click on it and then click the copy icon on the lower left.

The **order** of workflows can be **changed** by using the little **drag handle** in the front row. This is **important** because depending on the **type** of a workflow this can make a **difference**.

### Option

Use the following **options** to set up a workflow:

| OPTION | DESCRIPTION |
| --- | --- |
| Insert | Activate, if the workflow should be checked when a user creates a new record. If not enabled, the workflow will be ignored when a user creates a new record. |
| Update | Activate, if the workflow should be checked when a user modifies an existing record. If not enabled, the workflow will be ignored when a user modifies an existing record. |
| Delete | Activate, if the workflow should be checked when a user deletes a record. If not enabled, the workflow will be ignored when a user deletes a record. |
| Type | The type of a workflow determines whether the configured workflow is allowed and the user can save the record, or whether it is rejected and saving is prevented. See below for more details. |
| Object Types | Choose the object type(s) for which the workflow should be checked. |
| User / Groups | Add all users and / or groups this workflow should be checked for. For all other users / groups this workflow will be skipped. If you want to define a workflow for all users, simply choose the system group "All users" here. |
| Comment | Add an internal comment to note what the workflow is about. Will not be shown anywhere else. |
| State Before Saving | Define the state of the tags before saving a record. Allows you, for example, to forbid changing the tags of a record from tag "a" to tag "b". |
| State After Saving | Define the state of the tags after saving a record. Allows you, for example, to forbid changing the tags of a record from tag "a" to tag "b". |
| Confirmation Text | Add a text that should be shown to the user when the workflow applies. |
| Action | Define what should happen when this workflow is triggered. See below for more details. |
| Persistent | Activate if the workflow should not be overwritten by individual tags for pools or object types. |


### Type

Choose between the following **types**:

| TYPE | DESCRIPTION |
| --- | --- |
| NORMAL | The action of the configured workflow is triggered and the subsequent workflows are checked. If no "Reject & Exit" or "Reject & Continue" is received, the record will be saved. |
| RESOLVE & EXIT | The configured action is triggered and the record will be saved. All subsequent workflows will be ignored. |
| REJECT & EXIT | The configured action is triggered and saving the record will be rejected. All subsequent workflows will be ignored. |
| RESOLVE & CONTINUE | The action of the configured workflow is triggered and the subsequent workflows are checked. If no "Reject & Exit" or "Reject & Continue" is received, the record will be saved. |
| REJECT & CONTINUE | The action of the configured workflow is triggered and the subsequent workflows are checked. If no "Resolve & Exit" or "Resolve & Continue" is received, the saving of the record will be rejected. |


### Action

Choose between the following **actions**:

| ACTION | DESCRIPTION |
| --- | --- |
| Email | An email will be send when the workflow is triggered. Choose one or more recipients and add a subject and a message. Enable "Support Batched Mailing" to send workflow emails according to the users email schedule. If no schedule is set for the user, the email notifications will be send directly. Please note, if records are edited with the batch editor, only one mail with all records will be send. From fylr 6.35.1, an email address that is not a user yet can be added as a recipient: type it, click **Create "&lt;address&gt;"** and pick the recipient's language; saving the workflow creates an email user for it. A recipient row left empty is reported with the number of the workflow and of the row. From fylr 6.36.0, a user recipient needs an email address: saving a workflow with a user without one is refused, naming the workflow, the row and the user. A user the workflow already has stays a recipient when it loses its address later. Groups are not checked. Also from 6.36.0, the email links every record it lists to its detail view and, for more than one record, a search with all of them. It lists at most 100 records and gives the number of the others, which the search link includes. The detail links follow [Use system object ID (instead of UUID)](../readme/export-and-deep-links.md#use-system-object-id-instead-of-uuid). The email of a workflow that rejects a save lists only the records it rejects, not the others saved with them. |
| Tags | Set or unset tags when the workflow is triggered. One click adds the tag (plus icon), second click removes the tag (minus icon) and third click doesn't change the tag. From fylr 6.36.0, a workflow that rejects a save or a delete sets and unsets its tags too: after the save or delete is refused, each record the workflow rejects gets the tags in a new version by the user who saved, its other data unchanged, whatever that user may edit or see. A new record that the save would have created gets none. |
| Change Owner | Choose a new owner which should be set for the affected records. |
| Webhook | Select one of the configured webhooks to be called by the workflow. The webhooks must be configured in the [base configuration](../readme/workflow-webhooks.md), and then can be selected by name. |

{% hint style="info" %}
You can add more actions by developing plugins. Such as automatically add a comment to the change history or update a field of the record.
{% endhint %}

