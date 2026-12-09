---
description: >-
  In this section you find settings regarding the general appearance of the fylr
  installation and the icons, colors and labels of tags and permissions.
---

# General

## Name

### Internal Name

A short technical name for this fylr installation. It is used internally in a few places rather than in the regular interface: as the identifier of the installation in **backups**, as the repository name returned by the **OAI-PMH `Identify`** response, and as the label of generated **IIIF manifests**.

### Title

The title of the fylr installation will be shown in the browser tab.

### Description

A short description of this fylr installation. It is used as the HTML meta description of the public start page, so it is what a messenger or social network shows when a link to the fylr website is unfurled into a preview (for example in Slack).


## Appearance

### Logo

Upload your own logo to replace our fylr logo in the upper right and in emails.

### Favicon

Upload an SVG or PNG file, from fylr 6.35.0 also an ICO file, to replace the fylr icon in the browser tab.

### Background Image

Upload an image which will be used as the background on the login and register page.&#x20;

### Background Color

Set a color which will be used as the background color on the login and registration page. Supports hex code only. Example: #ff5724. If no color is specified, a light grey will be used.

### Marker Color

Set a color which will be used when selecting records or for buttons and menu entries, etc. Supports hex code only. Example: #ff5724. If no color is specified, the fylr orange will be used.

## Tags & Labels

{% hint style="info" %}
Up to fylr 6.35 the custom icons and colors of tags were part of **Appearance**. From fylr **6.36.0** they are in this block; the update moves them.
{% endhint %}

### Font-Awesome Icons

In **Custom Icons**, add icons from Font-Awesome which can be used for tags and permission labels, in addition to the built-in icons shown below the hint. Supported icons can be found here: [https://fontawesome.com/v4/icons/](https://fontawesome.com/v4/icons/). Enter the name with `fa-`, for example `fa-cloud-download`. If a text without `fa-` is entered, the first letter of the text will be shown as the icon. The icon select of a tag or label lists the custom icons under **Custom**, without `fa-`.

### Custom Colors

Add colors which can be used for tags and permission labels, in addition to the built-in colors shown below the hint. Supports hex code only: `#RRGGBBAA`, `#RRGGBB`, `#RGBA` or `#RGB`, for example `#ff5724`; another value is refused when the base configuration is saved. The color select of a tag or label lists the custom colors under **Custom**, by their hex code.

### Permission Labels

The labels offered for the entries of permissions, each with a name, a color and an icon. See [Labels and Notes](../permissions/README.md#labels-and-notes).
