---
title: "Headless Recognition"
description: "Recognize images and fetch IRCODEs with no camera UI: identifyImage, burst recognition and fetchIRCode"
order: 8
---

Three `suspend` functions on `IRKit` recognize images with no lens and no `IREngine`. All return an [`ImageModelShared`](../models/imagemodel-shared.md), or `null`, and throw `IllegalStateException` before [`IRKit.initialize`](../getting-started/initialize.md). They match `IRVision.identifyImage` and `fetchIRCode` on iOS.

## One Image

```kotlin
lifecycleScope.launch {
    val image: ImageModelShared? = IRKit.identifyImage(bitmap)
    if (image != null) show(image) else showNoMatch()
}
```

Use it for a still you already hold, such as a photo picked from the library. For a source that keeps moving, use the burst form below.

## A Burst Over a Moving Source

```kotlin
val image = IRKit.identifyImage(
    schedule = BurstSchedule.tapToScan,     // default
    framing = QueryFraming.FullFrame,       // default
    firstFrame = frameOnScreen,             // optional: used for the first attempt
) {
    player.captureCurrentFrame()            // a fresh Bitmap per attempt; null skips one
}
```

One call starts several attempts staggered over time, and the earliest one that finds something wins. `captureFrame` is called once per attempt (except the first when you pass `firstFrame`), so each attempt samples a different moment of a playing video or a live preview. Attempts stop at the first hit; the result is `null` when nothing matches before the deadline.

| Type            | Package                   | Values                                                                                                                         |
| --------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `BurstSchedule` | `com.irdb.irkit.recognition` | `BurstSchedule(offsetsMs: List<Int>, deadline: Double)`: when each attempt starts, in milliseconds, and the deadline in **seconds**. Presets `BurstSchedule.tapToScan` and `BurstSchedule.single` (one attempt) |
| `QueryFraming`  | `com.irdb.irkit.recognition` | `FullFrame` (default: content that is already composed, such as a player's video) or `Foveated` (the center of a camera frame) |

## Fetch a Known IRCODE

```kotlin
val image = IRKit.fetchIRCode(imageId = "…")
```

Returns the IRCODE in the configured metadata languages, or `null` when it does not exist or the request fails. Not recorded as a scan.

## Scan Statistics: recordsScan

Both `identifyImage` forms take `recordsScan: Boolean = true`:

- **`true`**: the call counts as a user's scan in IRCODE's statistics, and a match's `micrositeURL` carries the scan's attribution, so a conversion on that site joins back to this scan. Leave it on for anything a person pointed a camera at.
- **`false`**: nothing is recorded. Use it for automated checks.

## Showing the Result

Draw IRKit's own result card for the match with [`IRResultCardPreview`](result-handling.md#a-result-card-outside-the-lens), or use the fields of `ImageModelShared` in your own UI.

## Java

The functions are Kotlin `suspend` functions. From Java, call them through a small Kotlin wrapper in your app that launches a coroutine and hands the result to a callback.
