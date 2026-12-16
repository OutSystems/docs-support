---
summary: 'OS-PLUG-FCMS-0023 error occurs on iOS when the GetBadgeNumber action can''t read the app icon badge number.'
tags:
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: c08d37f4-3693-4179-816d-0cb33f96ebde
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
  - fcm-badge-read-error
isautopublish: true
---

# OS-PLUG-FCMS-0023

## Error message

Couldn't get badge number.

## Platform

iOS

## Cause

The `GetBadgeNumber` action ran, but the plugin couldn't read the current app icon badge number.

On Android, `GetBadgeNumber` isn't available and returns [OS-PLUG-FCMS-0019](os-plug-fcms-0019.md).

## Impact

The badge number isn't returned. The `GetBadgeNumber` action fails.

## Recommended action

Ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0023).
