---
title: "IRKitLensActivity"
description: "Host the IRKitLens scanner in an Activity of your own"
order: 5
---

`IRKitLensActivity` is **not** a class shipped in the AARs. It is the recommended host pattern from the sample app: a Kotlin `ComponentActivity` that composes `IRKitLens` full screen.

> **Note:** Your other screens can stay Java/XML. Only the scanner screen needs Compose.

## Prerequisites

1. Subscription key set and app rebuilt
2. `IRKit.initialize(context, IRKitConfiguration(subscriptionKey, analyticsCompany))` already called (as close as possible to opening the lens)
3. Camera and location permissions granted

## What the Sample Does

1. Enables edge-to-edge so the camera can draw under the status bar
2. Builds one `IREngine(context)`
3. Composes `IRKitLens` with `topContentPadding = 52.dp` and a back arrow
4. Handles `onIRCodeRecognized` and `onResultLinkTapped`
5. Calls `IRKitUI.deInitialize()` in `onStop()`

## Minimal Host

```kotlin
class IRKitLensActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        WindowCompat.setDecorFitsSystemWindows(window, false)

        setContent {
            val context = LocalContext.current
            val irEngine = remember(context) { IREngine(context) }

            IRKitLens(
                irEngine = irEngine,
                topContentPadding = 52.dp,
                modifier = Modifier.fillMaxSize(),
                backButtonStyle = IRCameraBackButtonStyle.arrow,
                onBackButtonTapped = { finish() },
                onIRCodeRecognized = { image ->
                    // image.title, image.products, image.micrositeURL, …
                    false // let IRKit show its result card too
                },
                onResultLinkTapped = { info ->
                    // info.kind (LINK, PRODUCT, SCAN_TO_SITE), info.title, info.url
                    false // let IRKit open it
                },
            )
        }
    }

    override fun onStop() {
        super.onStop()
        IRKitUI.deInitialize()
    }
}
```

What the two callbacks can do, and how to draw your own result cards: [Result Handling](result-handling.md). Capture button, frame quality and camera errors: [Camera Controls and Feedback](camera-controls.md).

## Manifest

```xml
<activity
    android:name=".IRKitLensActivity"
    android:exported="false"
    android:screenOrientation="portrait"
    android:theme="@style/Theme.YourApp.NoActionBar" />
```

For landscape, drop `screenOrientation`, add `android:configChanges="orientation|screenSize"` and pass `IRKitLens(allowLandscape = true)`.
