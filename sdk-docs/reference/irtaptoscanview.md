---
title: "IRTapToScanView"
description: "A reusable, orientation-aware “tap to scan” overlay that a host app places above its own video player"
---

A reusable, orientation-aware “tap to scan” overlay that a host app places above its own video player.

```swift
@MainActor struct IRTapToScanView
```

## Overview

The host owns the player. It starts a scan by flipping `isActive` to `true` from its own trigger (e.g. a “Shop this scene” button), or lets the view draw a built-in “SCAN WITH IRCODE” button (`scanButton`) and start a scan on a long press over the video (`scansOnLongPress`); both are off by default. The SDK then:

1. runs the scanning animation over the host’s still-playing video,
2. performs recognition as a burst, taking a frame at each moment of [`tapToScan`](irburstschedule.md#taptoscan) until one attempt matches,
3. presents the orientation-adaptive result takeover (cards / embedded web / Safari) on a match, or a brief “no IRCODE found” hint otherwise,
4. flips `isActive` back to `false` when finished.

While idle the view is fully transparent and ignores hit-testing (apart from the built-in button, when shown), so it can live permanently in a `ZStack` above the player (or be applied with the `irTapToScan(...)` modifier).

The frames come from one of two places:

- **The host’s frame closure** (`captureFrame:`): the host returns the player’s current frame, for example from an `AVPlayerItemVideoOutput`.
- **Host-owned capture** (`mediaURL:playbackPosition:`): the host passes the URL it is playing and its playback position, and IRKit decodes the frame at that position itself with `AVAssetImageGenerator`. The host needs no frame grabbing code; for live streams it can still pass `fallbackFrame`.

All recognition, link routing and analytics (session, scan, view, link, product) are handled by the SDK and reuse the same result cards as the live lens.

## Initializers

### init(isActive:subscriptionKey:captureFrame:onResultLinkTapped:onWillPresentExternalContent:onDidDismissExternalContent:onScanStarted:onScanFinished:onIRCodeRecognized:scanButton:scansOnLongPress:)

Creates a tap-to-scan overlay.

```swift
@MainActor init(isActive: Binding<Bool>, subscriptionKey: String? = nil, captureFrame: @escaping () -> UIImage?, onResultLinkTapped: ((IRResultLinkTapInfo) -> Bool)? = nil, onWillPresentExternalContent: (() -> Void)? = nil, onDidDismissExternalContent: (() -> Void)? = nil, onScanStarted: (() -> Void)? = nil, onScanFinished: ((Bool) -> Void)? = nil, onIRCodeRecognized: ((ImageModel) -> Void)? = nil, scanButton: IRTapToScanButtonStyle? = nil, scansOnLongPress: Bool = false)
```

**Parameters**

- `isActive`: Set to `true` by the host to start a scan; the SDK sets it back to `false` when the experience finishes.
- `subscriptionKey`: Optional lens/subscription key to activate for this scan (per-content lenses). When `nil`, the host’s current IRVision configuration is used.
- `captureFrame`: Returns the player frame to scan, as it is at the moment of the call. Called several times per scan — once per attempt of [`tapToScan`](irburstschedule.md#taptoscan) — so that a burst samples the scene as it moves rather than querying one frame repeatedly. Return `nil` from the first call (and a short retry window) to abort the scan; `nil` from a later call just skips that attempt.
- `onResultLinkTapped`: Optional host interception of result-card links. Returning `true` skips the SDK’s default navigation.
- `onWillPresentExternalContent`: Called before external web content is shown (host should pause its player).
- `onDidDismissExternalContent`: Called after external web content is dismissed (host should resume its player).
- `onScanStarted`: Called when a scan begins (host may pause its player).
- `onScanFinished`: Called when recognition completes; the `Bool` is `true` on a match.
- `onIRCodeRecognized`: Called on the main thread with the matched [`ImageModel`](imagemodel.md) when a scan finds an IRCODE, once per scan, just before `onScanFinished(true)`. The result cards are shown either way; use `onResultLinkTapped` to take over their links. Not called on a miss or a cancelled scan.
- `scanButton`: Draws a built-in scan button over the view in this style while no scan is running; tapping it sets `isActive` to `true`. During a scan its cancel button takes the same spot. `nil` (the default) draws none, for hosts that provide their own trigger. Use [`default`](irtaptoscanbuttonstyle.md#default) for the stock IRCODE button.
- `scansOnLongPress`: When `true`, holding a finger on the view’s area for half a second while no scan is running sets `isActive` to `true`. Taps and other gestures still reach the host’s player and controls, a press on a UIKit control does not count, and neither does one on a sheet presented over the player. A press held on a SwiftUI control drawn over the video does count, so leave this off if the host’s own controls use long presses. Works with or without `scanButton`. Default `false`.

### init(isActive:subscriptionKey:mediaURL:playbackPosition:fallbackFrame:onResultLinkTapped:onWillPresentExternalContent:onDidDismissExternalContent:onScanStarted:onScanFinished:onIRCodeRecognized:scanButton:scansOnLongPress:)

Creates a tap-to-scan overlay that captures its frames itself, from the media the host is playing (host-owned capture).

```swift
@MainActor init(isActive: Binding<Bool>, subscriptionKey: String? = nil, mediaURL: URL, playbackPosition: @escaping () -> TimeInterval, fallbackFrame: (() -> UIImage?)? = nil, onResultLinkTapped: ((IRResultLinkTapInfo) -> Bool)? = nil, onWillPresentExternalContent: (() -> Void)? = nil, onDidDismissExternalContent: (() -> Void)? = nil, onScanStarted: (() -> Void)? = nil, onScanFinished: ((Bool) -> Void)? = nil, onIRCodeRecognized: ((ImageModel) -> Void)? = nil, scanButton: IRTapToScanButtonStyle? = nil, scansOnLongPress: Bool = false)
```

**Parameters**

- `isActive`: Set to `true` by the host to start a scan; the SDK sets it back to `false` when the experience finishes.
- `subscriptionKey`: Optional lens/subscription key to activate for this scan (per-content lenses). When `nil`, the host’s current IRVision configuration is used.
- `mediaURL`: The URL the host’s player is playing. It must be the same media as on screen, or the scan looks at the wrong pictures.
- `playbackPosition`: The player’s current position in seconds, such as `player.currentTime().seconds`. Called on the main thread at the start of every attempt.
- `fallbackFrame`: Returns the player’s current frame when the frame at the position cannot be decoded from `mediaURL` (live HLS, a position past the end, or a decode that takes longer than three seconds); `nil` from it skips that attempt. When `nil` (the default), such an attempt is skipped.
- `onResultLinkTapped`: Optional host interception of result-card links. Returning `true` skips the SDK’s default navigation.
- `onWillPresentExternalContent`: Called before external web content is shown (host should pause its player).
- `onDidDismissExternalContent`: Called after external web content is dismissed (host should resume its player).
- `onScanStarted`: Called when a scan begins.
- `onScanFinished`: Called when recognition completes; the `Bool` is `true` on a match.
- `onIRCodeRecognized`: Called on the main thread with the matched [`ImageModel`](imagemodel.md) when a scan finds an IRCODE, once per scan, just before `onScanFinished(true)`.
- `scanButton`: Draws a built-in scan button in this style while no scan is running. `nil` (the default) draws none.
- `scansOnLongPress`: When `true`, a half-second press on the view starts a scan. Default `false`.

#### Discussion

For every attempt of [`tapToScan`](irburstschedule.md#taptoscan), IRKit reads `playbackPosition` and decodes the frame at that time from `mediaURL` with `AVAssetImageGenerator`, so the host’s player keeps playing and later attempts see later frames. The decoded frame is the video alone, without the host’s player controls or anything else drawn over it.

`AVAssetImageGenerator` decodes local files and progressive downloads (`.mp4`, `.mov`, `.m4v`, over `file:` or HTTP(S)). It cannot decode HTTP Live Streaming (`.m3u8`): for those, every attempt uses `fallbackFrame`, so a host that also plays live streams passes one, typically the same closure it would give `captureFrame` on the other initializer. The scanning animation and its cancel button show as soon as the scan is requested, while the first frame decodes. An attempt that gets no frame within three seconds (loading the media included) uses `fallbackFrame` or is skipped, and without a frame for the first attempt within three seconds the scan is abandoned and `isActive` goes back to `false`. IRKit loads the media once and keeps it for the next scans: if the first scan of a slow remote file gives up, the load goes on and a later scan uses it, and a load that fails (a network error) is tried again by the next attempt.

```swift
IRTapToScanView(
    isActive: $isScanning,
    mediaURL: videoURL,
    playbackPosition: { player.currentTime().seconds }
)
```

The callbacks, `scanButton` and `scansOnLongPress` behave exactly as on [`init(isActive:subscriptionKey:captureFrame:onResultLinkTapped:onWillPresentExternalContent:onDidDismissExternalContent:onScanStarted:onScanFinished:onIRCodeRecognized:scanButton:scansOnLongPress:)`](irtaptoscanview.md#initisactivesubscriptionkeycaptureframeonresultlinktappedonwillpresentexternalcontentondiddismissexternalcontentonscanstartedonscanfinishedonircoderecognizedscanbuttonscansonlongpress).
