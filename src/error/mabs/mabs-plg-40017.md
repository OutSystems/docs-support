---
summary: Couldn't install the Cordova plugin <plugin_name> because the plugin dependency <plugin_dependency> doesn't support this Cordova version.
tags:
  - Cordova
  - Mobile app
  - Plugins
  - Troubleshooting
locale: en-us
app_type: mobile apps
guid: b050a69e-17e6-46a8-aef5-d1c21a4f1c1f
platform-version: o11, odc
figma:
audience:
  - Developer
outsystems-tools:
  - service studio
  - service center
coverage-type:
  - unblock
topic:
  - plugin-dependency-error
isautopublish: true
---

# OS-MABS-PLG-40017

## Error message

`Couldn't install the Cordova plugin <plugin_name> because the plugin
dependency <plugin_dependency> doesn't support this Cordova version.`

## Cause

This error occurs when the plugin **&lt;plugin_name&gt;** has a dependency declared
which is incompatible with the Cordova version (or Cordova platform version)
this MABS version is using.

## Impact

Users can't generate the application package.

## Recommended action

Check the build logs on Service Center and fix the plugin dependency to match
the Cordova version or change the MABS version to a version compatible with the
plugin. Then, try to generate your application again.

You can check the [MABS
versions](../../release-articles/mabs/mabs-versions.md) article for the MABS
version you are using to validate the versions for Cordova CLI
or Cordova engine (android/ios).

<div class="info" markdown="1">

In MABS 13, a plugin whose `plugin.xml` declares a `cordova-ios` engine lower than 8 isn't added to the iOS app. The build doesn't show an error, so this error doesn't appear for it. The symptom is a missing plugin at runtime. To check, open the plugin's `plugin.xml` and look for `<engine name="cordova-ios" .../>`. For more information, refer to [Breaking changes for Cordova iOS apps](../../release-articles/mabs/mabs-13.md#breaking-changes-cordova-ios).

</div>

Learn more about generating mobile apps and how to get the build logs
[here](https://success.outsystems.com/Documentation/11/Delivering_Mobile_Apps/Generate_and_Distribute_Your_Mobile_App#download-mobile-app-build-logs).

If the problem persists, create a case with [OutSystems
support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-MABS-PLG-40017).
