---
summary: 'OS-PLUG-FCMS-0003 error occurs when the Firebase Cloud Messaging plugin can''t unregister the device.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 7c430a46-b5bd-4934-b455-6760258c5d64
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
  - fcm-unregister-device-error
isautopublish: true
---

# OS-PLUG-FCMS-0003

## Error message

Couldn't unregister your device.

## Platform

iOS and Android

## Cause

The Firebase Cloud Messaging plugin couldn't unregister the device from Firebase Cloud Messaging (FCM) when the `UnregisterDevice` action ran. This can happen when the device has no network connectivity.

On iOS, this error occurs when removing the device from the app's default topics fails. If deleting the FCM registration token fails, the plugin returns [OS-PLUG-FCMS-0004](os-plug-fcms-0004.md) instead.

## Impact

The device may stay registered and keep receiving push notifications. The `UnregisterDevice` action fails.

## Recommended action

Make sure the device has network connectivity, then ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0003).
