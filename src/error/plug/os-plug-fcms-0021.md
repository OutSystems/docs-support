---
summary: 'OS-PLUG-FCMS-0021 error occurs when the GetAPNsToken action runs on Android, where it isn''t available.'
tags:
  - Android
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 08b5cf0e-89d4-45f6-8388-0697ac2bed83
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
  - fcm-apns-token-not-available
isautopublish: true
---

# OS-PLUG-FCMS-0021

## Error message

This method is only available on iOS.

## Platform

Android

## Cause

The `GetAPNsToken` action ran on Android. The Apple Push Notification service (APNs) token only exists on iOS.

## Impact

No token is returned. The `GetAPNsToken` action fails.

## Recommended action

Call `GetAPNsToken` only on iOS. Use the OutSystems Common Plugin to check which platform the app is running on before calling it. To get the Firebase Cloud Messaging (FCM) registration token on Android, use the `GetToken` action.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0021).
