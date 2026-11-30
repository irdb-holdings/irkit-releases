---
title: "Configuring IRKit"
description: "Use IRVisionConfiguration to initialize IRKit with your subscription key, environment, and partner-specific analytics values"
order: 1
---

Use [`IRVisionConfiguration`](../reference/irvisionconfiguration.md) to initialize IRKit with your subscription key, environment, and partner-specific analytics values.

## Basic Configuration

```swift
import IRKit

var configuration = IRVisionConfiguration(
    subscriptionKey: "your-subscription-key",
    analyticsCompany: "your-company"
)

IRVision.configure(with: configuration)
```

## Configuration Fields

### `subscriptionKey`

Required. This enables IRKit for your app and should be provided by IRCODE.

### `enableDebugLogging`

Optional. Enables additional SDK logging that is useful during integration and troubleshooting.

### `baseURL`

Optional. Override the service base URL when you need to point IRKit to a custom environment.

### `deviceID`

Optional. Sets a device identifier at configuration time. You can also update it later through [`setDeviceID(_:)`](../reference/irvision.md#setdeviceid_).

### `Environment`

Select the service environment:

- [`IREnvironment.development`](../reference/irenvironment.md#irenvironmentdevelopment)
- [`IREnvironment.staging`](../reference/irenvironment.md#irenvironmentstaging)
- [`IREnvironment.production`](../reference/irenvironment.md#irenvironmentproduction)

### `analyticsCompany`

Required. Partner or company identifier associated with IRKit analytics events.

### `appSource`

App-specific source string associated with analytics events.

### `enableDebugOptions`

A mutable property that controls whether the built-in debug options entry point is visible in [`IRCameraView`](../reference/ircameraview.md).

> **Note:** Segmentation runs with **Core ML** and requires iOS 17+. On older OS versions segmentation is inactive and the live pipeline falls back to its non-segmented path.

### `segmentationModelName`

Optional. Selects a bundled segmentation model for the session, overriding the automatic choice. Leave `nil` (the default) to let the lens configuration choose.

Most hosts should leave this unset. Enabling [`gazeBoundingMode(_:)`](../reference/ircameraview.md#gazeboundingmode_) selects the model required by that experience, so set `segmentationModelName` only when you need to choose a model independently.

```swift
var configuration = IRVisionConfiguration(
    subscriptionKey: "your-subscription-key",
    analyticsCompany: "your-company"
)
configuration.segmentationModelName = "your-model-name"

IRVision.configure(with: configuration)
```

### `preferredMetadataLanguages`

Optional. The languages to ask for result metadata in, most preferred first, as BCP 47 tags such as `"es-MX"` or `"fr"`. Leave it `nil` (the default) to use the device’s preferred languages.

Each IRCODE is shown in the first requested language it has a translation for, and in its primary language when it has none of them. Set this when your app offers its own language setting that can differ from the device’s.

```swift
var configuration = IRVisionConfiguration(
    subscriptionKey: "your-subscription-key",
    analyticsCompany: "your-company"
)
configuration.preferredMetadataLanguages = ["es-MX", "es", "en"]

IRVision.configure(with: configuration)
```

The [`ImageModel`](../reference/imagemodel.md) of a result recognized online reports the language it was served in (`servedLanguage`), its primary language (`primaryLanguage`), and every language it can be shown in (`languages`). See [Understanding Result Models](result-models.md).

### `showsArtCards`

Optional. Set it to `true` to show art-card IRCODEs as results. An art card carries an artwork’s details: artist, title, year, medium and the rest. It defaults to `false`, and then an art-card match is treated as no result everywhere IRKit recognizes: in [`IRCameraView`](../reference/ircameraview.md), [`IRTapToScanView`](../reference/irtaptoscanview.md), [`identifyImage(_:recordsScan:)`](../reference/irvision.md#identifyimage_recordsscan) and its [burst form](../reference/irvision.md#identifyimagescheduleframingfirstframerecordsscancaptureframe), and offline recognition.

```swift
configuration.showsArtCards = true
```

Both settings are read when you call [`configure(with:)`](../reference/irvision.md#configurewith). To change one later, set it on a configuration and call `configure(with:)` again.

### Offline Recognition (Optional)

Offline recognition is an optional, on-device capability provided by a host-integrated engine and enabled at runtime. It is **off by default** and is not configured through [`IRVisionConfiguration`](../reference/irvisionconfiguration.md). To use it, register the engine with [`registerOfflineRecognitionEngine(_:)`](../reference/irvision.md#registerofflinerecognitionengine_) and enable it with [`setOfflineEngineEnabled(_:)`](../reference/irvision.md#setofflineengineenabled_). A host that does not integrate an engine runs online-only. See [Offline recognition](offline-recognition.md) for the integration guide.

## Runtime Adjustments

After configuration, [`IRVision`](../reference/irvision.md) exposes optional runtime hooks:

- `setDeviceID(_:)`
- `identifyUser(_:)`
- `setHapticFeedbackEnabled(_:)`
- `setGazePoint(_:)`
- `setGazeBoundingMode(_:)` — toggles Gaze Bounding Mode while a lens is open (see [Building a live camera experience with `IRCameraView`](camera-view.md))
- `setFrameQualityChangedHandler(_:)`

Example:

```swift
IRVision.shared.setDeviceID("device-123")
IRVision.shared.identifyUser("user-456")
IRVision.shared.setHapticFeedbackEnabled(true)
```

## SDK Version and Build Info

[`IRVision.sdkVersion`](../reference/irvision.md#sdkversion) is the IRKit release your app links, such as `"26.24.0"`: the release tag your `Package.swift` pins, read from the framework itself. [`IRVision.buildInfo`](../reference/irvision.md#buildinfo) adds the build number and the environment you passed to [`configure(with:)`](../reference/irvision.md#configurewith) (`nil` before it). Both are available before configuration.

Include them in support requests and diagnostics, so a report names the exact release:

```swift
print(IRVision.sdkVersion)   // 26.24.0
print(IRVision.buildInfo)    // IRKit 26.24.0 (1), production
```

The same version is reported as `libraryVersion` on IRKit's analytics events.

## Open-source Credits

IRKit links only Apple system frameworks, but it compiles in a few open-source components whose licenses ask that apps ship their notices. [`IRVision.attributions`](../reference/irvision.md#attributions) lists them as [`IRAttribution`](../reference/irattribution.md) values (name, version, SPDX license identifier, source URL and the full notice). Show them in your credits or legal screen in one of three ways:

- Push or embed [`IRCreditsView`](../reference/ircreditsview.md), a list where each component expands to its notice:

  ```swift
  NavigationLink("Open-Source Licenses") {
      IRCreditsView()
  }
  ```

- Present it as a sheet with a close button, with `.irCreditsSheet(isPresented:additionalAttributions:)`:

  ```swift
  Button("Credits") { showCredits = true }
      .irCreditsSheet(isPresented: $showCredits)
  ```

- Render your own screen from [`IRVision.attributionsText`](../reference/irvision.md#attributionstext), the same list as one plain-text document, or from `IRVision.attributions`.

To list components your app ships next to IRKit (an offline recognition engine you link, for example), create `IRAttribution` values and pass them as `additionalAttributions`; they appear after IRKit's own:

```swift
let engineNotice = IRAttribution(
    name: "MyEngine",
    version: "2.1.0",
    license: "Apache-2.0",
    url: URL(string: "https://example.com/my-engine"),
    licenseText: engineLicenseText
)
IRCreditsView(additionalAttributions: [engineNotice])
```

All of these work before `configure(with:)`. From UIKit, wrap the view in a hosting controller: `UIHostingController(rootView: IRCreditsView())`.

## Recommended Startup Pattern

Configure IRKit once during app startup, before presenting [`IRCameraView`](../reference/ircameraview.md) or calling [`identifyImage(_:recordsScan:)`](../reference/irvision.md#identifyimage_recordsscan).

If your app switches between environments or subscription keys for testing, call [`configure(with:)`](../reference/irvision.md#configurewith) with a new [`IRVisionConfiguration`](../reference/irvisionconfiguration.md) before starting the next recognition flow. Mutable settings are kept separately for each subscription key, so switching keys restores the corresponding settings.
