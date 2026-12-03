---
title: "Initialize IRKit"
description: "Start IRKit once with an IRKitConfiguration, after permissions are granted and your subscription key is available"
order: 4
---

Call `IRKit.initialize` once before opening the scanner, after permissions are granted and your subscription key is available. You can call it on the main thread or a background thread. It takes one [`IRKitConfiguration`](#irkitconfiguration), the same set of values as `IRVisionConfiguration` on iOS. For the no-camera overlay, call [`Tap2Scan.initialize`](../tap2scan/initialize-and-layout.md) with the same type instead (before constructing `Tap2ScanLens`); see [IRKitTap2ScanActivity](../integration/irkittap2scan-activity.md) for the host Activity.

> **Caution:** **Call `IRKit.initialize` as close as possible to opening [`IRKitLens`](../components/irkitlens-overview.md).** Do not initialize at application cold start “just in case.” Initialize when the user is about to enter the scanner (for example, immediately before starting your lens Activity), then open `IRKitLens`.

## Subscription Key and Company Identifier

Two values are required:

- **Subscription key:** the key IRKit issues for your app. Store it in project-root `local.properties` (do not commit). The sample app loads it into `BuildConfig.IRKIT_SUBSCRIPTION_KEY` from `app/build.gradle.kts`; rebuild after changing it.
- **Company identifier (`analyticsCompany`):** the identifier IRCODE gives your company. Your app's scan sessions are reported under it. Use the same value your iOS app passes. A blank value throws `IllegalArgumentException`.

```properties
irkitSubscriptionKey=YOUR_KEY_FROM_IRKIT
```

## Kotlin

```kotlin
IRKit.initialize(
    context,
    IRKitConfiguration(
        subscriptionKey = BuildConfig.IRKIT_SUBSCRIPTION_KEY,
        analyticsCompany = "your-company",
    ),
)
```

## Java

`IRKitConfiguration` has overloaded constructors for Java: pass the values in order, up to the last one you need.

```java
IRKit.Companion.initialize(
        getApplicationContext(),
        new IRKitConfiguration(BuildConfig.IRKIT_SUBSCRIPTION_KEY, "your-company"));
```

## IRKitConfiguration

Package `com.irdb.irkit`. Only the first two values are required.

| Property                     | Type            | Default      | Description                                                                                                                                                           |
| ---------------------------- | --------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `subscriptionKey`            | `String`        | required     | Your IRCODE subscription key. Blank throws `IllegalArgumentException`                                                                                                  |
| `analyticsCompany`           | `String`        | required     | Your company identifier (see above). Blank throws `IllegalArgumentException`                                                                                          |
| `environment`                | `IREnvironment` | `PRODUCTION` | `DEVELOPMENT`, `STAGING` or `PRODUCTION`. Leave it on production unless IRCODE tells you otherwise                                                                     |
| `baseURL`                    | `String?`       | `null`       | Replaces the environment's REST API URL. Only when IRCODE gives you one                                                                                               |
| `enableDebugLogging`         | `Boolean`       | `false`      | Detailed IRKit logs in Logcat. Turn it off in release builds                                                                                                          |
| `deviceID`                   | `String?`       | `null`       | A device identifier sent with scan statistics. Change it later with `IRKit.setDeviceID`                                                                                |
| `appSource`                  | `String`        | `"app"`      | Identifies your app in scan statistics                                                                                                                                 |
| `appVersion`                 | `String?`       | `null`       | Your app's version, sent with scan statistics                                                                                                                          |
| `userAgent`                  | `String?`       | `null`       | Your app's user-agent string, sent with scan statistics. `null` uses the device's                                                                                      |
| `enableDebugOptions`         | `Boolean`       | `false`      | Turns [Gaze Bounding Mode](../integration/camera-controls.md#gaze-bounding-mode) on at initialize: a live box around the subject, no guiding rectangle, and a capture sends that crop. `IRKit.setGazeBoundingMode` and `IRKitLens(gazeBoundingMode)` change it later. Android has no debug sheet |
| `segmentationModelName`      | `String?`       | `null`       | Selects a specific bundled segmentation model. `null` lets your lens configuration choose                                                                              |
| `showsArtCards`              | `Boolean`       | `false`      | Shows art-card IRCODEs (artist, title, year, medium) as lens results. When `false`, an art-card match is treated as no result. **Set it if your app shows art cards** |
| `preferredMetadataLanguages` | `List<String>?` | `null`       | The languages to ask result metadata in, most preferred first, as BCP 47 tags (`"fr"`, `"en"`). `null` uses the device's languages                                     |
| `hapticFeedbackEnabled`      | `Boolean`       | `true`       | Haptic feedback in [Tap2Scan](../tap2scan/overview.md) (`Tap2ScanLens`, `Tap2ScanOverlay`). `IRKitLens` has no haptic feedback                                          |

`IRKit.getInstance().getConfiguration()` returns the configuration IRKit was initialized with.

## Checks & Errors

- `IRKit.isInitialized()` / `IRKit.Companion.isInitialized()`: already set up?
- `IRKitMissingPermissionsException`: no longer thrown. `initialize` does not check permissions; request them before opening the lens (see [Requirements](requirements.md#runtime-permission-flow))
- `IllegalArgumentException`: blank `subscriptionKey` or `analyticsCompany`

## After Initialize: Build an IREngine

```kotlin
val irEngine = IREngine(context) // reads the configuration passed to IRKit.initialize
// Pass irEngine into IRKitLens
```

## Cleanup

When the user leaves the scanner Activity, call:

```kotlin
override fun onStop() {
    super.onStop()
    IRKitUI.deInitialize()
}
```

`deInitialize` sends any queued analytics; IRKit stays initialized, and calling it twice is safe. You do not need to call `IRKit.initialize` again on a later visit: a second call is ignored, including a different configuration.
