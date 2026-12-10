---
summary: 'OS-PLUG-FCMS-0007 error occurs when the Firebase Cloud Messaging plugin can''t obtain the device token.'
tags:
  - Android
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 91d1625d-7bf3-44e3-9d5c-030cb86b2752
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
  - fcm-obtain-token-error
isautopublish: true
---

# OS-PLUG-FCMS-0007

## Error message

Couldn't obtain token.

## Platform

iOS and Android

## Cause

The Firebase Cloud Messaging plugin couldn't obtain the Firebase Cloud Messaging (FCM) registration token when the `GetToken` action ran. This usually points to a missing or invalid Firebase configuration, or a lack of network connectivity.

On iOS, the `GetAPNsToken` action also returns this error when the Apple Push Notification service (APNs) token isn't available. On Android, `GetAPNsToken` returns [OS-PLUG-FCMS-0021](os-plug-fcms-0021.md).

## Impact

The app can't get the token needed to send push notifications to the device. The `GetToken` or `GetAPNsToken` action fails.

## Recommended action

Make sure the Firebase configuration file (`GoogleService-Info.plist` on iOS, `google-services.json` on Android) is correctly added to the app, the Firebase project is set up for the platform, and the device has network connectivity. On iOS, also make sure the Firebase project has an APNs authentication key or certificate configured. Then ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0007).
