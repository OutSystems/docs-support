---
summary: 'OS-PLUG-FCMS-0017 error has a different meaning on each platform: SetDeliveryMetricsExportToBigQuery fails on iOS, and ClearNotifications fails on Android.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 833ee750-9b8a-45ba-8bee-a4c91f0c534b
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
  - fcm-platform-action-android-error
  - fcm-platform-action-ios-error
isautopublish: true
---

# OS-PLUG-FCMS-0017

## Error message

The error message differs depending on the platform.

### Error message on iOS

Couldn't set the value for exporting message delivery metrics to BigQuery.

### Error message on Android

Couldn't clear notifications.

## Platform

iOS and Android

## Cause

This error code is returned by a different action on each platform.

On iOS, the `SetDeliveryMetricsExportToBigQuery` action ran, but the plugin couldn't read the value passed in `Enable`.

On Android, the `ClearNotifications` action couldn't clear the app's notifications from the notification center.

## Impact

On iOS, the delivery metrics export setting isn't changed. The `SetDeliveryMetricsExportToBigQuery` action fails.

On Android, the notifications aren't cleared. The `ClearNotifications` action fails.

## Recommended action

On iOS, make sure `Enable` is set to `True` or `False` before calling `SetDeliveryMetricsExportToBigQuery`.

On Android, ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0017).
