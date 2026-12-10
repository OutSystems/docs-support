---
summary: 'OS-PLUG-FCMS-0001 error occurs when the Firebase Cloud Messaging plugin can''t register the device for push notifications.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 6524f390-44a7-494a-9b98-0b36ec832651
app_type: mobile apps
platform-version: odc,o11
figma:
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - service studio
  - odc studio
coverage-type:
  - unblock
topic:
  - fcm-register-device-error
isautopublish: true
---

# OS-PLUG-FCMS-0001

## Error message

Couldn't register your device.

## Platform

iOS and Android

## Cause

The Firebase Cloud Messaging plugin couldn't register the device with Firebase Cloud Messaging (FCM) when the `RegisterDevice` action ran, and no more specific cause was identified. This usually points to a missing or invalid Firebase configuration, or a lack of network connectivity.

On iOS, `RegisterDevice` also subscribes the device to the app's default topics, so this error also occurs when that subscription fails.

## Impact

The device isn't registered to receive push notifications. The `RegisterDevice` action fails.

## Recommended action

Make sure the Firebase configuration file (`GoogleService-Info.plist` on iOS, `google-services.json` on Android) is correctly added to the app, the Firebase project is set up for the platform, and the device has network connectivity. On iOS, also make sure the Firebase project has an APNs authentication key or certificate configured. Then ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0001).
