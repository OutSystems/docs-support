---
summary: MABS 13 builds mobile apps with the iOS 27 and Android 17 SDKs, supports Cordova iOS 8 and Capacitor 9, and lists the minimum plugin versions required.
guid: 581694d9-09cf-4437-b8ac-8b9b44c0aec6
locale: en-us
app_type: mobile apps
platform-version: o11, odc
isautopublish: true
audience:
  - Developer
  - Tech lead
coverage-type:
  - remember
  - understand
tags:
  - Android
  - Capacitor
  - Cordova
  - Forge
  - iOS
  - Mobile app
  - Plugins
outsystems-tools:
  - forge
  - odc studio
  - odc portal
---

# MABS 13 release notes

<div class="info" markdown="1">

For information about mobile stack details for each available MABS version, refer to [Mobile Apps Build Service Versions](mabs-versions.md).

For detailed information about common issues and solutions, refer to [Troubleshooting the Mobile Apps Generation](../../troubleshooting/application-development/troubleshoot-mobile-apps-generation.md).

</div>

MABS 13 is the major version of the Mobile Apps Build Service for 2026. It builds your apps with the iOS 27 and Android 17 SDKs, so your apps keep meeting the requirements that Apple and Google set for store submissions. MABS 13 also provides, as defaults, several behaviors that previously required custom work.

<div class="warning" markdown="1">

OutSystems recommends updating all supported plugins to the version available on the Forge. For more details, refer to [System requirements](#system-requirements).

</div>

## What's new { #whats-new }

MABS 13 includes the following features and enhancements:

* Support for the iOS 27 and Android 17 SDKs, built with Xcode 27.2.
* Support for Cordova iOS 8 and Capacitor 9.
* Support for Swift Package Manager for iOS dependencies. CocoaPods becomes read-only on 2 December 2026.
* Updated supported plugins for the new SDKs.
* Edge-to-edge screens. You declare your layout once, and MABS handles safe areas for each OS version.
* Themed app icons, on Android and iOS, from a single monochrome asset.
* Google Play DEX optimization defaults. Your Android apps need these defaults before the Google deadline in February 2027.

## System requirements {#system-requirements}

The following table lists the minimum plugin versions that MABS 13 requires. For more details, select the plugin name on the Forge.

| Plugin | Required minimum version for O11 | Required minimum version for ODC |
| --- | --- | --- |
| [Analytics (Firebase)](https://www.outsystems.com/forge/component-versions/10704) | 2.4.3 or later | 1.7.3 or later |
| [Barcode](https://www.outsystems.com/forge/component-versions/1403) | 6.1.3 or later | 2.2.3 or later |
| [Camera](https://www.outsystems.com/forge/component-versions/1390) | 8.0.4 or later | 2.0.5 or later |
| [Calendar](https://www.outsystems.com/forge/component-versions/1566) | 3.1.6 or later | 2.0.1 or later |
| [Ciphered Local Storage](https://www.outsystems.com/forge/component-versions/1500) | 3.3.1 or later | 1.2.1 or later |
| [Contacts](https://www.outsystems.com/forge/component-versions/1394) | - | 2.0.2 or later |
| [Cloud Messaging (Firebase)](https://www.outsystems.com/forge/component-versions/12174) | 4.4.9 or later | 3.3.3 or later |
| [Crash Reporting (Firebase)](https://www.outsystems.com/forge/component-versions/10705) | 2.2.4 or later | 1.5.4 or later |
| [File](https://www.outsystems.com/forge/component-versions/1633) | 4.1.4 or later | 2.2.3 or later |
| [File Transfer](https://www.outsystems.com/forge/component-versions/1409) | 3.1.5 or later | 2.2.4 or later |
| [File Viewer](https://www.outsystems.com/forge/component-versions/1606) | 3.0.6 or later | 2.1.4 or later |
| [Health & Fitness](https://www.outsystems.com/forge/component-versions/11715) | 3.0.3 or later | 2.0.3 or later |
| [Haptics](https://www.outsystems.com/forge/component-overview/22851/haptics-plugin-odc) | - | 1.2.1 or later |
| [Key Store](https://www.outsystems.com/forge/component-versions/1550) | 2.5.1 or later | 1.4.1 or later |
| [Keyboard](https://www.outsystems.com/forge/component-overview/22852/keyboard-plugin-odc) | - | 1.2.1 or later |
| [InAppBrowser](https://www.outsystems.com/forge/component-versions/1558) | 4.0.4 or later | 3.0.3 or later |
| [Local Notifications](https://www.outsystems.com/forge/component-overview/1541/local-notifications-plugin) | - | 1.0.5 or later |
| [Location](https://www.outsystems.com/forge/component-overview/1395/location-plugin) | 6.2.3 or later | 2.3.4 or later |
| [OneSignal](https://www.outsystems.com/forge/component-versions/2119) | 3.8.3 or later | 1.2.3 or later |
| [Payments](https://www.outsystems.com/forge/component-versions/13678) | 1.2.9 or later | 1.2.1 or later |
| [Performance Monitoring (Firebase)](https://www.outsystems.com/forge/component-versions/10706) | 2.2.2 or later | 1.4.2 or later |
| [SSL Pinning](https://www.outsystems.com/forge/component-versions/1873) | 7.1.2 or later | 1.2.4 or later |
| [Touch ID](https://www.outsystems.com/forge/component-versions/1431) | 3.5.1 or later | 1.4.1 or later |

## Breaking changes { #breaking-changes }

Here's the list of breaking changes that apply to MABS 13 for building **Cordova** apps on iOS.

* The iOS project layout changed, and it may impact custom plugin hooks:
    * The app folder is always `platforms/ios/App/`, the Xcode project is always `App.xcodeproj`, and the Info.plist file is always `App/App-Info.plist`, instead of being named after the app.
    * CordovaLib moved to `platforms/ios/packages/cordova-ios/CordovaLib/`.
    * Hooks that build a path from the app name, patch CordovaLib at the old location, or set up their own bridging header no longer work. Plugins that declare `<header-file type="BridgingHeader">` in `plugin.xml` aren't affected. Hooks that must work on both MABS 12 and MABS 13 must check which path exists.
* The `xcode` module is no longer available at the project root. Hooks that call `require("xcode")` may fail.
* `CDVWebViewEngine` is no longer public. Plugins that import `<Cordova/CDVWebViewEngine.h>` don't compile.
* `OSWKWebViewEngine` is no longer available. Plugins that reference this class don't compile.
* iOS no longer calls the AppDelegate for URL and universal link events. Plugins that implement `application:openURL:options:` or `application:continueUserActivity:restorationHandler:` must listen for `CDVPluginHandleOpenURLNotification` and `CDVPluginContinueUserActivityNotification` instead.
* Setting the `scheme` preference to a value other than `outsystems` prevents the app from loading.
