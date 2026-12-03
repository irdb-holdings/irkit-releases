---
title: "Requirements"
description: "The Android version, hardware and permissions IRKit needs"
order: 1
---

Hardware, OS, and permission requirements match what the sample app uses successfully.

## Android OS & SDK

| Setting       | Value (the sample app) | Notes                      |
| ------------- | ---------------------- | -------------------------- |
| `minSdk`      | **33**                 | Android 13+                |
| `compileSdk`  | **35**                 | Required: the AARs declare `minCompileSdk` 35 |
| `targetSdk`   | 35                     | Match or exceed the sample |
| Java          | 17                     | JVM target 17              |
| Kotlin        | **2.3** or newer       | The AARs are built with Kotlin 2.4 and depend on `kotlin-stdlib` 2.4.21; an older Kotlin compiler cannot read them |

## Hardware

- [`IRKitLens`](../components/irkitlens-overview.md): rear camera required — declare `android.hardware.camera` with `android:required="true"`
- [Tap2Scan](../tap2scan/overview.md): no camera — the host owns video / media playback
- Portrait orientation recommended for the IRKitLens Activity. To follow the device into landscape, pass `IRKitLens(allowLandscape = true)` and declare `android:configChanges="orientation|screenSize"` on the Activity

## Manifest Permissions

From the sample app `AndroidManifest.xml`:

| Permission                                | Why                                   |
| ----------------------------------------- | ------------------------------------- |
| `CAMERA`                                  | Live camera preview and recognition   |
| `INTERNET`                                | Recognition and library network calls |
| `ACCESS_NETWORK_STATE`                    | Connectivity checks                   |
| `ACCESS_FINE_LOCATION`                    | Location context for recognition      |
| `ACCESS_COARSE_LOCATION`                  | Location context (request with fine)  |
| `com.google.android.gms.permission.AD_ID` | Required by the IRKit libraries       |

## Runtime Permission Flow

Before opening the lens, grant at least camera and location (fine + coarse). The sample app requests them from `MainActivity` and only starts `IRKitLensActivity` when they are granted.

`IRKit.initialize` does not check permissions, and it no longer throws `IRKitMissingPermissionsException` (the class is still in the API). Request them before opening the lens.

## Build Tooling

- Kotlin `2.3` or newer, with the matching Compose compiler plugin (the AARs are built with Kotlin `2.4.21`)
- `compileSdk` 35 or newer
- An Android Gradle Plugin and Gradle version that support your Kotlin version
