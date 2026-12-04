---
summary: "OS-MABS-PRJ-40003 in OutSystems Developer Cloud (ODC) occurs when plugins aren't compatible with the iOS package manager (SPM or CocoaPods)."
tags:
  - Capacitor
  - iOS
  - Libraries
  - Mobile app
  - Native App
  - Plugins
  - Troubleshooting
guid: 13ae5b4e-bf7b-48d1-b047-4515e843fa18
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
  - understand
  - unblock
topic:
  - incompatible-plugin-error
isautopublish: true
---

# OS-MABS-PRJ-40003

## Error message

The error message depends on the MABS version and the iOS package manager for the build. In MABS 13 and later, the message is one of the following:

* SPM: `One or more plugins aren't compatible with SPM. Review build logs for details.`
* CocoaPods: `One or more plugins aren't compatible with CocoaPods. Review build logs for details.`
* Automatic selection, when **iosPackageManager** is `auto` or isn't set: `One or more plugins aren't compatible with automatic iOS package manager resolution. Review build logs for details.`

In MABS 12.1, the message names Capacitor plugins, for example `One or more Capacitor plugins aren't compatible with SPM. Review build logs for details.`

## Cause

This error occurs when the iOS package manager for the build, Swift Package Manager (SPM) or CocoaPods, doesn't support one or more plugins that your app or its mobile libraries use. In MABS 13 and later, this includes Cordova plugins. A Capacitor plugin supports SPM when it includes a `Package.swift` file, and supports CocoaPods when it includes a `.podspec` file. The build logs identify the incompatible plugins.

### Cause in MABS 13 and later

The **iosPackageManager** setting in the [App extensibility configuration JSON schema](https://www.outsystems.com/tk/redirect?g=fc8b0661-525c-4f75-8217-4d9aec2cd312#iosPackageManager) selects the package manager. The error occurs in the following cases:

* `spm`: One or more plugins support only CocoaPods.
* `cocoapods`: One or more plugins support only SPM.
* `auto`, the default value: The app includes plugins that support only SPM and plugins that support only CocoaPods. Neither package manager supports every plugin.

MABS 13 and later ignore **spmPreview**.

### Cause in MABS 12.1

The **spmPreview** setting selects the package manager. When **spmPreview** is `true`, the build uses SPM, and plugins that support only CocoaPods aren't compatible. When **spmPreview** is `false` or isn't set, the build uses CocoaPods, and plugins that support only SPM aren't compatible.

## Impact

The iOS app package can't be generated.

## Recommended action

Check the build logs to identify the incompatible plugins. The log lists each plugin with the package managers it supports, such as `supports SPM only` or `supports CocoaPods only`. When MABS selects the package manager automatically, the log lists the SPM-only plugins and the CocoaPods-only plugins separately.

To change the package manager, set **iosPackageManager** in the app extensibility configuration.

Then choose one of the following options:

* Update all mobile libraries to their latest versions.
* If the error message names SPM or CocoaPods, set **iosPackageManager** to a package manager that every plugin supports.
* If the error message names automatic iOS package manager resolution, no **iosPackageManager** value fixes the error, because SPM and CocoaPods each leave some plugins unsupported. Use one of the remaining options so that every plugin supports the same package manager.
* Look for alternative mobile libraries (Forge components) that all support the same package manager.
* Contact the plugin maintainers to add support for the missing package manager.
* If you own the plugins, add support for the missing package manager. Otherwise, fork the plugins and modify them.
* If they aren't required, remove the affected mobile libraries from your app, or remove the incompatible plugins from the mobile libraries that declare them.

If the problem persists, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-MABS-PRJ-40003).
