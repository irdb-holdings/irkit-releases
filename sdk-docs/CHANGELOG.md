# Changelog

Releases of the IRKit Android libraries, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [26.25.2] - 2026-12-22

An Android-only patch release. Move all four artifacts to `26.25.2` together. No source changes are needed.

### Changed

- The short-lived search key is saved in the app's cache directory, reused until it expires and renewed in the background, as in the iOS SDK. Before, the SDK requested one each time the lens opened. A search is sent only with such a key: until the first one arrives, a search waits up to 2 seconds for it.
- `irkit-library` and `analytics` now depend on `com.squareup.okhttp3:okhttp:4.12.0`, the version `irkit-ui` already brought in, so an app gets no new library.

### Fixed

- While the search key can't be obtained or is refused, the SDK waits 2 to 30 seconds between tries. Before, it tried again on every camera frame, about three times a second.
- A search refused because of its key is sent again once with a new key. Before, that search was lost.
- Requests and pictures try a server's IPv4 addresses before its IPv6 ones and give each address 3 seconds to connect, so recognition and pictures work on a Wi-Fi network that hands out IPv6 but doesn't route it.

## [26.25.1] - 2026-12-16

An Android-only patch release. Move all four artifacts to `26.25.1` together. No source changes are needed.

### Fixed

- Closing `IRKitLens`, or ending a Tap2Scan session, no longer waits for the network or the device's storage on the main thread. On a slow connection the app could freeze for several seconds as the lens closed, long enough to trigger an "app not responding" report. Analytics events are still recorded in order and sent in the background.

## [26.25.0] - 2026-12-16

This release fixes a security issue: every connection now checks the server's certificate. Apps can also pause Live+ scanning while they show their own UI, and pages the lens opens on its own now ask the app first. Move all four artifacts to `26.25.0` together. No source changes are needed.

### Added

- `IRKitLens(pausesLiveScanning: Boolean = false)`. While `true`, Live+ sends no frames for recognition and the lens's compressed result card is dismissed; the camera preview keeps running and capture-button captures are unaffected. A live match still in flight when the pause starts is dropped. `imageRecognitionObserver.lastSeenImageShared` keeps the last match through the pause. Set back to `false`, Live+ resumes and reports the IRCODE in view again. Bind it to the UI your app presents after `onIRCodeRecognized` returns `true`. Same name and behaviour as iOS `IRCameraView.pausesLiveScanning(_:)`.

### Changed

- Before `IRKitLens` opens a page outside the result card on a match, it calls `onIRCodeRecognized` and then `onResultLinkTapped`, with kind `SCAN_TO_SITE`, source `CALL_TO_ACTION_BUTTON`, and the decorated URL and its click ID. Returning `true` from either callback stops IRKit from opening the page; after `onResultLinkTapped` returns `true`, the app opens `info.url` itself and no card is shown. This applies to Live+ scan-to-site pages opened in a browser tab (with `autoLaunchScanToSite` on) and to capture-button matches. An app whose `onResultLinkTapped` returns `true` for every link now also receives these pages, and must open them itself.
- A capture-button match whose on-scan link opens in a new window, or is not a web address, opens that link whatever `autoLaunchScanToSite` says, and the expanded result card waits under the browser for the user's return. A capture-button match whose on-scan link has private details opens that page in the in-app browser instead of showing the result card. Both match iOS.

### Fixed

- `IRKit.fetchIRCode(imageId)` called from a coroutine on the main thread returned `null` instead of the IRCODE.

### Security

- Every connection the SDK makes now checks the server's certificate and hostname, in every build and environment. Before, the image upload sent for recognition accepted any certificate and any hostname, and so did the API calls in the `development` environment, so a device on the same network could read or change that traffic. If you inspect SDK traffic through a proxy such as Charles, trust the proxy's CA in your app's network security configuration; see [Troubleshooting](help/troubleshooting.md#inspecting-sdk-traffic-through-a-proxy).

## [26.24.0] - 2026-12-03

This release brings the Android SDK in line with iOS and breaks source compatibility. Read the [Migration Guide](help/migration-26-24-0.md) before upgrading.

**Version number:** IRKit Android now uses the same version number as IRKit iOS. `26.24.0` is the release after `2026.3.082020261126`, even though Gradle, Maven and other build tools order it as lower, so update the version by hand this once:

- Move all four artifacts (`irkit-library`, `irkit-ui`, `irkit-analytics`, `irkit-logging`) to `26.24.0` together. Gradle's conflict resolution picks `2026.3.082020261126` for any IRKit artifact that is still requested at 2026.3, directly or through another library.
- Dependabot and Renovate will not offer `26.24.0`, and may offer `2026.3.082020261126` as an upgrade. Ignore that update.
- Dynamic versions such as `2026.+` or `+` keep resolving to 2026.3. Pin `26.24.0`.

### Breaking

- The AARs need Kotlin 2.3 or newer and `compileSdk` 35 or newer: they are built with Kotlin 2.4.21 and depend on `kotlin-stdlib` 2.4.21. See [App Dependencies](getting-started/dependencies.md#kotlin-and-compose-compiler).
- `IRKit.initialize(context, IRKitConfiguration(…))` and `Tap2Scan.initialize(context, IRKitConfiguration(…))` replace the `(context, subscriptionKey)` forms, which are removed. The company identifier (`analyticsCompany`) is required; blank values throw `IllegalArgumentException`. `IREngine(context)` needs no `setConfiguration` call. `IRKitUI.initialize`, `IRKitUI.getBuildInfo(context)` and `IRKitBuildInfo.clientName` are removed. See [Initialize IRKit](getting-started/initialize.md).
- The compile-time client configurations (`ClientConfigBase`, `ClientConfig`, `LibraryClient`, `IrcodeConfig`, `KslConfig`, `LiveNationConfig`, `Tap2ScanConfig`, `ScanToSiteConfig`, `BuildConfig.LIBRARY_CLIENT`, `-PirkitClient`) are removed; their options are `IRKitConfiguration` values and `IRKitLens` parameters.
- `IRKitLens(onIRCodeRecognized: (ImageModelShared) -> Boolean)` replaces `onImageRecognized`; it fires in every mode, once per IRCODE per match cycle, and returning `true` hides IRKit's result UI for that match. `IRKitLens(onResultLinkTapped)` replaces `onProductClicked` (product taps arrive with `kind == PRODUCT`). `analyticsCompanyName` and `analyticsAppName` are removed.
- `Tap2ScanLinkTapInfo` is renamed `com.irdb.irkitui.IRResultLinkTapInfo` and shared with `IRKitLens`; `Tap2ScanLinkKind` / `Tap2ScanLinkSource` become `IRResultLinkTapInfo.Kind` / `Source`, `imageId` becomes `imageID`, and the factory functions are no longer public. `Source` has a new value, `SIMILAR_PRODUCT`.
- `IRKitLens(showModeSelector)`, the Live / Snapshot selector, `ModeSelectorView` and `CameraMode` are removed. The lens scans live; add a shutter with `showCaptureButton = true`. The Snapshot bottom bar, with its gallery and torch buttons, goes with it: to search a photo the user picks, call `IRKit.identifyImage(bitmap)`. See [Known Issues](#known-issues).
- `BurstSchedule(offsetsMs: List<Int>, deadline: Double)`, with the deadline in seconds, replaces `BurstSchedule(attemptOffsetsMs, deadlineMs)`.
- The public API is limited to what these docs describe. Theming, the UI composables, `BackendService` and the DTOs (`ProductInCampaignDto` and others), `IREngine`'s methods, `IRKit.processRawImage` / `getSimilarImages` / `getProducts`, `AnalyticsClient`, `IRKITLog` and the rest of `irkit-logging` are no longer public; `ImageModel` is an opaque type (use `ImageModelShared`). IRCODE-app features (creation, saving, accounts) are removed from `IRKit` and `IRKitLens`. The consumer ProGuard rules keep only what IRKit reaches by name. The [Migration Guide](help/migration-26-24-0.md#6-apis-that-are-no-longer-public) lists replacements.
- Offline recognition is off until the app turns it on with `IRKit.offlineEngineEnabled = true`; `prepopulateOfflineData` returns `NotAvailable` while it is off, and an aborted sync is `Failed`.
- Art-card matches are no result unless `IRKitConfiguration(showsArtCards = true)`.
- IRKit-UI string resources are prefixed `irkit_` (`close` → `irkit_close`, `ircode_not_found_title` → `irkit_ircode_not_found_title`, `lens_offline_*` → `irkit_lens_offline_*`); `irkit-library`'s `error_*` messages keep their names.

### Added

- [`IRKitConfiguration`](getting-started/initialize.md#irkitconfiguration): environment, base URL, debug logging, device ID, app source, app version, user agent, debug overlay, segmentation model, art cards, metadata languages and Tap2Scan haptics.
- [Headless recognition](integration/headless-recognition.md): `IRKit.identifyImage(bitmap, recordsScan)`, burst `identifyImage(schedule, framing, firstFrame, recordsScan) { captureFrame }` with `BurstSchedule.single`, and `IRKit.fetchIRCode(imageId)`, all returning `ImageModelShared`.
- [Custom result cards](integration/result-handling.md#custom-result-cards): `IRKitLens(previewCard, detailCard)`, and `IRResultCardPreview` to draw IRKit's result card outside the lens.
- [Camera controls and feedback](integration/camera-controls.md) on `IRKitLens`: `showCaptureButton` and `snapshotCapture`, `autoLaunchScanToSite`, `backButtonStyle` and `onBackButtonTapped`, `gazeBoundingMode` with `IRKit.setGazeBoundingMode` / `setGazePoint`, `onFrameQualityChanged` (`IRFrameQuality`, `IRQualityHint`) and `onCameraError` (`IRCameraError`).
- `IRKitLens(expandedCloseButtonPlacement, skipNotificationCards, suppressNotFoundDialog, allowLandscape)`.
- `IRKitLens(enableCameraRoll)`, under its iOS name. It has no effect yet: see [Known Issues](#known-issues).
- Result cards list **Similar models** for retail product IRCODEs; a tap reaches `onResultLinkTapped` with `source == SIMILAR_PRODUCT` and opens externally.
- [Analytics for your app](integration/analytics.md): `AnalyticsService.setHostContext`, `AnalyticsService.trackEvent(AnalyticsEvent)`, `IRKit.identifyUser`, `IRKit.setDeviceID`.
- [Offline controls](offline/offline-api.md): `offlineEngineEnabled` / `setOfflineEngineEnabled`, `offlineEngineStatus`, `isOfflineEngineAvailable`, `isOfflineRecognitionAvailable()`, `offlineSyncState`, `clearOfflineCache()`, `recognizeOffline(bitmap)`, `offlineResyncWindowMinutes`, sync progress (`IROfflineSyncProgress`) and sync statistics (`IROfflineSyncStats`).
- `ImageModelShared` gains `micrositeURL` (with the scan's attribution for headless matches), `collectionName`, `primaryLanguage`, `languages` and `servedLanguage`; `IRResultLinkTapInfo` gains `clickID`.
- Tap2Scan: a subscription key per piece of content (`Tap2ScanLens.setSubscriptionKey`, `Tap2ScanOverlay(subscriptionKey)`), and Slide-Over landscape results beside the video (`setPanelPresentation`, `setOnPanelInsetChanged`).
- Every IRKit string is in the string table, so an app can translate the lens with `values-<lang>/strings.xml`.

### Changed

- `IRKitLens` result card web links open in the in-app browser (Chrome Custom Tabs), except links marked Open in Browser and non-web links; the match bar opens the Open-in-Browser link. The `url` handed to `onResultLinkTapped` carries the scan's attribution (`irclid`, `irsid`) on third-party sites.
- The expanded result card's close (X) button placement is now an `IRKitLens` parameter. The default is bottom centre, below the card, as on iOS and as in 2026.3, so an upgrading app sees no change. To put it at the top right instead, pass `IRKitLens(expandedCloseButtonPlacement = ExpandedCloseButtonPlacement.topRight)` (Android only).
- `IRKitLens` no longer shows an offline banner or the "requires good internet service" pill.
- `Tap2Scan.initialize` no longer turns on scan-to-site auto-launch for `IRKitLens`, and called again with a different key, it switches to that key.
- TalkBack reads the result card's Save button as "Saved" or "Not saved".
- Expanded result cards fit tall and wide images; microsite pages size correctly.
- Lens styling comes from your lens settings: lens name, header image (below the status bar), accent color and result-card colors. When your lens configuration allows landscape, the lens follows the device and shows results in a side panel.
- The expanded result card springs open like iOS and keeps Share and Save visible; contact cards show Add to Contacts and Share and open the contact details; tag chips match iOS.

### Fixed

- Custom fields on result cards no longer show as a raw data map, and the compact card no longer flashes its thumbnail when the same image is recognized again.
- Analytics events are no longer lost when the server rejects a batch, and one repeated event can no longer stall delivery.
- `IRKit.initialize` can be called from a background thread. Before, it stopped part-way through and analytics never started.

### Known Issues

- The Live+ lens shows no gallery button and no torch button, so `IRKitLens(enableCameraRoll)`, `onSelectImage` and `onTorchToggle` have no effect (`enableCameraRoll` has none on iOS either). To search a photo the user picks, open the picker yourself and call [`IRKit.identifyImage(bitmap)`](integration/headless-recognition.md).

## [2026.3.082020261126] - 2026-08-20

### Added

- [Tap2Scan](tap2scan/overview.md): viewers tap to scan the video your app is already playing, with no camera. It ships inside `com.irdb:irkit-ui`, in the `com.irdb.tap2scan` package; start with [Initialize and Layout](tap2scan/initialize-and-layout.md). Its web result links open in an in-app browser (Chrome Custom Tabs) with a Close button, except a link set to open in a new window, which goes to the default browser.

### Changed

- In the camera lens (`IRKitLens`), links tapped inside a result card’s microsite no longer all leave your app for the default browser. A link to the same site opens in the card, with a Back button. A link to another site, or one that opens a new window, opens in an in-app browser (Chrome Custom Tabs) with a Close button. Links that are not web links (`tel:`, `mailto:`, custom schemes) still go to the app that handles them. The lens still opens the card’s own links and product buttons in the default browser.
- `com.irdb:irkit-ui` now depends on `androidx.browser:browser:1.8.0` for the in-app browser. Gradle resolves it for you; see [App Dependencies](getting-started/dependencies.md).
