---
summary: 'OS-PLUG-FCMS-0018 error occurs when the SetBadgeNumber action runs on Android, where it isn''t available.'
tags:
  - Android
  - Cordova
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: a2aac5bd-0464-4959-b7fe-f8463778d6c9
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
  - fcm-set-badge-not-available
isautopublish: true
---

# OS-PLUG-FCMS-0018

## Error message

Couldn't get badge because it's not available on Android.

## Platform

Android

## Cause

The `SetBadgeNumber` action ran on Android, where setting the app icon badge number isn't available. The error message mentions getting the badge, but this error comes from `SetBadgeNumber`. `GetBadgeNumber` returns [OS-PLUG-FCMS-0019](os-plug-fcms-0019.md).

On Android, the badge number can only be set when sending a local notification, through the `BadgeNumber` input of the `SendLocalNotification` action.

## Impact

The badge number isn't set. The `SetBadgeNumber` action fails.

## Recommended action

Call `SetBadgeNumber` only on iOS. Use the OutSystems Common Plugin to check which platform the app is running on before calling it. To set a badge number on Android, use the `BadgeNumber` input of `SendLocalNotification`.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0018).
