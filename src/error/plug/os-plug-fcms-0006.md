---
summary: 'OS-PLUG-FCMS-0006 error occurs when the Firebase Cloud Messaging plugin can''t unsubscribe the device from a topic.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: 51de0ef9-8f96-4622-880b-113ee224d348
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
  - fcm-unsubscribe-topic-error
isautopublish: true
---

# OS-PLUG-FCMS-0006

## Error message

Couldn't unsubscribe from topic.

## Platform

iOS and Android

## Cause

The Firebase Cloud Messaging plugin couldn't unsubscribe the device from the topic when the `Unsubscribe` action ran. This can happen when the topic name is invalid or the device has no network connectivity.

## Impact

The device stays subscribed and keeps receiving notifications sent to the topic. The `Unsubscribe` action fails.

## Recommended action

Make sure the topic name is valid and the device has network connectivity, then ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0006).
