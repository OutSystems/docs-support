---
summary: 'OS-PLUG-FCMS-0019 error occurs when the GetBadgeNumber action runs on Android, where it isn''t available.'
tags:
  - Android
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: d42c09a9-3ec8-4915-8b66-66b2f1da5fc6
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
  - fcm-get-badge-not-available
isautopublish: true
---

# OS-PLUG-FCMS-0019

## Error message

Couldn't get badge because it's not available on Android.

## Platform

Android

## Cause

The `GetBadgeNumber` action ran on Android, where reading the app icon badge number isn't available.

## Impact

The badge number isn't returned. The `GetBadgeNumber` action fails.

## Recommended action

Call `GetBadgeNumber` only on iOS. Use the OutSystems Common Plugin to check which platform the app is running on before calling it.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0019).
