---
title: "Initialize and Layout"
description: "Start Tap2Scan and lay its lens over your player"
order: 9
---

Initialize [`Tap2Scan`](overview.md) with an [`IRKitConfiguration`](../getting-started/initialize.md) (your subscription key and company identifier), then overlay [`Tap2ScanLens`](tap2scanlens-api.md) on top of your media player. For the full Activity host pattern (minimal setup and use), see [IRKitTap2ScanActivity](../integration/irkittap2scan-activity.md).

> **Caution:** **Call `Tap2Scan.initialize` before constructing `Tap2ScanLens`.** The subscription key and the company identifier (`analyticsCompany`) are required and must be non-blank. If [`IRKit`](../reference/irkit-api.md) is not already initialized, Tap2Scan initializes it with the same configuration.

## Tap2Scan.initialize

| API                                                     | Description                                                                                                                                                                                                                                                         |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Tap2Scan.initialize(context, configuration)`           | Required. `configuration` is the same [`IRKitConfiguration`](../getting-started/initialize.md) you would pass to `IRKit.initialize`. Retains the application context. Throws `IllegalArgumentException` when the subscription key is blank, or when `analyticsCompany` is blank and IRKit is not initialized yet. |
| `Tap2Scan.isInitialized`                                | Whether initialize already succeeded                                                                                                                                                                                                                                |
| `Tap2Scan.libraryVersion`                               | Optional: library version string for display or support                                                                                                                                                                                                             |

Called again with a different subscription key, `Tap2Scan.initialize` switches the active lens to that key; every other field keeps the values of the first initialize. To give each piece of content its own lens, prefer [a per-content subscription key](#a-lens-per-piece-of-content), which switches at the start of each scan.

## Recommended Sample

```kotlin
Tap2Scan.initialize(
    context,
    IRKitConfiguration(
        subscriptionKey = subscriptionKey,   // from IRKit
        analyticsCompany = "your-company",   // the company identifier IRKit gives you
    ),
)

// After PlayerView (or other media View) is on screen:
tap2ScanLens.setHostOwnedCapture(
    mediaUri = streamUrl,
    positionMs = { player.currentPosition },
    onBeforeCapture = { hidePlayerChrome() },
)
tap2ScanLens.setOnNoMatch { restorePlayerChrome() }
tap2ScanLens.setOnCardsDismissed { restorePlayerChrome() }
tap2ScanLens.setOnImageRecognized { shared: ImageModelShared ->
    // imageID, previewTitle, products, …
}
```

Types used above: [`IRKitConfiguration`](../getting-started/initialize.md), [`Tap2ScanLens`](tap2scanlens-api.md), [`ImageModelShared`](../models/imagemodel-shared.md).

Java:

```java
Tap2Scan.INSTANCE.initialize(
    getApplicationContext(),
    new IRKitConfiguration(subscriptionKey, "your-company"));
```

## A Lens per Piece of Content

A catalog app can scan each title against its own lens. Pass that title's subscription key to the lens on the player screen:

```kotlin
tap2ScanLens.setSubscriptionKey(titleSubscriptionKey)   // null scans against the active key
```

`Tap2ScanOverlay(subscriptionKey = …)` takes the same value. Setting the key switches nothing by itself: at the start of each scan, once the image is captured, Tap2Scan makes that key the active one for the whole app, loads its lens and then recognizes. The environment and `analyticsCompany` stay as initialized, and each scan is reported under its own key. Other Tap2Scan views, and an `IRKitLens` opened later, use the active key until another scan switches it. `IRKit.getInstance().getConfiguration().subscriptionKey` reports the active key.

## Layout

Put your media view on screen, then add `Tap2ScanLens` as a MATCH_PARENT sibling on top. The overlay is transparent. Idle regions do not consume touches, so player controls keep working.

- When the host window is edge-to-edge, apply navigation-bar insets to **the overlay**, not the player — keep video full-bleed.
- The SCAN pill still offsets for the status bar internally.
- A ~0.5s long-press on the media view triggers the same scan path as the pill. Quick taps do not scan.

## Landscape Results Beside the Video (Slide-Over)

In landscape, a match opens in a panel on the right. By default (`Tap2ScanPanelPresentation.OVERLAY`) the panel covers that side of the video behind a dimming scrim. With `SLIDE_OVER`, the panel slides in with no scrim, and Tap2Scan reports its visible width so you can narrow the video to the space that is left:

```kotlin
tap2ScanLens.setPanelPresentation(Tap2ScanPanelPresentation.SLIDE_OVER)
tap2ScanLens.setOnPanelInsetChanged { widthPx ->
    playerView.updatePadding(right = widthPx)   // or resize the video by widthPx
}
```

The callback runs on the main thread on every frame the panel moves (sliding in, a swipe to dismiss, sliding out) and with `0` once it is gone, so the video follows the panel without matching its animation. Tapping outside the panel still dismisses it. The setting takes effect on the next match and only applies in landscape: in portrait the result is the bottom sheet either way, so you can leave it set across rotations. Pass `null` to `setOnPanelInsetChanged` when leaving the screen.

## Optional Compose Overlay

`Tap2ScanOverlay` is an optional Compose sibling with the same recognition path. Long-press-to-scan is on **`Tap2ScanLens`**, not the overlay. Prefer the View API for traditional hosts.

## Next

- [IRKitTap2ScanActivity](../integration/irkittap2scan-activity.md) — minimal setup and use
- [Capture modes — host-owned capture](capture-modes.md#host-owned-capture) (recommended)
- [Scan pill appearance](button-style.md)
