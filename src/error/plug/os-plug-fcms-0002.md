---
summary: 'OS-PLUG-FCMS-0002 error occurs on iOS when the request for the notifications permission fails while registering the device.'
tags:
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 758de5a7-c269-44db-aecf-babcdb52e004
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
  - fcm-permission-request-error
isautopublish: true
---

# OS-PLUG-FCMS-0002

## Error message

Couldn't register your device due to lack of permissions.

## Platform

iOS

## Cause

When the `RegisterDevice` action runs, the plugin asks iOS for permission to show notifications. This error occurs when that request fails with a system error, so the permission couldn't be requested.

If the user denies the permission, the plugin returns [OS-PLUG-FCMS-0012](os-plug-fcms-0012.md) instead.

## Impact

The device isn't registered to receive push notifications. The `RegisterDevice` action fails.

## Recommended action

Ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0002).
