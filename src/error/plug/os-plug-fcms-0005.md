---
summary: 'OS-PLUG-FCMS-0005 error occurs when the Firebase Cloud Messaging plugin can''t subscribe the device to a topic.'
tags:
  - Android
  - Cordova
  - iOS
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
guid: db607cb0-b9a0-4954-9d43-8977b21a4e5b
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
  - fcm-subscribe-topic-error
isautopublish: true
---

# OS-PLUG-FCMS-0005

## Error message

Couldn't subscribe to topic.

## Platform

iOS and Android

## Cause

The Firebase Cloud Messaging plugin couldn't subscribe the device to the topic when the `Subscribe` action ran. This can happen when the topic name is invalid (for example, it contains spaces) or the device has no network connectivity.

On iOS, the `GetToken` action also returns this error. After getting the token, `GetToken` subscribes the device to the app's general topic, and this error means that subscription failed.

## Impact

The device isn't subscribed to the topic and won't receive notifications sent to it. The `Subscribe` action fails. When the error comes from `GetToken` on iOS, the action fails and no token is returned.

## Recommended action

Make sure the topic name is valid and the device has network connectivity, then ask the user to try again.

If the problem persists, open a support case with [OutSystems support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-PLUG-FCMS-0005).
