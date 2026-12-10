---
summary: 'OS-PLUG-FCMS-0009 error occurs on iOS when the SetBadgeNumber action can''t read the badge number.'
tags:
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 5cad02f4-6108-4382-97d3-b77e9ee2147d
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
  - fcm-set-badge-error
isautopublish: true
---

# OS-PLUG-FCMS-0009

## Error message

Couldn't set badge number.

## Platform

iOS

## Cause

The `SetBadgeNumber` action ran, but the plugin couldn't read the value passed in `BadgeNumber`.

On Android, `SetBadgeNumber` isn't available and returns [OS-PLUG-FCMS-0018](os-plug-fcms-0018.md).

## Impact

The app icon badge number isn't updated. The `SetBadgeNumber` action fails.

## Recommended action

Make sure `BadgeNumber` is set to a valid integer before calling `SetBadgeNumber`.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0009).
