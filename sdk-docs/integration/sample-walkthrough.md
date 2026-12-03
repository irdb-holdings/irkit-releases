---
title: "Sample App Walkthrough"
description: "The sample app's flow, from permissions to a match"
order: 10
---

The sample app, end to end.

## 1. Configure the Project

- Add Maven host `https://irdb-holdings.github.io/irkit-releases`
- Declare IRKit + AndroidX/Compose dependencies, on Kotlin 2.3 or newer and `compileSdk` 35 or newer
- Set `irkitSubscriptionKey` in `local.properties`

## 2. MainActivity (Java)

- Requests camera + location permissions
- Reads `BuildConfig.IRKIT_SUBSCRIPTION_KEY`
- Calls `IRKit.Companion.initialize(getApplicationContext(), new IRKitConfiguration(key, company))` when opening the scanner
- Starts `IRKitLensActivity`

## 3. IRKitLensActivity (Kotlin)

- Creates `IREngine(context)`
- Hosts `IRKitLens` full screen with a back arrow
- Handles matches (`onIRCodeRecognized`) and link and product taps (`onResultLinkTapped`)
- De-initializes in `onStop`

## 4. Results You Care About

- Match → [ImageModelShared](../models/imagemodel-shared.md) in `onIRCodeRecognized`; return `true` to show your own UI instead of IRKit's card
- Link or product tap → [`IRResultLinkTapInfo`](result-handling.md#link-and-product-taps) in `onResultLinkTapped`; a product tap has `kind == PRODUCT`. Not every card has products

## 5. The Tap2Scan Sample App

For the no-camera overlay, the Tap2Scan sample app is the reference. See [IRKitTap2ScanActivity](irkittap2scan-activity.md) for **minimal setup and use**.

- Add the same four IRKit AARs from published Maven
- Call `Tap2Scan.initialize(context, IRKitConfiguration(…))` in the player Activity `onCreate`
- Host your player + `Tap2ScanLens` MATCH_PARENT sibling
- Call `setHostOwnedCapture` with the same URI and playhead ms

## Suggested Client Checklist

1. Copy Gradle repository + IRKit dependencies
2. Copy permission declarations
3. Wire the subscription key via BuildConfig or your secrets store, and your company identifier
4. Add a Compose host Activity for the lens
5. Initialize as close as possible to opening the lens → launch → deInitialize
6. Handle `onIRCodeRecognized`; handle `onResultLinkTapped` if you open links yourself
