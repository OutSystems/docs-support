---
summary: OS-MABS-PRJ-40005 in OutSystems Developer Cloud (ODC) occurs when an Android adaptive icon layer image isn't square or is smaller than 432 x 432 px.
tags:
  - Android
  - Capacitor
  - Mobile app
  - Native App
  - Troubleshooting
guid: 6de9ba19-67d0-4fcd-bbd8-a4ed86b02677
locale: en-us
app_type: mobile apps
platform-version: odc
figma:
audience:
  - Developer
outsystems-tools:
  - odc studio
coverage-type:
  - unblock
topic:
  - adaptive-icon-image-size-error
isautopublish: true
---

# OS-MABS-PRJ-40005

## Error message

`Image for adaptive icon <Layer> must be square and at least 432x432 pixels, but is <Actual>.`

## Cause

An Android adaptive icon consists of up to three layers: foreground, background, and monochrome. ODC requires each layer image to be square. A raster image, such as a PNG, must also be at least 432 x 432 px. This error occurs when a layer image doesn't meet these requirements.

In the error message, `<Layer>` is the layer with the invalid image (`foreground`, `background`, or `monochrome`), and `<Actual>` is the size of that image in pixels.

You set the layer images in the `icons` build configuration of the app extensibility configuration. The following example sets the foreground, background, and monochrome layer images:

```json
{
  "buildConfigurations": {
    "icons": {
      "android": {
        "adaptiveIcon": {
          "foregroundImage": "$images.AdaptiveIconForeground",
          "backgroundImage": "$images.AdaptiveIconBackground",
          "monochromeImage": "$images.AdaptiveIconMonochrome"
        }
      }
    }
  }
}
```

## Impact

The app package can't be generated.

## Recommended action

Replace the **&lt;Layer&gt;** image with one of the following:

* A square raster image, such as a PNG, of at least 432 x 432 px.
* A square SVG image of any size.

After you replace the image, regenerate your app.

For more information about the layer image requirements, refer to [Modify the app icon](https://www.outsystems.com/tk/redirect?g=ec332b4f-d0ce-48dc-b76b-55fad72d3633).

If the problem persists, create a case with [OutSystems Support](https://www.outsystems.com/support/portal/open-support-case?ErrorCode=OS-MABS-PRJ-40005).
