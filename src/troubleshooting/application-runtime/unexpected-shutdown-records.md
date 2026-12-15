---
summary: MABS 13 mobile apps send unexpected shutdown records instead of OSCrashHandler crash logs. Crash details are in Google Play Console and App Store Connect.
tags:
  - Android
  - Debugging
  - iOS
  - Logging
  - Mobile app
  - Native App
  - Troubleshooting
locale: en-us
guid: 6f7fdda4-45e1-4cbf-b7ea-ea16fcf2a833
app_type: mobile apps
platform-version: o11, odc
figma:
audience:
  - Developer
coverage-type:
  - understand
  - unblock
topic:
  - shutdown-records
isautopublish: true
---

# Unexpected shutdown records replace crash records in MABS 13

To find the `OSCrashHandler` crash logs of a mobile app built with MABS 13, note that the app doesn't send them. Instead, the app sends an unexpected shutdown record after it stops while in use. For the crash details, refer to [Crash details in the store consoles](#crash-details-in-the-store-consoles).

This article explains what an unexpected shutdown record means, which shutdowns don't send one, and where to find crash details. This article applies to O11 and ODC.

## Crash record behavior in MABS 13

Mobile apps built with MABS 13 or later don't send crash records with **Source** `OSCrashHandler`. The change affects O11 and ODC as follows:

* **O11**: The Service Center Error Log doesn't receive crash records with **Source** `OSCrashHandler` from these apps.
* **ODC**: The ODC Portal logs don't receive crash records with stack traces from these apps.

Instead, when the app stops while it's in use, the app sends an unexpected shutdown record at the next launch. The record is an error log with the following fixed message:

```
The app stopped unexpectedly the last time it was in use. For details, see Google Play Console or App Store Connect.
```

In O11, the record is in the Service Center Error Log, with **Source** `UnexpectedStop`. In ODC, the record is in the ODC Portal logs, with **Error** severity.

## What an unexpected shutdown record means

An unexpected shutdown record means that the app was in the foreground and stopped without the user closing it. Possible causes are a crash, the operating system ending the app to free memory, or the device battery running out. The record doesn't tell you which of these happened, and it has no stack trace.

The app sends the record at the next launch, not when the shutdown happens. The time of the record is the time the app launched again. If the user never opens the app again, the app doesn't send a record.

## Shutdowns that don't send an unexpected shutdown record

The app sends a record only when it stops while it's in use. Shutdowns that a developer causes don't send a record. The following sections list the shutdowns that don't send a record, the exceptions, and a known limitation.

### Shutdowns caused during development

To keep development activity out of the logs, the app doesn't send a record when the shutdown has one of the following causes:

* A debugger attached to the app.
* A reinstall or an update of the app that ended the running app.
* On Android 11 and later, a force-stop that ended the app, for example **Stop** in Android Studio or `adb shell am force-stop`.

### Shutdowns while the app isn't in use

The app is in use only while it's in the foreground. The app doesn't send a record in the following cases:

* The user swipes the app away from the app switcher or the recent apps screen.
* The app goes to the background, and then stops.
* The user locks the device, and then the app stops.
* On Android, the app crashes while a plugin shows its own screen.
* On iOS, the app crashes while it's inactive, for example while Control Center or a system alert is open.

### Shutdowns that send a record anyway

The following shutdowns send a record even though a developer caused them:

* On Android 9 and 10, the app sends a record after a force-stop without a debugger attached, including **Stop** in Android Studio. These Android versions don't tell the app why it stopped.
* On the iOS simulator, the app sends a record after you end it without a debugger attached, for example with `xcrun simctl terminate`. The record has `Simulator` set to `true`.

### Known limitation on physical iPhones

On a physical iPhone, installing a build with the same build number over the running app sends a record. Installing a build with a different build number doesn't send a record.

## Context in an unexpected shutdown record

In O11, the details of an unexpected shutdown record in Service Center list the build and device information under **Environment Information**. To tell records from development apart from records from production, use the following keys:

* `BuildType`: The build configuration of the app, `debug` or `release`. Apps that you generate with the **Debug** build type on Android or the **Development** build type on iOS show `debug`. Apps that you generate with the other build types show `release`.
* `Simulator`: `true` when the app runs on an iOS simulator or an Android emulator, and `false` on a physical device.

In ODC, the **Logs** screen of the ODC Portal shows only the time, severity, asset, message, and user of an unexpected shutdown record. The screen doesn't show the build type, the simulator flag, or the device information.

## Crash details in the store consoles

For the stack trace of a crash, use Google Play Console for Android apps, and App Store Connect or Xcode Organizer for iOS apps. For store builds of apps built with MABS 13 or later, Google Play Console deobfuscates the stack traces and Apple symbolicates the crash reports automatically. You don't upload a mapping file or dSYM files.

The following points also apply to crash details in the store consoles:

* Google Play Console shows the warning "This App Bundle contains native code, and you've not uploaded debug symbols." You can ignore this warning. The only native code in the app bundle is a stripped SQLite library, and there are no debug symbols to upload.
* If your Android app uses AppShield, the crash reports in Google Play Console are only partly readable. Google Play Console deobfuscates the class names but sometimes not the crashing method, and the stack traces have no line numbers. AppShield doesn't affect iOS crash reports.
* Builds that you install from the QR code don't report crashes to Google Play Console, App Store Connect, or Xcode Organizer.
