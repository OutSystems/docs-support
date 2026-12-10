---
summary: 'OS-PLUG-FCMS-0016 error occurs when the Firebase Cloud Messaging plugin can''t fetch the pending silent notifications.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 9ffe7427-cebc-4039-b3f7-55629fe61c17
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
  - fcm-fetch-pending-notifications-error
isautopublish: true
---

# OS-PLUG-FCMS-0016

## Error message

Couldn't fetch silent notifications.

## Platform

iOS and Android

## Cause

The Firebase Cloud Messaging plugin couldn't read the pending silent notifications from the local database when the `GetPendingNotifications` action ran.

## Impact

The pending silent notifications aren't returned. The `GetPendingNotifications` action fails.

## Recommended action

Ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0016).
