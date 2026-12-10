---
summary: 'OS-PLUG-FCMS-0014 error occurs when the Firebase Cloud Messaging plugin can''t send a local notification.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 2da5c0b6-2bd1-4b49-a589-40102e2535c2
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
  - fcm-send-local-notification-error
isautopublish: true
---

# OS-PLUG-FCMS-0014

## Error message

Couldn't send notification.

## Platform

iOS and Android

## Cause

The Firebase Cloud Messaging plugin couldn't send a local notification when the `SendLocalNotification` action ran. On iOS, this error also occurs when the plugin can't read the action's inputs.

On Android, an empty `NotificationTitle` returns [OS-PLUG-FCMS-0022](os-plug-fcms-0022.md) and a negative `BadgeNumber` returns [OS-PLUG-FCMS-0020](os-plug-fcms-0020.md) instead.

## Impact

The local notification isn't shown. The `SendLocalNotification` action fails.

## Recommended action

Make sure the inputs of `SendLocalNotification` are valid (a non-empty `NotificationTitle` and a `BadgeNumber` of 0 or greater) and that the user granted the notifications permission. Then ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0014).
