---
title: "Android SDK"
description: "Put IRCODE scanning in your Android app with the IRKit libraries"
order: 0
---

Add the IRKit Maven libraries to your Android app, initialize with an [`IRKitConfiguration`](getting-started/initialize.md), and host [`IRKitLens`](components/irkitlens-overview.md) — the Compose UI where the camera lives — or overlay [`Tap2Scan`](tap2scan/overview.md) on your own media (no camera). Examples match the sample apps.

> **Note:** **You must supply your API key.** Add the AARs, call `IRKit.initialize(context, IRKitConfiguration(subscriptionKey, analyticsCompany))` with the subscription key and company identifier IRCODE gives you, then open `IRKitLens`.

## Integration at a Glance

1. Add the Maven repository `https://irdb-holdings.github.io/irkit-releases`
2. Depend on `irkit-library`, `irkit-ui`, and `irkit-analytics` (plus delivered `irkit-logging`)
3. Declare camera / network / location permissions
4. Call `IRKit.initialize(context, IRKitConfiguration(subscriptionKey, analyticsCompany))`, as close as possible to opening `IRKitLens`
5. Host `IRKitLens` in a Compose `ComponentActivity`
6. Handle matches and link taps ([Result Handling](integration/result-handling.md)), or recognize images with no camera UI ([Headless Recognition](integration/headless-recognition.md))
7. Call `IRKitUI.deInitialize()` when leaving the scanner

Upgrading from `2026.3.082020261126`? Read the [Migration Guide](help/migration-26-24-0.md) first: this release changes initialization and several `IRKitLens` callbacks.

## Sample Apps

The camera sample app is a Java/XML host shell plus a Kotlin `IRKitLensActivity`. The Tap2Scan sample app is a host shell plus a Kotlin player Activity ([`IRKitTap2ScanActivity`](integration/irkittap2scan-activity.md) pattern). See the [Sample Walkthrough](integration/sample-walkthrough.md).
