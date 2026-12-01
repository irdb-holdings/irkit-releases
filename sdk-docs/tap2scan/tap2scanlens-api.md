---
title: "Tap2ScanLens API"
description: "The Tap2ScanLens view's API"
order: 11
---

Package: `com.irdb.tap2scan`. Attach `Tap2ScanLens` as a MATCH_PARENT sibling above the host video player after [`Tap2Scan.initialize`](initialize-and-layout.md).

## Recommended Capture & Results

| API                    | Signature                                                                    | Description                                                                                                                                               |
| ---------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `setHostOwnedCapture`  | `(mediaUri: String, positionMs: () -> Long, onBeforeCapture: (() -> Unit)?)` | Preferred. Pass the URI and playhead; the library captures the image and identifies it. Guide: [Host-owned capture](capture-modes.md#host-owned-capture). |
| `setOnImageRecognized` | `(listener: ((ImageModelShared) -> Unit)?)`                                  | Main-thread callback after a successful match with the [`ImageModelShared`](../models/imagemodel-shared.md). Clear with `null` when leaving the screen if the lambda captures an Activity. |
| `setOnNoMatch`         | `(listener: (() -> Unit)?)`                                                  | Main-thread callback when recognition finishes with no match. Typical: restore player chrome.                                                             |
| `setOnCardsDismissed`  | `(listener: (() -> Unit)?)`                                                  | Main-thread callback when match cards close (user dismiss, system back, or microsite handoff).                                                            |

## Scan Control

| API                    | Signature                      | Description                                                                                               |
| ---------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `setScanButtonVisible` | `(visible: Boolean)`           | Show or hide the built-in pill. Default `true`. When hidden, long-press (~0.5s) on the media still scans. |
| `setButtonStyle`       | `(style: Tap2ScanButtonStyle)` | Full visual / layout override for the scan pill.                                                          |
| `setScanButtonPadding` | `(topDp: Float, endDp: Float)` | Java-friendly top/end outer padding. Top is measured from below the status bar when it is visible.        |
| `triggerScan`          | `()`                           | Same path as tapping the scan pill (also used by long-press).                                             |
| `recognizeImage`       | `(jpeg: ByteArray)`            | Run recognition on host-supplied JPEG bytes without capturing.                                            |
| `dismissActiveCards`   | `(): Boolean`                  | `true` if a card stack was dismissed; `false` if nothing was showing.                                     |

## Optional Host Hooks

These are additive — `setOnImageRecognized` / `setOnNoMatch` still fire.

| API                               | Signature                                         | When it fires                                                                                                                   |
| --------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `setOnScanStarted`                | `(listener: (() -> Unit)?)`                       | After a frame is captured, before recognition runs. Do not pause playback here — leave the video playing during the scan.       |
| `setOnScanFinished`               | `(listener: ((Boolean) -> Unit)?)`                | Recognition complete — `true` match, `false` no match / error                                                                   |
| `setOnWillPresentExternalContent` | `(listener: (() -> Unit)?)`                       | Right before a link hands off to an external app/browser — pause your player here                                               |
| `setOnDidDismissExternalContent`  | `(listener: (() -> Unit)?)`                       | On the host Activity’s next resume after the above — resume your player here                                                    |
| `setOnResultLinkTapped`           | `(listener: ((IRResultLinkTapInfo) -> Boolean)?)` | Before a result-card link or product navigates. Return `true` to handle the destination yourself; `false` / `null` lets Tap2Scan navigate. See [Link taps](#link-taps). |
| `setOnActiveChanged`              | `(listener: ((Boolean) -> Unit)?)`                | Optional two-way experience flag: `true` while capture / scan / result is live                                                  |
| `isActive`                        | `Boolean`                                         | Read-only snapshot of that flag                                                                                                 |
| `setActive`                       | `(active: Boolean)`                               | `true` starts a scan (same as `triggerScan`); `false` cancels / dismisses                                                       |

## Lens and Presentation

| API                       | Signature                                         | Description                                                                                                                                                                       |
| ------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `setSubscriptionKey`      | `(key: String?)`                                  | The lens to scan this content against; switched at the start of each scan. `null` (default) scans against the active key. See [A lens per piece of content](initialize-and-layout.md#a-lens-per-piece-of-content). |
| `setPanelPresentation`    | `(presentation: Tap2ScanPanelPresentation)`       | Landscape result panel: `OVERLAY` (default, over the video behind a scrim) or `SLIDE_OVER` (slides in beside it, no scrim). Takes effect on the next match. See [Slide-Over](initialize-and-layout.md#landscape-results-beside-the-video-slide-over). |
| `setOnPanelInsetChanged`  | `(listener: ((Int) -> Unit)?)`                    | `SLIDE_OVER` only: the panel's visible width in px from this view's end edge, on the main thread, on every frame it moves; `0` once it is gone.                                   |

## Link Taps

`setOnResultLinkTapped` (and `Tap2ScanOverlay(onResultLinkTapped = …)`) receives a `com.irdb.irkitui.IRResultLinkTapInfo`, the same type [`IRKitLens`](../components/irkitlens-overview.md) hands to its `onResultLinkTapped`. Tap2Scan records the tap before calling you; return `true` to skip its navigation (the tap is still recorded), `false` to let it open the link.

| Field                  | Type      | Description                                                                                                                                                                  |
| ---------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `url`                  | `String`  | The URL to open. On an http(s) site other than ircode.tv it already carries the scan's attribution (`irclid`, `irsid`); open this one so a later conversion joins the scan. |
| `urlString`            | `String`  | The raw link from the IRCODE, before attribution (may omit the scheme)                                                                                                       |
| `clickID`              | `String?` | The click ID `url` carries as `irclid`. `null` for an ircode.tv microsite or a link that is not a web link                                                                   |
| `title`                | `String?` | Title of the link or product                                                                                                                                                 |
| `icon`                 | `String?` | Icon name of the link                                                                                                                                                        |
| `openInNewWindow`      | `Boolean` | The link is marked to open in the external browser                                                                                                                           |
| `privateDetails`       | `Boolean` | The link is marked as private details                                                                                                                                        |
| `kind`                 | `IRResultLinkTapInfo.Kind`   | `LINK`, `SCAN_TO_SITE` or `PRODUCT`                                                                                                                       |
| `source`               | `IRResultLinkTapInfo.Source` | `LINK_CHIP`, `CALL_TO_ACTION_BUTTON`, `COLLAPSED_CARD_TAP`, `PRODUCT_BUTTON` or `SIMILAR_PRODUCT`                                                         |
| `imageID`              | `String?` | The recognized image's ID                                                                                                                                                    |
| `imagePreviewTitle`    | `String?` | Preview title of the recognized image                                                                                                                                        |
| `imagePreviewSubtitle` | `String?` | Preview subtitle of the recognized image                                                                                                                                     |

A tap on a row of the result card's **Similar models** list (products that look almost the same as the scanned one, shown for retail product IRCODEs) arrives with `kind == PRODUCT`, `source == SIMILAR_PRODUCT` and `openInNewWindow == true`; unhandled, it opens in the external browser. If you `when` over `Source` as an expression, include `SIMILAR_PRODUCT` (or `else`).

```kotlin
tap2ScanLens.setOnResultLinkTapped { info ->
    if (info.kind == IRResultLinkTapInfo.Kind.PRODUCT) {
        openInMyStore(info.url)
        true            // handled: Tap2Scan does not open it
    } else {
        false           // Tap2Scan opens info.url
    }
}
```

## Advanced (Secondary)

| API                | Description                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `setFrameProvider` | Advanced custom JPEG supplier. Prefer [`setHostOwnedCapture`](capture-modes.md#host-owned-capture). Pass `null` to restore default capture. |
| `setCaptureTarget` | Optional override when auto-discovery cannot find the media surface. Most hosts never need this.                                            |
| `setHostWindow`    | Optional override for the host Activity window. Resolved from the hosting Activity when unset. Most hosts never need this.                  |

## Tap2ScanOverlay

Optional Compose sibling with the same recognition path. Long-press-to-scan is on **`Tap2ScanLens`**, not the overlay.

```kotlin
@Composable
fun Tap2ScanOverlay(
    captureTarget: () -> View?,
    window: Window? = null,
    buttonStyle: Tap2ScanButtonStyle = Tap2ScanButtonStyle.DEFAULT,
    showScanButton: Boolean = true,
    modifier: Modifier = Modifier,
    onImageRecognized: ((ImageModelShared) -> Unit)? = null,
    frameProvider: (suspend () -> ByteArray)? = null,
    onNoMatch: (() -> Unit)? = null,
    onCardsDismissed: (() -> Unit)? = null,
    onScanStarted: (() -> Unit)? = null,
    onScanFinished: ((Boolean) -> Unit)? = null,
    onWillPresentExternalContent: (() -> Unit)? = null,
    onDidDismissExternalContent: (() -> Unit)? = null,
    onResultLinkTapped: ((IRResultLinkTapInfo) -> Boolean)? = null,
    onActiveChanged: ((Boolean) -> Unit)? = null,
    subscriptionKey: String? = null,
)
```
