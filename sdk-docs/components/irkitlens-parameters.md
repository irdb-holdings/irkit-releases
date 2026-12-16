---
title: "IRKitLens Parameters"
description: "Every parameter IRKitLens accepts"
order: 8
---

Client-facing parameters for [`com.irdb.irkitui.IRKitLens`](irkitlens-overview.md). Every parameter but `irEngine` is optional. The iOS column names the `IRCameraView` modifier with the same behavior; "Android only" marks options iOS does not have.

## Required

| Parameter  | Type       | Description                                                                         |
| ---------- | ---------- | ----------------------------------------------------------------------------------- |
| `irEngine` | `IREngine` | Recognition engine: `IREngine(context)`, created after [`IRKit.initialize`](../getting-started/initialize.md) |

## Layout & Preview

| Parameter              | Type       | Default    | Description                                                  |
| ---------------------- | ---------- | ---------- | ------------------------------------------------------------ |
| `modifier`             | `Modifier` | `Modifier` | Size and placement; sample uses `fillMaxSize()`              |
| `useFitScaleType`      | `Boolean`  | `false`    | `false` = FILL preview, `true` = FIT                         |
| `topContentPadding`    | `Dp`       | `4.dp`     | Space from the top of the screen to the lens's top bar. The lens adds no status-bar inset; use `52.dp` for edge-to-edge under the status bar |
| `bottomContentPadding` | `Dp`       | `0.dp`     | Bottom inset when your Activity has its own bottom UI        |
| `allowLandscape`       | `Boolean`  | `false`    | Follow the device into landscape, where results open in a side panel. The Activity must declare `android:configChanges="orientation\|screenSize"`. Your lens configuration can also allow it. Android only |

## Scanning and Capture

| Parameter              | Type                           | Default    | Description |
| ---------------------- | ------------------------------ | ---------- | ----------- |
| `showGuidingRectangle` | `Boolean`                      | `true`     | Show the scan guide rectangle. iOS `showGuidingRectangle` |
| `showCaptureButton`    | `Boolean?`                     | `null`     | `true` always shows the capture (shutter) button, `false` never; `null` follows `snapshotCapture`. iOS `showCaptureButton` |
| `snapshotCapture`      | `IRSnapshotCapturePolicy`      | `fromLens` | `fromLens` (your lens configuration decides; off unless it says so), `enabled` or `disabled`. A capture searches one photo, shows the result and returns to live scanning. iOS `snapshotCapture` |
| `autoLaunchScanToSite` | `IRAutoLaunchScanToSitePolicy` | `fromLens` | Whether a live match with a scan-to-site link opens the site at once instead of its result card: `fromLens`, `enabled` or `disabled`. A capture's on-scan link that opens in a new window, or is not a web address, opens whatever this says; see [Pages IRKit Opens on Its Own](../integration/result-handling.md#pages-irkit-opens-on-its-own). iOS `autoLaunchScanToSite` |
| `enableCameraRoll`     | `Boolean`                      | `true`     | The gallery (photo album) button of the capture bar. The Live+ lens shows no capture bar, so today this has no visible effect, as on iOS; to search a photo the user picks, call [`IRKit.identifyImage`](../integration/headless-recognition.md). iOS `enableCameraRoll` |
| `gazeBoundingMode`     | `Boolean?`                     | `null`     | Turn [Gaze Bounding Mode](../integration/camera-controls.md#gaze-bounding-mode) on or off while this lens is shown; `null` leaves it as it is. iOS `gazeBoundingMode` |
| `backButtonStyle`      | `IRCameraBackButtonStyle`      | `none`     | `arrow`, `close` or `none`: a round button at the top left. iOS `backButtonStyle` (iOS default `arrow`) |
| `skipNotificationCards`  | `Boolean`                    | `false`    | Show no in-lens result cards. Android only |
| `suppressNotFoundDialog` | `Boolean`                    | `false`    | A capture with no match shows no "No match found" message; the lens returns to live scanning. Android only |
| `expandedCloseButtonPlacement` | `ExpandedCloseButtonPlacement` | `bottomCenter` | Where the close (X) button sits on the expanded result card: `bottomCenter` (below the card, as on iOS) or `topRight`. Android only |

The policy and style types are in `com.irdb.irkitui.configuration`.

## Results

| Parameter            | Type                                            | Default | Description |
| -------------------- | ----------------------------------------------- | ------- | ----------- |
| `onIRCodeRecognized` | `((ImageModelShared) -> Boolean)?`              | `null`  | A match, once its details load. Return `true` to hide IRKit's result UI for it. See [Result Handling](../integration/result-handling.md). iOS `onIRCodeRecognized` |
| `onResultLinkTapped` | `((IRResultLinkTapInfo) -> Boolean)?`           | `null`  | A link or product tap on a result card, or a page IRKit is about to open on its own, before IRKit opens it. Return `true` when you handled it. See [Pages IRKit Opens on Its Own](../integration/result-handling.md#pages-irkit-opens-on-its-own). iOS `onResultLinkTapped` |
| `pausesLiveScanning` | `Boolean`                                       | `false` | While `true`, Live+ stops recognizing and IRKit's own result card comes down; bind it to the UI you show after `onIRCodeRecognized` returns `true`. See [Pausing Live+ Behind Your Own UI](../integration/result-handling.md#pausing-live-behind-your-own-ui). iOS `pausesLiveScanning` |
| `onImageNotRecognized` | `((Bitmap) -> Unit)?`                         | `null`  | A captured image matched nothing |
| `onImageTapForFullDetails` | `((ImageModel) -> Unit)?`                   | `null`  | The user tapped the image on an expanded result card, or tapped an Art card (Art cards do not expand in Live+); convert with `toShared()`. When `null`, those taps do nothing |
| `previewCard`        | `(@Composable (ImageModelShared) -> Unit)?`     | `null`  | Your content for the collapsed result card. iOS `previewCard` |
| `detailCard`         | `(@Composable (ImageModelShared) -> Unit)?`     | `null`  | Your content for the expanded result card. iOS `detailCard` |

## Camera Callbacks

| Parameter                    | Type                              | Default | Description |
| ---------------------------- | --------------------------------- | ------- | ----------- |
| `onFrameQualityChanged`      | `((IRFrameQuality) -> Unit)?`     | `null`  | Live frame quality. See [Frame Quality](../integration/camera-controls.md#frame-quality). iOS `onFrameQualityChanged` |
| `onCameraError`              | `((IRCameraError) -> Unit)?`      | `null`  | The camera cannot run. See [Camera Errors](../integration/camera-controls.md#camera-errors). iOS `onCameraError` |
| `onBackButtonTapped`         | `(() -> Unit)?`                   | `null`  | Back button tapped (instead of a back event to your Activity). While set, the system back gesture calls it too. iOS `onBackButtonTapped` |
| `onImageCaptured`            | `((Bitmap) -> Unit)?`             | `null`  | A photo was captured with the shutter |
| `onSelectImage`              | `(() -> Unit)?`                   | `null`  | The capture bar's gallery button, to replace the built-in picker. The Live+ lens shows no gallery button, so today it is never called |
| `onTorchToggle`              | `((Boolean) -> Unit)?`            | `null`  | The torch button was switched on or off. The Live+ lens shows no torch button, so today it is never called |
| `onSnapshotSearchingChanged` | `((Boolean) -> Unit)?`            | `null`  | A capture started (`true`) or finished (`false`) searching, so you can hide your own chrome meanwhile |
