---
title: "Callback Reference"
description: "The callbacks IRKitLens calls, and what each one receives"
order: 13
---

All `IRKitLens` callbacks run on the main thread.

| Callback                     | Receives                | Returns   | When |
| ---------------------------- | ----------------------- | --------- | ---- |
| `onIRCodeRecognized`         | `ImageModelShared`      | `Boolean` | A match, once its details load, once per IRCODE per match cycle, in every mode. `true` hides IRKit's result UI. See [Result Handling](../integration/result-handling.md#matches-onircoderecognized) |
| `onResultLinkTapped`         | `IRResultLinkTapInfo`   | `Boolean` | A link or product tap on a result card, before IRKit opens it. `true`: you handled it. See [Link and Product Taps](../integration/result-handling.md#link-and-product-taps) |
| `onImageNotRecognized`       | `Bitmap`                | —         | A captured image matched nothing |
| `onImageTapForFullDetails`   | `ImageModel`            | —         | The user tapped the image on an expanded result card, or tapped an Art card (Art cards do not expand in Live+); convert with `toShared()`. When the callback is `null` (the default), those taps do nothing |
| `onFrameQualityChanged`      | `IRFrameQuality`        | —         | Live frame quality changed by 5 or more. See [Frame Quality](../integration/camera-controls.md#frame-quality) |
| `onCameraError`              | `IRCameraError`         | —         | The camera cannot run. See [Camera Errors](../integration/camera-controls.md#camera-errors) |
| `onBackButtonTapped`         | —                       | —         | The back button or the system back gesture |
| `onImageCaptured`            | `Bitmap`                | —         | A photo was captured with the shutter |
| `onSelectImage`              | —                       | —         | The capture bar's gallery button, when you replace the built-in picker. Never called today: the Live+ lens shows no gallery button |
| `onTorchToggle`              | `Boolean`               | —         | The torch button was switched on or off. Never called today: the Live+ lens shows no torch button |
| `onSnapshotSearchingChanged` | `Boolean`               | —         | A capture started or finished searching |

## Tap2Scan Callbacks

For the no-camera overlay, see [`Tap2ScanLens`](../tap2scan/tap2scanlens-api.md) (`setOnImageRecognized` delivers [`ImageModelShared`](../models/imagemodel-shared.md); `setOnResultLinkTapped` the same `IRResultLinkTapInfo`).
