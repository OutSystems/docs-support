---
summary: MABS 13 builds mobile apps with the iOS 27 and Android 17 SDKs, supports Cordova iOS 8, Cordova Android 15, and Capacitor 9, and lists the minimum plugin versions required.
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
  - unblock
tags:
  - Android
  - Capacitor
  - Cordova
  - iOS
  - Mobile app
  - Optimization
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
* Support for Cordova iOS 8.2.0, Cordova Android 15.1.0, and Capacitor 9.
* Support for Swift Package Manager (SPM) for iOS dependencies, used by default in Capacitor apps. CocoaPods became read-only on 2 December 2026.
* Updated supported plugins for the new SDKs. For the minimum versions, refer to [System requirements](#system-requirements).
* Edge-to-edge screens. You declare your layout once, and MABS handles safe areas for each OS version.
* Themed app icons, on Android and iOS, from a single monochrome asset.
* Android code optimization with R8, on by default, to meet the Google Play DEX requirement that starts in February 2027. For more information, refer to [Optimize Android code with R8](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/optimize_android_code_with_r8/) for ODC and [Optimize Android code with R8](https://success.outsystems.com/documentation/11/deploying_apps/mobile_apps_packaging_and_delivery/customize_your_mobile_app/optimize_android_code_with_r8/) for O11.

## System requirements {#system-requirements}

Apps built with MABS 13 require iOS 16 or later.

The following table lists the minimum plugin versions that MABS 13 requires. For more details, select the plugin name on the Forge.

| Plugin | Required minimum version for O11 | Required minimum version for ODC |
| --- | --- | --- |
| [Analytics (Firebase)](https://www.outsystems.com/forge/component-versions/10704) | 2.4.3 or later | 1.7.3 or later |
| [Barcode](https://www.outsystems.com/forge/component-versions/1403) | 6.1.3 or later | 2.2.3 or later |
| [Camera](https://www.outsystems.com/forge/component-versions/1390) | 8.0.4 or later | 2.0.5 or later |
| [Calendar](https://www.outsystems.com/forge/component-versions/1566) | 3.1.6 or later | 2.0.1 or later |
| [Ciphered Local Storage](https://www.outsystems.com/forge/component-versions/1500) | 3.3.3 or later | 1.2.3 or later |
| [Contacts](https://www.outsystems.com/forge/component-versions/1394) | - | 2.0.2 or later |
| [Cloud Messaging (Firebase)](https://www.outsystems.com/forge/component-versions/12174) | 4.4.11 or later | 3.3.5 or later |
| [Crash Reporting (Firebase)](https://www.outsystems.com/forge/component-versions/10705) | 2.2.5 or later | 1.5.5 or later |
| [File](https://www.outsystems.com/forge/component-versions/1633) | 4.1.4 or later | 2.2.3 or later |
| [File Transfer](https://www.outsystems.com/forge/component-versions/1409) | 3.1.5 or later | 2.2.4 or later |
| [File Viewer](https://www.outsystems.com/forge/component-versions/1606) | 3.0.6 or later | 2.1.4 or later |
| [Health & Fitness](https://www.outsystems.com/forge/component-versions/11715) | 3.0.4 or later | 2.0.4 or later |
| [Haptics](https://www.outsystems.com/forge/component-overview/22851/haptics-plugin-odc) | - | 1.2.1 or later |
| [Key Store](https://www.outsystems.com/forge/component-versions/1550) | 2.5.3 or later | 1.4.3 or later |
| [Keyboard](https://www.outsystems.com/forge/component-overview/22852/keyboard-plugin-odc) | - | 1.2.1 or later |
| [InAppBrowser](https://www.outsystems.com/forge/component-versions/1558) | 4.1.1 or later | 3.1.1 or later |
| [Local Notifications](https://www.outsystems.com/forge/component-overview/1541/local-notifications-plugin) | - | 1.0.5 or later |
| [Location](https://www.outsystems.com/forge/component-overview/1395/location-plugin) | 6.2.3 or later | 2.3.4 or later |
| [OneSignal](https://www.outsystems.com/forge/component-versions/2119) | 3.8.3 or later | 1.2.3 or later |
| [Payments](https://www.outsystems.com/forge/component-versions/13678) | 1.2.10 or later | 1.2.2 or later |
| [Performance Monitoring (Firebase)](https://www.outsystems.com/forge/component-versions/10706) | 2.2.2 or later | 1.4.2 or later |
| [SSL Pinning](https://www.outsystems.com/forge/component-versions/1873) | 7.1.2 or later | 1.2.4 or later |
| [Touch ID](https://www.outsystems.com/forge/component-versions/1431) | 3.5.1 or later | 1.4.1 or later |

The following table lists the plugins that MABS 13 supports and their minimum supported versions. OutSystems recommends using the version available on the Forge. For more details, select the plugin name on the Forge.

| Plugin | Supported minimum version for O11 | Supported minimum version for ODC |
| --- | --- | --- |
| [Calendar](https://www.outsystems.com/forge/component-versions/1566) | 4.0.0 or later | 2.0.1 or later |
| [Contacts](https://www.outsystems.com/forge/component-versions/1394) | 5.0.0 or later | 2.0.2 or later |
| [InAppBrowser](https://www.outsystems.com/forge/component-versions/1558) | 5.0.0 or later | 4.0.0 or later |
| [Keyboard](https://www.outsystems.com/forge/component-overview/22852/keyboard-plugin-odc) | - | 1.2.2 or later |
| [Local Notifications](https://www.outsystems.com/forge/component-overview/1541/local-notifications-plugin) | 8.0.0 or later | 2.0.0 or later |
| [Location](https://www.outsystems.com/forge/component-overview/1395/location-plugin) | 7.0.0 or later | 3.0.0 or later |

## Breaking changes { #breaking-changes }

### Capacitor apps { #breaking-changes-capacitor }

#### Android and iOS { #breaking-changes-capacitor-all }

* Adoption of Capacitor 9. Plugins that use APIs that Capacitor 9 removed don't compile. For the removed APIs and their replacements, refer to [Updating plugins to 9.0](https://capacitorjs.com/docs/updating/plugins/9-0).
* The [@capacitor/network](https://capacitorjs.com/docs/apis/network) plugin is no longer included in the app:
    * JavaScript that uses `CapacitorPlugins.Network`, such as `Network.getStatus()` or a `networkStatusChange` listener, throws an error. Use [`navigator.connection.type`](https://developer.mozilla.org/en-US/docs/Web/API/NetworkInformation/type) and [`navigator.onLine`](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/onLine) instead.
    * On iOS, `navigator.connection.type` is read-only and can return `ethernet`.
    * On iOS, the `online` event on `document` no longer fires when the device switches between Wi-Fi and cellular.
* The [@capacitor/status-bar](https://capacitorjs.com/docs/apis/status-bar) plugin is no longer included in the app. For more information, refer to [Customize system bars with edge-to-edge display](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/customize_system_bars_with_edge_to_edge_display/).
    * JavaScript that calls the `StatusBar` plugin throws an error, and its events, such as `statusTap`, no longer fire.
    * The `systemBars.statusBarBackgroundColor` app configuration has no effect.
    * On iOS, the status bar no longer has a black background, and the app draws behind it.
* `xml` Build Actions, and `manifest` Build Actions on Android, apply XML differently. For more information, refer to [Android build actions](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/build_actions/android_build_actions/) and [iOS build actions](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/build_actions/ios_build_actions/).
    * `inject` entries add the XML to every node that `target` matches, instead of only the first one. Build Actions whose `target` matches more than one node now change all of them.
    * Text in the XML keeps its spaces and line breaks. Values written with surrounding spaces or across several lines now keep them in the generated file.
* [Build Actions](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/build_actions/) check every variable value against the variable's `type`, including a `default` that `parameters` overrides. Build Actions fail the build when a value isn't of the variable's `type`, such as a `default` of `"1"` for a `number` or a `parameters` value of `"yes"` for a `boolean`. They also fail the build when a `type` isn't `string`, `number`, `boolean`, `array`, or `object`.

#### Android { #breaking-changes-capacitor-android }

* Apps build with Gradle 9 and Android Gradle Plugin 9. Plugins and [`gradle` Build Actions](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/build_actions/android_build_actions/) that add Gradle code, fail the build when they don't support Gradle 9 or Android Gradle Plugin 9.
* `MainActivity.java` now overrides `onCreate`, which may affect [`code` Build Actions](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/build_actions/android_build_actions/) that change this file:
    * Build Actions that patch `MainActivity.java` against the empty class body no longer apply, and `replace` entries that target the empty class body change nothing.
    * Build Actions that add their own `onCreate` must merge it into the existing one. Build Actions that target the `BridgeActivity` import still work.
* The [`appName` Build Action](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/build_actions/android_build_actions/) now escapes the app name and also sets the name that the launcher shows. Names that were escaped by hand, such as `It\'s` or `A &amp; B`, now show the escape characters. Write the name as it should show.
* Release and Google Play builds optimize and obfuscate the app's code with R8 by default. For more information, refer to [Optimize Android code with R8](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/optimize_android_code_with_r8/).

#### iOS { #breaking-changes-capacitor-ios }

* The minimum iOS version is 16, instead of 15. Devices on iOS 15 can't install apps built with MABS 13.
* The app starts through a SwiftUI `App/App.swift` with the scene lifecycle. `Main.storyboard`, the lifecycle methods in `App/AppDelegate.swift`, and their `ApplicationDelegateProxy` calls are no longer included, which may affect [`code` Build Actions](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/build_actions/ios_build_actions/) that change `App/AppDelegate.swift`:
    * Build Actions that target `import Capacitor` in `App/AppDelegate.swift` must target `App/App.swift` instead.
    * Build Actions that patch the removed lifecycle methods no longer apply.
    * Code that relied on the `ApplicationDelegateProxy` calls must move to `CapacitorView` and `SceneDelegateProxy`.
* Apps build with Swift Package Manager (SPM) by default, instead of CocoaPods, unless a plugin in the app supports only CocoaPods. MABS 13 ignores the `spmPreview` build configuration, so apps that set it to `false` also build with SPM. To keep building with CocoaPods, set [`iosPackageManager`](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/universal_extensibility_configurations_json_schema/app_extensibility_configuration_json_schema/#ios-package-manager) to `cocoapods` in the extensibility configuration.
* The `UIDesignRequiresCompatibility` Info.plist key has no effect, so native iOS controls always use Liquid Glass.

### Cordova apps { #breaking-changes-cordova }

#### Android and iOS { #breaking-changes-cordova-all }

* The main WebView only loads pages from the app's own host. Pages on other hosts open in the device's browser, and iframes that point to other hosts stay blank on iOS. To allow a host, add it to `network.allowNavigation` in the extensibility configuration in ODC, or to the `OSAllowNavigation` preference in O11. For more information, refer to [`allowNavigation`](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/universal_extensibility_configurations_json_schema/app_extensibility_configuration_json_schema/#allow-navigation) for ODC and [Allow navigation to other hosts](https://success.outsystems.com/documentation/11/deploying_apps/mobile_apps_packaging_and_delivery/customize_your_mobile_app/configure_accessible_domains_for_your_mobile_app/#allow-navigation) for O11.
* The [cordova-plugin-network-information](https://github.com/apache/cordova-plugin-network-information) plugin is no longer included in the app, and `navigator.connection` follows the [NetworkInformation Web API](https://developer.mozilla.org/en-US/docs/Web/API/NetworkInformation):
    * JavaScript that references the global `Connection` object or calls `navigator.connection.getInfo()` throws an error.
    * `navigator.connection.type` returns only `wifi`, `cellular`, `ethernet`, `none` or `unknown`. Cellular connections that returned `2g`, `3g`, `4g` or `5g` now return `cellular`.
    * On iOS, `navigator.connection.type` is read-only and can return `ethernet`.
    * The `online` event on `document` no longer fires when the app starts. On iOS, it also no longer fires when the device switches between Wi-Fi and cellular.
* Deep links in Cordova apps are handled the same way as in Capacitor apps: by default, the app navigates to the deep link URL, and the `window.handleOpenURL` function customizes this behavior. For more information, refer to [Customize deeplink behavior](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/cordova_based_extensibility_configuration_json_schema/cordova_based_extensibility_configurations_use_cases/#customize-deeplink-behavior) for ODC and [Customize Deeplink Behavior](https://success.outsystems.com/documentation/11/deploying_apps/mobile_apps_packaging_and_delivery/customize_your_mobile_app/customize_deeplink_behavior/) for O11.
    * The `DeepLinksHandlerType` preference and the `deeplinksHandler` property no longer have any effect.
    * Apps that used the `event` handler no longer receive deep links in `OSDeepLinksHandlerChannel`, and the app navigates instead. Move that logic to `window.handleOpenURL`.
    * Apps that define `window.handleOpenURL` without using the `function` handler now have it called for every deep link, and the app no longer navigates on its own.
    * Only deep links whose scheme is the app's URL scheme and whose host is the app name are handled. Deep links without a path open the app's home screen.

#### Android { #breaking-changes-cordova-android }

* Adoption of cordova-android 15.1.0 with Android Gradle Plugin 9, which compiles Kotlin code without a separate Kotlin plugin. Plugins whose Gradle files apply the `kotlin-android` plugin fail the build, and the `GradlePluginKotlinVersion` preference has no effect.
* Apps use edge-to-edge display by default, so the app draws behind the transparent status bar and navigation bar. To keep the MABS 12 layout, set the `AndroidEdgeToEdge` preference to `false`. For more information, refer to [Customize system bars with edge-to-edge display](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/customize_system_bars_with_edge_to_edge_display/) for ODC and [Customize the application system bars with edge-to-edge display](https://success.outsystems.com/documentation/11/deploying_apps/mobile_apps_packaging_and_delivery/customize_your_mobile_app/customize_the_application_system_bars_with_edge_to_edge_display/) for O11.
    * When `AndroidEdgeToEdge` is `true` or not set, the `NavigationBarBackgroundColor` preference, the `window.OSNavigationBar.setNavigationBarColor()` and `window.statusbar.setBackgroundColor()` functions, and the `window.statusbar.visible` property have no visible effect, and the `StatusBarBackgroundColor` preference only sets the color of the system bar icons.
    * The `window.OutSystemsNative.NavigationBar` API is no longer available. JavaScript that calls `OutSystemsNative.NavigationBar.setNavigationBarColor()` throws an error. Use `window.OSNavigationBar.setNavigationBarColor()` instead.
* Release and Google Play builds optimize and obfuscate the app's code with R8 by default. For more information, refer to [Optimize Android code with R8](https://success.outsystems.com/documentation/outsystems_developer_cloud/building_apps/mobile_apps/configure_mobile_apps/optimize_android_code_with_r8/) for ODC and [Optimize Android code with R8](https://success.outsystems.com/documentation/11/deploying_apps/mobile_apps_packaging_and_delivery/customize_your_mobile_app/optimize_android_code_with_r8/) for O11.

#### iOS { #breaking-changes-cordova-ios }

* The minimum iOS version is 16, instead of 15. Devices on iOS 15 can't install apps built with MABS 13.
* Adoption of cordova-ios 8.2.0. Plugins that declare a `cordova-ios` engine version lower than 8 in `plugin.xml` aren't added to the iOS app, and the build doesn't show an error.
* The iOS project structure changed, which may affect custom hooks that reference its files:
    * The app folder is always `platforms/ios/App/`, the Xcode project is always `App.xcodeproj`, and the Info.plist file is always `App/App-Info.plist`, instead of being named after the app.
    * CordovaLib moved to `platforms/ios/packages/cordova-ios/CordovaLib/`.
    * Hooks that build a path from the app name, patch CordovaLib at the old location, or set up their own bridging header no longer work. Plugins that declare `<header-file type="BridgingHeader">` in `plugin.xml` aren't affected. Hooks that must work on both MABS 12 and MABS 13 must check which path exists.
* The `xcode` module is no longer available at the project root. Hooks that call `require("xcode")` may fail.
* `CDVWebViewEngine` is no longer public. Plugins that import `<Cordova/CDVWebViewEngine.h>` don't compile.
* The app uses the iOS scene lifecycle, so iOS no longer calls the AppDelegate for URL and universal link events. Plugins that implement `application:openURL:options:` or `application:continueUserActivity:restorationHandler:` must listen for `CDVPluginHandleOpenURLNotification` and `CDVPluginContinueUserActivityNotification` instead.
* The `UIDesignRequiresCompatibility` Info.plist key has no effect, so native iOS controls always use Liquid Glass.
