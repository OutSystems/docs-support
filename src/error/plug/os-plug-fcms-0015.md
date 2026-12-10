---
summary: 'OS-PLUG-FCMS-0015 error occurs on iOS when GetPendingNotifications can''t clear the returned silent notifications.'
tags:
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 9990cc31-2813-4546-8f8f-ff6ae90ccc1f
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
  - fcm-clear-pending-notifications-error
isautopublish: true
---

# OS-PLUG-FCMS-0015

## Error message

Couldn't delete notification.

## Platform

iOS

## Cause

The `GetPendingNotifications` action ran with `ClearFromDatabase` set to `True`. The plugin fetched the pending silent notifications, but couldn't delete them from the local database.

## Impact

The `GetPendingNotifications` action fails and doesn't return the notifications. They stay in the local database.

## Recommended action

Ask the user to try again. If the error persists, call `GetPendingNotifications` with `ClearFromDatabase` set to `False`.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0015).
