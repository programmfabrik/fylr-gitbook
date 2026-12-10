---
description: >-
  The Quick Collection gathers records with a single key while you go through
  search results, the detail or the fullscreen. Each user has their own.
---

# Quick Collection

{% hint style="info" %}
Available from fylr **6.36.0**.
{% endhint %}

The **Quick Collection** gathers records while you look through them, without creating or choosing a collection first: press **B** on a record and it is in the Quick Collection. When you are done, move the records on to a collection, or work with them right there.

Each user has their own Quick Collection. It is kept on the server, so it shows the same records in every browser and tab you are logged in with, and after the next login.

## Access

The Quick Collection is there for users with the system right "**Access Search**" and its option "**Create Collections**", and for root.

It is on unless you turn it off: open "**Settings**" in the user menu on the top right and clear "**Enable Quick Collection**" on the "**Preferences**" tab. This hides the Quick Collection, the folder icon on the records and the shortcut **B**. The records in it are kept for when you turn it on again.

## Adding and Removing Records

<table><thead><tr><th width="180">HOW</th><th>WHAT IT DOES</th></tr></thead><tbody><tr><td><strong>B</strong></td><td>Adds the selected records to the Quick Collection. If all of them are in it already, it removes them. In the detail and the fullscreen it works on the record shown.</td></tr><tr><td><strong>Shift + B</strong></td><td>Adds the record and moves on to the next one. It only adds, it never removes.</td></tr><tr><td>Folder icon</td><td>Click the folder icon on a record to add it or to remove it.</td></tr><tr><td>Context menu</td><td>Right click one or more records and choose "<strong>Add to Quick Collection</strong>" or "<strong>Remove from Quick Collection</strong>". The same entry is in the three dot menu of the detail.</td></tr><tr><td>Drag &#x26; drop</td><td>Drag records onto the Quick Collection in the quick access.</td></tr></tbody></table>

**B** and **Shift + B** work in the results of the main search and of an open collection, in every result view, in the detail and in the fullscreen. They do nothing while you type in a field or while a dialog or a menu is open.

The **folder icon** with a check mark is grey while a record is not in the Quick Collection and colored once it is. It is shown:

* on the records of the standard view: when you move the mouse over a record, and always once the record is in,
* on every record of the text view,
* on the record card on top of the detail and of the editor,
* in the fullscreen on the thumbnails, and on the large image while the thumbnails are closed.

The table view has no folder icon, use **B** or the context menu there.

Adding and removing records shows a short message at the top of the window. Its "**Show**" link opens the Quick Collection (or the [target collection](quick-collection.md#target-collection)), and opens the quick access first if it is closed. In the fullscreen the message comes without the link.

The Quick Collection holds up to **1,000 records**. When it is full, a message says so and no more records are added.

## Working with the Quick Collection

The Quick Collection is in the quick access under "**Collections**", with the number of records it holds, also while it is empty. **Click** on it to view its records like those of any collection: in the same views, to select, download, export, print or edit them, or to open them in the fullscreen. **Drag** records to change their order, or onto another collection to copy or move them there. Sharing, presentations and uploads are for collections: move the records to one for that.

The Quick Collection has these **options** of its own:

<table><thead><tr><th width="236">OPTION</th><th>DESCRIPTION</th></tr></thead><tbody><tr><td>Move all to collection</td><td>Choose a collection in "<strong>Move to Collection</strong>": the records are added to it and removed from the Quick Collection. Shown while the Quick Collection holds records.</td></tr><tr><td>Clear Quick Collection</td><td>Removes all records from the Quick Collection, after a confirmation. The records themselves are not deleted. Shown while the Quick Collection holds records. The shortcut is <strong>Ctrl + Alt + B</strong>, on macOS <strong>Control + Option + B</strong>.</td></tr><tr><td>Set target collection…<br>Change target collection…</td><td>Choose a collection that takes the records instead of the Quick Collection, see <a href="quick-collection.md#target-collection">Target Collection</a>.</td></tr><tr><td>Stop adding to …</td><td>Shown while a target collection is set. <strong>B</strong> adds to the Quick Collection again.</td></tr></tbody></table>

When you **create a new collection** while the Quick Collection holds records, the dialog offers "**Move the records of the Quick Collection here**". Check it to move them into the new collection.

Records that were **deleted**, or that you can no longer see, drop out of the Quick Collection when you open it.

## Target Collection

A **target collection** makes **B**, **Shift + B**, the folder icon and the context menu add records to a collection of your choice instead of the Quick Collection. The folder icon then shows whether a record is in the target collection.

To set a target collection, either:

* right click a collection in the quick access and choose "**Set as Quick Collection target**",
* choose "**Set target collection…**" in the Quick Collection, or
* press **Alt + B** (on macOS **Option + B**) and choose the collection.

Only a collection you can add records to can be the target.

While a target collection is set:

* it shows the icon of the Quick Collection in the quick access, and the view of the Quick Collection names it on top,
* the records in the Quick Collection stay where they are,
* **Ctrl + Alt + B** does not clear the Quick Collection, so it cannot be mistaken for clearing the target collection.

To **stop**, choose "**Stop adding to …**" in the Quick Collection or "**Remove as Quick Collection target**" in the context menu of the target collection.

A target collection lasts only for the **browser tab**: a reload keeps it, a new tab or a logout starts without one. If the target collection is deleted, or you can no longer add records to it, it stops being the target, at the latest with the next reload.

## Keyboard Shortcuts

<table><thead><tr><th width="170">WINDOWS / LINUX</th><th width="190">MACOS</th><th>ACTION</th></tr></thead><tbody><tr><td><strong>B</strong></td><td><strong>B</strong></td><td>Add the selected records or the record shown, or remove them if all of them are in.</td></tr><tr><td><strong>Shift + B</strong></td><td><strong>Shift + B</strong></td><td>Add the record and go to the next one.</td></tr><tr><td><strong>Alt + B</strong></td><td><strong>Option + B</strong></td><td>Choose a target collection.</td></tr><tr><td><strong>Ctrl + Alt + B</strong></td><td><strong>Control + Option + B</strong></td><td>Clear the Quick Collection, after a confirmation. Not while a target collection is set.</td></tr></tbody></table>
