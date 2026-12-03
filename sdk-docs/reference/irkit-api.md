---
title: "IRKit & IRKitUI"
description: "The IRKit and IRKitUI entry points"
order: 11
---

## IRKit (irkit-library)

Package `com.irdb.irkit`. From Java, call the companion: `IRKit.Companion.initialize(…)`.

| API                                                      | Description |
| -------------------------------------------------------- | ----------- |
| `IRKit.initialize(context, configuration: IRKitConfiguration)` | Set up the SDK; see [Initialize IRKit](../getting-started/initialize.md). Call as close as possible to opening [`IRKitLens`](../components/irkitlens-overview.md), not at cold start |
| `IRKit.isInitialized()`                                  | Whether initialize already succeeded |
| `IRKit.getInstance()`                                    | The initialized instance |
| `getConfiguration()`                                     | The `IRKitConfiguration` IRKit was initialized with |
| `getImageRecognitionObserver()`                          | `lastSeenImageShared: StateFlow<ImageModelShared?>`, the most recent match |
| `suspend IRKit.identifyImage(bitmap, recordsScan = true)` | Recognize one image with no camera UI. See [Headless Recognition](../integration/headless-recognition.md) |
| `suspend IRKit.identifyImage(schedule, framing, firstFrame, recordsScan) { captureFrame }` | Burst recognition over a moving source |
| `suspend IRKit.fetchIRCode(imageId)`                     | A known IRCODE by ID |
| `IRKit.identifyUser(userID)`                             | Your user's ID for analytics; null reverts. See [Analytics for Your App](../integration/analytics.md) |
| `IRKit.setDeviceID(deviceID)`                            | Replace the analytics device ID; null sends none |
| `IRKit.setGazeBoundingMode(enabled)`                     | Turn [Gaze Bounding Mode](../integration/camera-controls.md#gaze-bounding-mode) on or off at runtime |
| `IRKit.setGazePoint(x, y)`                               | The normalized point the gaze model looks around (default 0.5, 0.5) |
| `IRKit.offlineEngineEnabled`, `setOfflineEngineEnabled`, `offlineEngineStatus`, `offlineSyncState`, `clearOfflineCache`, `recognizeOffline`, … | Offline recognition; see the [Offline API](../offline/offline-api.md) |
| `getInstance().prepopulateOfflineData(force, onProgress, onResult)` | Download the offline catalog |

`IRKitMissingPermissionsException` (`missingPermissions: List<String>`) is still in the API but no longer thrown: `initialize` does not check permissions.

## IREngine

```kotlin
val irEngine = IREngine(context) // after IRKit.initialize
```

Construct one per scanner screen and pass it to [`IRKitLens`](../components/irkitlens-overview.md). It reads the configuration given to `IRKit.initialize` and has no other public API.

## IRKitUI (irkit-ui)

Package `com.irdb.irkitui`.

| API                              | Description |
| -------------------------------- | ----------- |
| `IRKitUI.deInitialize()`         | Release resources when leaving the lens screen |
| `IRKitUI.isInitialized()`        | Whether the UI layer is set up |
| `IRKitUI.getBuildInfo()`         | `IRKitBuildInfo`: `libraryVersion`, `environment`, `companyName`, `backendUrl`, `irEngineUrl` of the initialized configuration, for display or support |
| `IRKitUI.showCredits(context)`   | Open the open-source credits screen |
| `IRKitUI.getEdgeAttributions()`  | Offline engine open-source attribution text, when the engine is in your build |
| `IRResultCardPreview(image, modifier, expanded, onResultLinkTapped)` | IRKit's result card outside the lens. See [Result Handling](../integration/result-handling.md#a-result-card-outside-the-lens) |

## Connectivity (irkit-library)

`com.irdb.irkit.network.ConnectivityMonitor.isOnline` (`StateFlow<Boolean>`) and `refreshFromSystem(reason)`. See [Automatic Switching](../offline/automatic-switching.md#reading-connectivity-yourself).

> **Caution:** IRKit watches the network only once the offline engine starts. Until then `isOnline` stays `false`, which does not mean the device is offline. Without the offline engine, use Android's `ConnectivityManager`.
