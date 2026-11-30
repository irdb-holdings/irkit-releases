---
title: "Extensions"
description: "IRKit's additions to SwiftUI's View and Foundation's Notification.Name"
---

## View

### irCreditsSheet(isPresented:additionalAttributions:)

Presents [`IRCreditsView`](ircreditsview.md) as a sheet with a close button.

```swift
@MainActor func irCreditsSheet(isPresented: Binding<Bool>, additionalAttributions: [IRAttribution] = []) -> some View

```

**Parameters**

- `isPresented`: Whether the sheet is showing. IRKit sets it to `false` when the user closes the sheet.
- `additionalAttributions`: Components your app ships next to IRKit, listed after IRKit’s own.

#### Discussion

```swift
Button("Credits") { showCredits = true }
    .irCreditsSheet(isPresented: $showCredits)
```

### irTapToScan(isActive:subscriptionKey:captureFrame:onResultLinkTapped:onWillPresentExternalContent:onDidDismissExternalContent:onScanStarted:onScanFinished:onIRCodeRecognized:scanButton:scansOnLongPress:)

Overlays the tap-to-scan experience on top of this view (typically a video player). See [`init(isActive:subscriptionKey:captureFrame:onResultLinkTapped:onWillPresentExternalContent:onDidDismissExternalContent:onScanStarted:onScanFinished:onIRCodeRecognized:scanButton:scansOnLongPress:)`](irtaptoscanview.md#initisactivesubscriptionkeycaptureframeonresultlinktappedonwillpresentexternalcontentondiddismissexternalcontentonscanstartedonscanfinishedonircoderecognizedscanbuttonscansonlongpress) for parameter semantics.

```swift
@MainActor func irTapToScan(isActive: Binding<Bool>, subscriptionKey: String? = nil, captureFrame: @escaping () -> UIImage?, onResultLinkTapped: ((IRResultLinkTapInfo) -> Bool)? = nil, onWillPresentExternalContent: (() -> Void)? = nil, onDidDismissExternalContent: (() -> Void)? = nil, onScanStarted: (() -> Void)? = nil, onScanFinished: ((Bool) -> Void)? = nil, onIRCodeRecognized: ((ImageModel) -> Void)? = nil, scanButton: IRTapToScanButtonStyle? = nil, scansOnLongPress: Bool = false) -> some View

```

### irTapToScan(isActive:subscriptionKey:mediaURL:playbackPosition:fallbackFrame:onResultLinkTapped:onWillPresentExternalContent:onDidDismissExternalContent:onScanStarted:onScanFinished:onIRCodeRecognized:scanButton:scansOnLongPress:)

Overlays the tap-to-scan experience on top of this view (typically a video player) and lets IRKit decode the frames itself from the media the player is playing (host-owned capture). See [`init(isActive:subscriptionKey:mediaURL:playbackPosition:fallbackFrame:onResultLinkTapped:onWillPresentExternalContent:onDidDismissExternalContent:onScanStarted:onScanFinished:onIRCodeRecognized:scanButton:scansOnLongPress:)`](irtaptoscanview.md#initisactivesubscriptionkeymediaurlplaybackpositionfallbackframeonresultlinktappedonwillpresentexternalcontentondiddismissexternalcontentonscanstartedonscanfinishedonircoderecognizedscanbuttonscansonlongpress) for parameter semantics.

```swift
@MainActor func irTapToScan(isActive: Binding<Bool>, subscriptionKey: String? = nil, mediaURL: URL, playbackPosition: @escaping () -> TimeInterval, fallbackFrame: (() -> UIImage?)? = nil, onResultLinkTapped: ((IRResultLinkTapInfo) -> Bool)? = nil, onWillPresentExternalContent: (() -> Void)? = nil, onDidDismissExternalContent: (() -> Void)? = nil, onScanStarted: (() -> Void)? = nil, onScanFinished: ((Bool) -> Void)? = nil, onIRCodeRecognized: ((ImageModel) -> Void)? = nil, scanButton: IRTapToScanButtonStyle? = nil, scansOnLongPress: Bool = false) -> some View

```

## NSNotification.Name

### irkitOfflineEngineStatusChanged

Posted whenever [`offlineEngineStatus`](irvision.md#offlineenginestatus) changes.

```swift
static let irkitOfflineEngineStatusChanged: Notification.Name
```

### irkitOfflineSyncStateChanged

Posted whenever the observable offline sync state changes — [`isSyncingOfflineCatalog`](irvision.md#issyncingofflinecatalog), [`lastOfflineSyncDate`](irvision.md#lastofflinesyncdate), or [`lastOfflineSyncStats`](irvision.md#lastofflinesyncstats).

```swift
static let irkitOfflineSyncStateChanged: Notification.Name
```
