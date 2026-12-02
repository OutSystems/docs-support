---
summary: "OS-MABS-PRJ-50001 in OutSystems Developer Cloud (ODC) means the project configuration has invalid content, such as a missing app icon image, blocking app package generation."
tags:
  - Android
  - Mobile app
  - Native App
  - Troubleshooting
guid: e0901a8c-130c-440d-a711-1ed1f1ef5ff9
locale: en-us
app_type: mobile apps
platform-version: odc
figma:
audience:
  - Developer
outsystems-tools:
  - odc portal
  - odc studio
coverage-type:
  - unblock
topic:
  - invalid-project-config-error
isautopublish: true
---

# OS-MABS-PRJ-50001

## Error message

`The project configuration is invalid. If the problem persists, open a support case.`

## Cause

This error occurs when the project configuration has invalid content. The cause is one of the following:

* **A missing app icon image**: ODC can't find the **Icon** in the app properties, or an image for an Android adaptive icon layer that you set in the `icons` build configuration of the app extensibility configuration. The build log names the missing file.
* **An invalid adaptive icon background color**: The `backgroundColor` value in the `icons` build configuration isn't a hex color in the `#RRGGBB` format. The build log shows the invalid value.
* **An internal error**: An internal project configuration file has invalid content.

## Impact

The app package can't be generated.

## Recommended action

If the build log names a missing image file or an invalid background color, check the `icons` build configuration of the app extensibility configuration:

* Make sure each `$images` and `$resources` reference matches the name of an image or resource in your app.
* Make sure each file path is relative to the `resources` folder.
* Make sure the **Icon** in the app properties is set.
* Make sure `backgroundColor` is a hex color in the `#RRGGBB` format, such as `#F2F4F7`.

After you fix the configuration, regenerate your app. For more information about setting the app icon, refer to [Modify the app icon](https://www.outsystems.com/tk/redirect?g=ec332b4f-d0ce-48dc-b76b-55fad72d3633).

If the build log doesn't name a missing image file or an invalid background color, regenerate the app package. This might be a temporary issue that resolves on its own.

If the problem persists, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-MABS-PRJ-50001).
