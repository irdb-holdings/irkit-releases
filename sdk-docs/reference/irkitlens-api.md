---
title: "IRKitLens API"
description: "The IRKitLens composable's API"
order: 12
---

Package: `com.irdb.irkitui`. Full parameter tables: [Parameters](../components/irkitlens-parameters.md). Hosting: [`IRKitLens`](../components/irkitlens-overview.md).

## Signature

```kotlin
@Composable
fun IRKitLens(
    irEngine: IREngine,
    modifier: Modifier = Modifier,
    useFitScaleType: Boolean = false,
    onImageCaptured: ((Bitmap) -> Unit)? = null,
    onSelectImage: (() -> Unit)? = null,
    onTorchToggle: ((Boolean) -> Unit)? = null,
    showGuidingRectangle: Boolean = true,
    topContentPadding: Dp = 4.dp,
    onIRCodeRecognized: ((ImageModelShared) -> Boolean)? = null,
    onImageNotRecognized: ((Bitmap) -> Unit)? = null,
    onResultLinkTapped: ((IRResultLinkTapInfo) -> Boolean)? = null,
    onImageTapForFullDetails: ((ImageModel) -> Unit)? = null,
    bottomContentPadding: Dp = 0.dp,
    onSnapshotSearchingChanged: ((Boolean) -> Unit)? = null,
    enableCameraRoll: Boolean = true,
    expandedCloseButtonPlacement: ExpandedCloseButtonPlacement = ExpandedCloseButtonPlacement.bottomCenter,
    skipNotificationCards: Boolean = false,
    suppressNotFoundDialog: Boolean = false,
    allowLandscape: Boolean = false,
    backButtonStyle: IRCameraBackButtonStyle = IRCameraBackButtonStyle.none,
    onBackButtonTapped: (() -> Unit)? = null,
    gazeBoundingMode: Boolean? = null,
    onFrameQualityChanged: ((IRFrameQuality) -> Unit)? = null,
    onCameraError: ((IRCameraError) -> Unit)? = null,
    showCaptureButton: Boolean? = null,
    snapshotCapture: IRSnapshotCapturePolicy = IRSnapshotCapturePolicy.fromLens,
    autoLaunchScanToSite: IRAutoLaunchScanToSitePolicy = IRAutoLaunchScanToSitePolicy.fromLens,
    previewCard: (@Composable (ImageModelShared) -> Unit)? = null,
    detailCard: (@Composable (ImageModelShared) -> Unit)? = null,
    pausesLiveScanning: Boolean = false,
)
```

Pass parameters by name: new optional parameters may be added in any position.

> **Note:** `enableCameraRoll`, `onSelectImage` and `onTorchToggle` have no effect today: the Live+ lens shows no gallery or torch button. See [Known Issues](../CHANGELOG.md#known-issues).

## Related Types

- [`IREngine`](irkit-api.md#irengine): required engine
- [`ImageModelShared`](../models/imagemodel-shared.md): the match
- `IRResultLinkTapInfo` (`com.irdb.irkitui`): a link or product tap; see [Link Taps](../tap2scan/tap2scanlens-api.md#link-taps)
- `IRFrameQuality`, `IRQualityHint`, `IRCameraError` (`com.irdb.irkit`): see [Camera Controls and Feedback](../integration/camera-controls.md)
- `IRSnapshotCapturePolicy`, `IRAutoLaunchScanToSitePolicy`, `IRCameraBackButtonStyle`, `ExpandedCloseButtonPlacement` (`com.irdb.irkitui.configuration`)
- `ImageModel`: the opaque match type of `onImageTapForFullDetails`; convert with `toShared()`
- [`ProductLinkShared`](../models/product-model.md#on-a-match--productlinkshared): products on a match
