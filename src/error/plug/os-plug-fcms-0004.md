---
summary: 'OS-PLUG-FCMS-0004 error occurs on iOS when the device''s FCM registration token can''t be deleted while unregistering the device.'
tags:
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 9215dd60-73a3-49ae-85d7-3de6204fd446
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
  - fcm-token-deletion-error
isautopublish: true
---

# OS-PLUG-FCMS-0004

## Error message

Couldn't unregister your device due to an error while deleting the token.

## Platform

iOS

## Cause

When the `UnregisterDevice` action runs, the plugin first deletes the device's Firebase Cloud Messaging (FCM) registration token. This error occurs when deleting the token fails, for example because the device has no network connectivity.

## Impact

The token isn't deleted and the device stays registered. The `UnregisterDevice` action fails.

## Recommended action

Make sure the device has network connectivity, then ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0004).
