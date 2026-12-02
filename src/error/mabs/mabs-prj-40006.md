---
summary: OS-MABS-PRJ-40006 in OutSystems Developer Cloud (ODC) occurs when the compressed Icon Composer file for an iOS layered icon can't be used.
tags:
  - Deploy
  - iOS
  - Mobile app
  - Native App
  - Troubleshooting
guid: c06ca0df-1030-4246-a043-8c46dd2de143
locale: en-us
app_type: mobile apps
platform-version: odc
figma:
audience:
  - Developer
outsystems-tools:
  - odc studio
coverage-type:
  - unblock
topic:
  - layered-icon-file-error
isautopublish: true
---

# OS-MABS-PRJ-40006

## Error message

`The iOS layered icon couldn't be used: <Reason>`

## Cause

This error occurs when the file set as the iOS layered icon isn't a valid Icon Composer bundle, so ODC can't use it to build the app icon. You set the file in the `icons` build configuration of the app extensibility configuration. The following example sets the layered icon to the `AppIcon.zip` resource:

```json
{
  "buildConfigurations": {
    "icons": {
      "ios": {
        "layeredIcon": "$resources.AppIcon.zip"
      }
    }
  }
}
```

A valid layered icon file is a `.zip`, `.tar`, or `.tgz` file that contains exactly one `.icon` folder saved by Apple's Icon Composer. In the error message, `<Reason>` identifies the requirement that the file doesn't meet. The possible reasons are:

* **The file couldn't be read**: ODC can't find the compressed file, or the file is damaged or incomplete.
* **The file contains no icon.json**: The compressed file doesn't contain an `.icon` folder with an `icon.json` file. For example, the file contains only the images from the `.icon` folder.
* **The file contains more than one .icon bundle**: The compressed file contains two or more `.icon` folders.
* **The file isn't a usable Icon Composer bundle**: The compressed file contains one `.icon` folder, but the content of the folder isn't valid. For example, the `icon.json` file contains invalid JSON.

## Impact

The app package can't be generated.

## Recommended action

To fix the layered icon file, follow these steps:

1. Open the icon in Icon Composer and save it as an `.icon` file.
1. Compress the `.icon` folder into a `.zip`, `.tar`, or `.tgz` file. Make sure the compressed file contains only that one `.icon` folder.
1. In ODC Studio, import the compressed file as a resource, replacing the previous file. Set the resource **Deploy Action** to **Deploy to Target Directory**.
1. Regenerate your app.

For more information about creating the layered icon file, refer to [Modify the app icon](https://www.outsystems.com/tk/redirect?g=ec332b4f-d0ce-48dc-b76b-55fad72d3633).

If the problem persists, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-MABS-PRJ-40006).
