---
description: The fylr user interface to upload and display your license
---

# License Management

### License Installation & Updates

To ensure your system runs without interruption, you must upload a valid license file provided by **programmfabrik**.

* In the **Configuration Base** locate the **License Management** section
* The license must be a valid **.json** file.&#x20;
* Locate the license upload section and select the file provided to you.

From fylr **6.36.0**, saving refuses a license that would leave only **root** able to log in. That is a license whose domains do not include the host of the instance's URL (`fylr.externalURL`), one that has expired or is not valid yet, or a bought license whose end date is before the release of the running fylr version. The error message names the problem, and the instance keeps its current license. For an instance that moves to a new domain, either upload a license that lists both domains before the move, or upload the new license as root after `fylr.externalURL` has changed. When `fylr.externalURL` is _localhost_ or ends in _.localhost_, every license is accepted.

For more information on licenses, please refer to [fylr Licenses](../../license-management.md).

<figure><img src="../../.gitbook/assets/image (1) (1).png" alt=""><figcaption><p>Where to find license management</p></figcaption></figure>

### Automatic Updates

From fylr **6.36.0**, the **License Management** section has the option **Update the license automatically**. It is switched on by default and shown once a license with a license key is installed. Every 6 hours fylr asks the programmfabrik license server for a newer version of the installed license and installs it, so a renewed license reaches the instance without an upload. With the request, fylr sends its URL and its version. A newer version that would leave only root able to log in, such as one that is not valid yet, is not installed; the next check tries again. Switching the option on checks right away.

Switch the option off if your fylr has no outgoing internet access. Every installed update is listed as `LICENSE_AUTO_UPDATE` in the [Events](../events.md) manager. For details see [Automatic license updates](../../license-management.md#automatic-license-updates).

### Expiration Warnings & Notifications

The licensing system includes an automated warning service to prevent disruption to your fylr instance.

#### Automatic Emails

Warnings are sent via email before the license **end date**:

* **30 days**, **7 days** and **1 day** before the end date.

Once the end date has passed, fylr enters a two-month [grace period](../../license-management.md#grace-period-for-subscription-licences-only) and keeps reminding you that it is running out:

* **weekly**, starting eight weeks before the grace period ends, and
* **daily** during the last week before the grace period ends.

A separate notice is sent once the grace period is over, and — for _buy_ licenses — when a fylr binary released after the license end date is deployed (_binary too new_). All dates in these mails use the DD.MM.YYYY notation.

By default, notifications are sent to the **Administrator Email(s)** defined in **Base Configuration** > **Email.** Additional recipients can be added to the license provided by programmfabrik.

{% hint style="info" %}
To add additional recipients after receiving your license, please **contact programmfabrik support.**
{% endhint %}
