---
summary: OS-MABS-CNF-40007 in OutSystems 11 (O11) occurs when an Android code optimization preference in the extensibility configurations has an invalid value.
tags:
  - Android
  - Extensions
  - Libraries
  - Mobile app
  - Optimization
  - Settings
  - Troubleshooting
guid: 3ac990eb-f250-4d5c-90a8-327904fb7695
locale: en-us
app_type: mobile apps
platform-version: o11
figma:
audience:
  - Developer
outsystems-tools:
  - service studio
coverage-type:
  - unblock
topic:
  - invalid-preference-value-error
isautopublish: true
---

# OS-MABS-CNF-40007

## Error message

`Invalid value for preference {0} in your extensibility configurations. Review it and try again.`

`{0}` is the name of the preference with the invalid value.

## Cause

This error occurs in Android builds when one of the Android code optimization preferences in the extensibility configurations has an invalid value:

* **OSAndroidMinifyEnabled** in the app isn't a JSON boolean. Only `true` and `false`, without quotes, are valid. For example, `"true"`, `"false"`, `"True"`, and `1` cause this error.

* **OSAndroidProguardRules** in the app or in any library isn't valid base64. The value must be a single line in the standard base64 alphabet, with `=` padding. For example, a value with line breaks causes this error.

An empty value counts as not set and doesn't cause this error.

You can set these preferences under `preferences.global` or `preferences.android`. When both have a value, the value under `android` applies. Preference names are case-sensitive, so a preference with different casing, such as `osandroidminifyenabled`, isn't validated and has no effect.

Libraries can't turn code optimization on or off, so the build ignores **OSAndroidMinifyEnabled** in libraries. That value never causes this error.

## Impact

The Android app package can't be generated.

## Recommended action

Check the preference named in the error message in the extensibility configurations of your app and its libraries:

* For **OSAndroidMinifyEnabled**, set the value to `true` or `false`, without quotes. For example:

    ```json
    {
      "preferences": {
        "android": [
          { "name": "OSAndroidMinifyEnabled", "value": true }
        ]
      }
    }
    ```

* For **OSAndroidProguardRules**, encode your rules file with a standard base64 tool and write the output on a single line:

    * On macOS or Linux: `base64 -i rules.pro | tr -d '\n'`

    * On Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("rules.pro"))`

    Then paste the output as the value of the preference. For example:

    ```json
    {
      "preferences": {
        "android": [
          { "name": "OSAndroidProguardRules", "value": "LWtlZXAgY2xhc3MgY29tLm15Y29tcGFueS5teXBsdWdpbi4qKiB7ICo7IH0K" }
        ]
      }
    }
    ```

For more information about the extensibility configurations, refer to [Extensibility Configurations JSON Schema](https://success.outsystems.com/Documentation/11/Delivering_Mobile_Apps/Customize_Your_Mobile_App/Extensibility_Configurations_JSON_Schema).

If the problem persists, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-MABS-CNF-40007).
