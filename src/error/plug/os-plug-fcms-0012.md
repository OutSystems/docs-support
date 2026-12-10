---
summary: 'OS-PLUG-FCMS-0012 error occurs when the user denies the notifications permission while the device is being registered.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 6eaefb5b-85c9-4958-acb8-daf1b9f0b4d4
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
  - fcm-permission-denied
isautopublish: true
---

# OS-PLUG-FCMS-0012

## Error message

The error message differs depending on the platform.

### Error message on iOS

Couldn't request permission to send notifications.

### Error message on Android

Permission to receive notifications was denied.

## Platform

iOS and Android

## Cause

The notifications permission was denied when the `RegisterDevice` action requested it. This happens when the user denies the permission request, or previously denied or revoked it in the device settings.

On iOS, despite the message, this error means the user denied the permission, not that the request failed. If the request itself fails, the plugin returns [OS-PLUG-FCMS-0002](os-plug-fcms-0002.md).

On Android, the runtime notifications permission (`POST_NOTIFICATIONS`) is required from Android 13. On earlier Android versions, the permission is granted by default.

## Impact

The device isn't registered and the app can't show notifications. The `RegisterDevice` action fails.

## Recommended action

Explain to the user why the app needs notifications before calling `RegisterDevice`. If the user previously denied the permission, guide them to enable notifications for the app in the device settings.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0012).
