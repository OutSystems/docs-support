---
summary: 'OS-PLUG-FCMS-0022 error occurs on Android when SendLocalNotification is called with an empty title.'
tags:
  - Android
  - Cordova
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 19b6366c-18d2-4ce1-8a41-23ff57b1722a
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
  - fcm-empty-notification-title
isautopublish: true
---

# OS-PLUG-FCMS-0022

## Error message

Couldn't send notification, as the title cannot be empty.

## Platform

Android

## Cause

The `SendLocalNotification` action ran with an empty `NotificationTitle`. A local notification must have a title.

## Impact

The local notification isn't shown. The `SendLocalNotification` action fails.

## Recommended action

Pass a non-empty `NotificationTitle` to `SendLocalNotification`. Validate the title before calling the action.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0022).
