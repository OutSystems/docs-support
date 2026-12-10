---
summary: 'OS-PLUG-FCMS-0020 error occurs on Android when SendLocalNotification is called with a negative badge number.'
tags:
  - Android
  - Cordova
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 3f45bcaa-e097-4b05-875b-561e505c99c0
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
  - fcm-negative-badge-number
isautopublish: true
---

# OS-PLUG-FCMS-0020

## Error message

Couldn't send notification because the badge number can’t be negative.

## Platform

Android

## Cause

The `SendLocalNotification` action ran with a negative `BadgeNumber`. The badge number must be 0 or greater.

## Impact

The local notification isn't shown. The `SendLocalNotification` action fails.

## Recommended action

Pass a `BadgeNumber` of 0 or greater to `SendLocalNotification`. Validate the value before calling the action.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0020).
