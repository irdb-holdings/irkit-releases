---
title: "Migration Guide: 26.24.0"
description: "Upgrade an app from IRKit Android 2026.3.082020261126 to 26.24.0: configuration, callbacks, removed APIs and behavior changes"
order: 24
---

26.24.0 is the first release since `2026.3.082020261126` (Aug 20, 2026). It brings the Android SDK in line with iOS, and it breaks source compatibility: there is no deprecation period. Most apps need four changes: the toolchain, `IRKit.initialize`, the two `IRKitLens` result callbacks, and any use of APIs that are no longer public. Work through the sections in order; each ends with what to search your code for.

## Version number

IRKit Android now uses the same version number as IRKit iOS. `26.24.0` is the release after `2026.3.082020261126`, even though Gradle, Maven and other build tools order it as lower, so update the version by hand this once:

- Move all four artifacts (`irkit-library`, `irkit-ui`, `irkit-analytics`, `irkit-logging`) to `26.24.0` together. Gradle's conflict resolution picks `2026.3.082020261126` for any IRKit artifact that is still requested at 2026.3, directly or through another library.
- Dependabot and Renovate will not offer `26.24.0`, and may offer `2026.3.082020261126` as an upgrade. Ignore that update.
- Dynamic versions such as `2026.+` or `+` keep resolving to 2026.3. Pin `26.24.0`.

## 1. Toolchain

| Requirement | Before            | Now                   |
| ----------- | ----------------- | --------------------- |
| Kotlin      | any               | **2.3 or newer**      |
| compileSdk  | any               | **35 or newer**       |

The AARs are built with Kotlin 2.4.21 and depend on `kotlin-stdlib` 2.4.21 (was 2.0.0). An older Kotlin compiler fails with an incompatible-metadata error ("The binary version of its metadata is 2.4.0, expected version is 2.2.0"); an older `compileSdk` fails the AAR metadata check. Update the Kotlin Gradle plugin and the Compose compiler plugin together.

Kotlin 2.3 no longer accepts `android { kotlinOptions { jvmTarget = "17" } }`. Move it to the `compilerOptions` DSL:

```kotlin
kotlin {
    compilerOptions {
        jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17)
    }
}
```

See [App Dependencies](../getting-started/dependencies.md#kotlin-and-compose-compiler).

## 2. Initialization: IRKitConfiguration

`IRKit.initialize` and `Tap2Scan.initialize` take one [`IRKitConfiguration`](../getting-started/initialize.md#irkitconfiguration). The `(context, subscriptionKey)` form is removed, and the company identifier (`analyticsCompany`) is required: it is the identifier your scan sessions are reported under, the same value as on iOS. Ask IRCODE for it if you do not have it.

```kotlin
// Before
IRKit.initialize(context, subscriptionKey)
val irEngine = IREngine(context).apply { setConfiguration(IRKit.getInstance().getConfiguration()) }

// Now
IRKit.initialize(context, IRKitConfiguration(subscriptionKey = key, analyticsCompany = "your-company"))
val irEngine = IREngine(context)
```

```java
// Java
IRKit.Companion.initialize(getApplicationContext(), new IRKitConfiguration(key, "your-company"));
Tap2Scan.INSTANCE.initialize(getApplicationContext(), new IRKitConfiguration(key, "your-company"));
```

- `IRKitConfiguration` was an interface your app implemented (`getBackendUrl()`, `getIREngineUrl()`, `getAPIKey()`, `getSubscriptionKey()`, `getEnvironment()`, …) and passed to `IRKit.initialize(context, configuration)`. It is now a data class of values: delete your implementation and pass `IRKitConfiguration(subscriptionKey = …, analyticsCompany = …)`.
- `IREngine` needs no `setConfiguration(…)` call: it reads the configuration given to `initialize`. Its other methods are no longer public.
- `IRKit.getInstance().getConfiguration()` returns the `IRKitConfiguration`.
- `IRKitUI.initialize(…)` and `IRKitUI.getBuildInfo(context)` are removed; `IRKitUI.getBuildInfo()` reports the initialized configuration, and `IRKitBuildInfo.clientName` is gone (use `companyName`).
- `Tap2Scan.initialize` called again with a different key now switches to it instead of throwing.
- New options with no earlier equivalent: `environment`, `baseURL`, `enableDebugLogging` (replaces the logging library's public API), `deviceID`, `appSource`, `appVersion`, `userAgent`, `enableDebugOptions`, `segmentationModelName`, `showsArtCards`, `preferredMetadataLanguages`, `hapticFeedbackEnabled`.

**Search for:** `initialize(`, `: IRKitConfiguration`, `setConfiguration(`, `getBuildInfo(`, `clientName`.

## 3. Removed Client Configurations

Builds no longer pick a client configuration at compile time. `ClientConfigBase`, `ClientConfig`, `LibraryClient`, `IrcodeConfig`, `KslConfig`, `LiveNationConfig`, `Tap2ScanConfig`, `ScanToSiteConfig`, `IRKitUI.setPlaygroundActiveConfig`, `BuildConfig.LIBRARY_CLIENT` and the `-PirkitClient` build flag are gone. Everything they set is now an `IRKitConfiguration` value or an `IRKitLens` parameter:

| What the client configuration set                  | Now |
| -------------------------------------------------- | --- |
| Subscription key, environment, company             | `IRKitConfiguration(subscriptionKey, analyticsCompany, environment)` |
| Close button at the bottom of the expanded card    | The default; nothing to pass (`IRKitLens(expandedCloseButtonPlacement)`, `ExpandedCloseButtonPlacement.topRight` for the top right) |
| No in-lens result cards                            | `IRKitLens(skipNotificationCards = true)` |
| No not-found message after a capture             | `IRKitLens(suppressNotFoundDialog = true)` (it hides the "No match found" message) |
| Landscape                                          | `IRKitLens(allowLandscape = true)`, with `android:configChanges="orientation\|screenSize"` |
| Scan-to-site auto-launch (`ScanToSiteConfig`)      | `IRKitLens(autoLaunchScanToSite = IRAutoLaunchScanToSitePolicy.enabled)` |
| Offline recognition                                | `IRKit.offlineEngineEnabled = true` after `initialize` (see section 7) |

**No visible change:** the expanded result card's close (X) button stays at the bottom centre, below the card, where every 2026.3 customer build had it and where iOS has it. To move it to the top right, pass `IRKitLens(expandedCloseButtonPlacement = ExpandedCloseButtonPlacement.topRight)` (`com.irdb.irkitui.configuration`; Android only).

`Tap2Scan.initialize` no longer turns on scan-to-site auto-launch for `IRKitLens`; pass `autoLaunchScanToSite = enabled` if you relied on it. `Tap2ScanLens` and `Tap2ScanOverlay` still always auto-launch.

**Search for:** `Config`, `LibraryClient`, `irkitClient`, `IRKitLens(`.

## 4. Renamed Callbacks and Types

### IRKitLens

| Before | Now |
| ------ | --- |
| `onImageRecognized: (ImageModel) -> Unit` | `onIRCodeRecognized: (ImageModelShared) -> Boolean` |
| `onProductClicked: (ImageModel, ProductInCampaignDto) -> Unit` | `onResultLinkTapped: (IRResultLinkTapInfo) -> Boolean`, with `kind == PRODUCT` |
| `analyticsCompanyName`, `analyticsAppName` | `IRKitConfiguration.analyticsCompany`, `appSource` |

```kotlin
// Before
IRKitLens(
    irEngine = irEngine,
    onImageRecognized = { model -> show(model.toShared()) },
    onProductClicked = { _, product -> open(product.linkToFollow) },
)

// Now
IRKitLens(
    irEngine = irEngine,
    onIRCodeRecognized = { image -> show(image); false },
    onResultLinkTapped = { info ->
        if (info.kind == IRResultLinkTapInfo.Kind.PRODUCT) { open(info.url); true } else false
    },
)
```

What changed in behavior:

- `onIRCodeRecognized` fires in every mode (live scanning included, not only captures), once per IRCODE per match cycle, after the details load. Returning `false` keeps IRKit's result card; `true` hides all of IRKit's result UI for that match.
- `onResultLinkTapped` sees every link and product tap, not only products. Return `false` for taps you don't handle, or links stop opening.
- A product tap gives `info.title` and `info.url`; with `true` returned IRKit does not open it.

### Tap2Scan

| Before | Now |
| ------ | --- |
| `com.irdb.tap2scan.Tap2ScanLinkTapInfo` | `com.irdb.irkitui.IRResultLinkTapInfo` (shared with `IRKitLens`) |
| `Tap2ScanLinkKind`, `Tap2ScanLinkSource` | `IRResultLinkTapInfo.Kind`, `IRResultLinkTapInfo.Source` |
| `info.imageId` | `info.imageID` |
| `Tap2ScanLinkTapInfo.fromLink` / `fromProduct` / `fromChromeTabAutoOpen` | Removed (IRKit builds the info) |

`IRResultLinkTapInfo` gains `clickID`, and `Source.SIMILAR_PRODUCT`: an exhaustive `when` over `Source` needs that case or `else`. If you open `info.url` yourself, it now carries the scan's attribution (`irclid`, `irsid`) on third-party sites; `urlString` stays the raw link.

### Burst Recognition

`BurstSchedule(attemptOffsetsMs: LongArray, deadlineMs: Long)` is now `BurstSchedule(offsetsMs: List<Int>, deadline: Double)`, with the deadline in **seconds**. `BurstSchedule.single` is new.

**Search for:** `onImageRecognized`, `onProductClicked`, `Tap2ScanLink`, `imageId`, `BurstSchedule(`.

## 5. No Mode Selector

`IRKitLens(showModeSelector)`, the LIVE / SNAPSHOT pill, `ModeSelectorView` and `CameraMode` are gone. The lens always scans live (Live+); for manual capture add the shutter:

```kotlin
// Before
IRKitLens(irEngine = irEngine, showModeSelector = true)
// Now
IRKitLens(irEngine = irEngine, showCaptureButton = true)
```

A capture searches one photo, shows the result and returns to live scanning. There is no resting Snapshot mode.

**Search for:** `showModeSelector`, `ModeSelectorView`, `CameraMode`.

## 6. APIs That Are No Longer Public

The public API is now what these docs describe and nothing else. The following were reachable before and are no longer, with what to use instead:

| No longer public | Use instead |
| ---------------- | ----------- |
| `IRKit.processRawImage`, `IREngine.processSelectedImage`, `processImageData`, `SnapshotBurstRecognizer`, top-level `getImage` | [`IRKit.identifyImage`, `IRKit.fetchIRCode`](../integration/headless-recognition.md) |
| `IRKit.getSimilarImages`, `getProducts`, `BackendService` and its calls (`lookupImage`, `getImage`, `getLens`, …) | `identifyImage` / `fetchIRCode`; products are on `ImageModelShared.products` |
| `ProductInCampaignDto`, `ImageDto`, `MetaContent` and the other DTOs and responses | `ImageModelShared`, `ProductLinkShared` |
| `ImageModel` fields and subtypes | `ImageModelShared`. `ImageModel` remains as an opaque type (`imageId`, `title`, `description`, `displayImageUrl`, `campaignId`, `campaignName`, `toShared()`) for `onImageTapForFullDetails` and `lastSeenImage` |
| `CollapsedContent`, `ExpandedContent` and the other UI composables, cards, buttons, dialogs, `*Dimens` | [`IRResultCardPreview`](../integration/result-handling.md#a-result-card-outside-the-lens), or `IRKitLens(previewCard, detailCard)` |
| Theming: `IRKitTheme`, `IRKitThemeProvider`, `IRKitUITheme`, `IRKitThemePresets`, typography, colors | None. `IRKitLens` themes itself from your lens configuration |
| `OfflineNetworkSnackbar` | Your own UI, from Android's `ConnectivityManager` (`ConnectivityMonitor.isOnline` only while the offline engine is on; see section 7) |
| `ConnectivityMonitor`'s other members, `DeviceConnectivity` | `ConnectivityMonitor.isOnline`, `refreshFromSystem(reason)`, which report connectivity only while the offline engine is on; otherwise Android's `ConnectivityManager` |
| `LensCharacteristics`, `EnvironmentEndpoints`, `LensOrientationConfig`, `SegmentationConfig` | `IRKitConfiguration` and `IRKitLens` parameters |
| `AnalyticsClient`, `AnalyticsConfig`, the analytics `models` / `network` types | [`AnalyticsService`](../integration/analytics.md) |
| `IRKITLog`, `LoggingTag` (`irkit-logging`) | `IRKitConfiguration(enableDebugLogging = true)` |
| `IRKit.startIREngine`, `getContext`, `firebaseToken`, `getEnvironmentInformation` | `IRKit.initialize(context, IRKitConfiguration)` |
| `IRKitUI.getLensSearchString`, `refreshLensSession`, `getTheme` | None. `IRKitLens` loads your lens configuration and themes itself |
| `IRKit.initializeOfflineMode`, `handleImageNotRecognized`; on `getImageRecognitionObserver()`: `isLoadingDetails`, `isOfflineModeInitializing`, `isOfflineModeInitialized`, `setContentExpanded` | [`IRKit.offlineEngineStatus`](../offline/enable-and-status.md) for offline readiness; none for the rest |
| `IRKit.createIRCode`, `getImageMeta`, `addImageToSaved`, `removeImageFromSaved`, `registerActionCallbacks`, `invokeSaveCallback`, `invokeShareCallback`, `UserService`; `IRKitLens(showAddButton, enableIRCodeCreation, onCreatorModeRequested, onChoosePhotoForCreation, onTakePhotoForCreation, onImportVideoForCreation, externalCapturedBitmap, externalIsSearching)` | None: these belonged to the IRCODE app. Remove the calls |

`IRKitTestFrameSource` and `IRKitTestBackend` are not in the release AARs.

Two offline signatures changed:

- From Java, `prepopulateOfflineData()` and `prepopulateOfflineData(force)` are gone: call `prepopulateOfflineData(force, onResult)` or `prepopulateOfflineData(force, onProgress, onResult)`. Kotlin calls with default arguments are unchanged.
- `OfflineSyncResult.Success(summary)` is now `Success(summary, stats)`; destructuring or constructing it needs the second value. See [OfflineSyncResult](../offline/offline-sync-result.md).

The consumer ProGuard rules now keep only what IRKit reaches by name, not whole `com.irdb.**` packages. If your own rules relied on IRKit's to keep IRKit classes your code reflects on, keep them in your rules.

## 7. Behavior Changes With No API Change

- **Offline recognition is off until you turn it on.** Call `IRKit.offlineEngineEnabled = true` (or `setOfflineEngineEnabled(true)`) after `initialize`; the choice is stored. `prepopulateOfflineData` returns `NotAvailable` while it is off. See [Offline Recognition](../offline/index.md).
- **Art cards are off by default.** An art-card match is no result unless `IRKitConfiguration(showsArtCards = true)`.
- **No offline banner.** `IRKitLens` no longer shows "No internet connection"; offline, the lens stays clean and keeps running. Show your own if you want one, from Android's `ConnectivityManager`. `ConnectivityMonitor.isOnline` is a choice only while the offline engine is on: IRKit watches the network once the offline engine starts, and until then `isOnline` stays `false`, which does not mean the device is offline. The yellow "requires good internet service" pill is gone too.
- **Result card links open in the in-app browser** (Chrome Custom Tabs), except links marked Open in Browser and non-web links. The match bar opens the Open-in-Browser link. Handle `onResultLinkTapped` to open links yourself.
- **No gallery or torch button.** Both belonged to the Snapshot mode's bottom bar, which is gone with the mode selector (section 5), so `enableCameraRoll`, `onSelectImage` and `onTorchToggle` have no effect in Live+ (`enableCameraRoll` has none on iOS either; a [known issue](../CHANGELOG.md#known-issues)). To search a photo the user picks, open the picker yourself and call [`IRKit.identifyImage(bitmap)`](../integration/headless-recognition.md).
- **Similar models** can appear on expanded result cards for retail product IRCODEs.
- **String resources are prefixed `irkit_`.** If you overrode IRKit strings: `close` → `irkit_close`, `ircode_not_found_title` → `irkit_ircode_not_found_title`, `lens_offline_*` → `irkit_lens_offline_*`. `irkit-library`'s `error_*` messages keep their names, and the `create_ircode_*` strings are gone with IRCODE creation. Every IRKit string can now be translated with `values-<lang>/strings.xml`.
- **Binary change** to the `ImageModelShared` constructor and `copy` (new fields). Do not construct `ImageModelShared` yourself.
