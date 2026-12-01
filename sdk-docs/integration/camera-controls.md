---
title: "Camera Controls and Feedback"
description: "Capture button, scan-to-site auto-launch, back button, Gaze Bounding Mode, frame quality and camera errors in IRKitLens"
order: 6
---

Optional `IRKitLens` parameters for how the camera behaves and what it tells your app. Each matches the `IRCameraView` modifier of the same name on iOS, except where noted. The policy and style types are in `com.irdb.irkitui.configuration`; `IRFrameQuality`, `IRQualityHint` and `IRCameraError` are in `com.irdb.irkit`.

## Capture Button

The lens scans continuously. To let people take a photo of something the live scan does not pick up, add a shutter:

```kotlin
IRKitLens(irEngine = irEngine, showCaptureButton = true)
```

A tap captures one photo, searches it, shows the result and returns to live scanning.

- `showCaptureButton`: `true` always shows the button, `false` never; `null` (default) follows `snapshotCapture`.
- `snapshotCapture: IRSnapshotCapturePolicy`: `fromLens` (default: your lens configuration decides, off unless it says so), `enabled` or `disabled`.

## Scan-to-Site Auto-Launch

`autoLaunchScanToSite: IRAutoLaunchScanToSitePolicy` decides whether a live match with an embeddable scan-to-site link opens the site at once instead of its result card: `fromLens` (default), `enabled` or `disabled`.

## Back Button

```kotlin
IRKitLens(
    irEngine = irEngine,
    backButtonStyle = IRCameraBackButtonStyle.arrow, // or close; none (default) draws nothing
    onBackButtonTapped = { finish() },
)
```

The round button sits at the lens's top left and hides while a result is expanded or a capture is searching. Without `onBackButtonTapped`, a tap sends a back event to your Activity's `OnBackPressedDispatcher`. While `onBackButtonTapped` is set, the system back gesture calls it too.

> **Note:** The default style is `none`, unlike iOS (arrow), because Android apps usually draw their own top bar.

## Gaze Bounding Mode

While Gaze Bounding Mode is on, the lens draws a live box around the object the segmentation model finds, hides the guiding rectangle, and a capture sends that crop instead of the full frame.

- `IRKitLens(gazeBoundingMode = true)` turns it on while this lens is shown and off when it closes; `false` keeps it off; `null` (default) leaves it as it is.
- `IRKit.setGazeBoundingMode(enabled)` turns it on or off at runtime, for example from a settings switch.
- `IRKit.setGazePoint(x, y)` sets the point the model looks around, normalized to the camera frame: (0, 0) is the top left and (1, 1) the bottom right, clamped to 0…1. The default is the center, (0.5, 0.5).

The box needs segmentation: a lens configured with no segmentation model, or a device too slow for it, shows no box, and a capture then sends the full frame.

## Frame Quality

```kotlin
IRKitLens(
    irEngine = irEngine,
    onFrameQualityChanged = { quality ->
        if (IRQualityHint.tooSmall in quality.hints) showHint("Move closer")
    },
)
```

Called on the main thread with an `IRFrameQuality(percentage: Int, hints: List<IRQualityHint>)`, worked out from the box the segmentation model draws around the subject: first when the lens opens, then whenever the score moves by 5 or more. The rules are the same as on iOS:

| Condition                                  | Hint               | Score |
| ------------------------------------------ | ------------------ | ----- |
| Subject under 5% of the frame              | `tooSmall`         | −30   |
| Subject over 90% of the frame              | `tooClose`         | −20   |
| Subject's center outside 15–85% of the frame | `partialOcclusion` | −20   |
| Score under 70                             | adds `poorQuality` |       |
| Nothing wrong                              | `good`             | 100   |

`tooDark`, `tooBright`, `blurry` and `motionBlur` exist but are not reported yet. Each hint has a `rawValue` matching iOS. Without segmentation (lens model `none`, or a device too slow for it) the callback is not called.

## Camera Errors

```kotlin
IRKitLens(
    irEngine = irEngine,
    onCameraError = { error ->
        if (error.reason == IRCameraError.Reason.PERMISSION_DENIED) askForCameraPermission()
    },
)
```

Called on the main thread when the camera cannot run, with an `IRCameraError`:

| `reason`            | When                                                     |
| ------------------- | -------------------------------------------------------- |
| `PERMISSION_DENIED` | The app does not hold the CAMERA permission              |
| `NO_CAMERA`         | The device has no back camera                            |
| `CAMERA_IN_USE`     | Another app holds the camera                             |
| `CAMERA_DISABLED`   | A device policy disables the camera                      |
| `DO_NOT_DISTURB`    | Do Not Disturb blocks the camera                         |
| `CAMERA_FAILED`     | Anything else                                            |

`isRecoverable` is `true` when the camera may come back by itself (another app released it, Do Not Disturb was turned off) and `false` when it needs the user or your app (grant the permission, reopen the lens). Android only: iOS hands a plain `Error`.
