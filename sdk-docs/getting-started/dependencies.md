---
title: "App Dependencies"
description: "The AndroidX and Compose libraries an app needs beside the IRKit libraries"
order: 3
---

Beyond the IRKit AARs, the sample app declares AndroidX and Compose libraries so a traditional Java/XML app can host the Compose-based `IRKitLens`.

## IRKit Artifacts

| Dependency                 | Version             | Why                                                                                                |
| -------------------------- | ------------------- | -------------------------------------------------------------------------------------------------- |
| `com.irdb:irkit-library`   | same `irkitVersion` | Initialize SDK and recognition engine                                                              |
| `com.irdb:irkit-ui`        | same                | Host [`IRKitLens`](../components/irkitlens-overview.md) and/or [Tap2Scan](../tap2scan/overview.md) |
| `com.irdb:irkit-analytics` | same                | Required companion AAR (same version)                                                              |
| `com.irdb:irkit-logging`   | same (shipped)      | Logging support for the IRKit stack                                                                |

## Core Android (Host UI)

| Dependency                                   | Version in sample | Why needed                                           |
| -------------------------------------------- | ----------------- | ---------------------------------------------------- |
| `androidx.core:core-ktx`                     | 1.16.0            | Kotlin Android extensions used across host + Compose |
| `androidx.appcompat:appcompat`               | 1.6.1             | Java `AppCompatActivity` entry screen                |
| `com.google.android.material:material`       | 1.11.0            | Material widgets on the host screen                  |
| `androidx.constraintlayout:constraintlayout` | 2.1.4             | XML layout for the sample main screen                |

## Compose (Required to Host IRKitLens)

[`IRKitLens`](../components/irkitlens-overview.md) is a `@Composable`. Your lens screen must be a Kotlin `ComponentActivity` that calls `setContent { ... }`. Other screens may stay Java/XML.

| Dependency                                     | Version in sample | Why needed                                            |
| ---------------------------------------------- | ----------------- | ----------------------------------------------------- |
| Compose BOM `androidx.compose:compose-bom`     | 2025.01.00        | Aligns Compose artifact versions; use `platform(...)` |
| `androidx.compose.ui:ui`                       | via BOM           | Compose UI primitives                                 |
| `androidx.compose.foundation:foundation`       | via BOM           | Layout helpers used with the lens host                |
| `androidx.compose.material3:material3`         | via BOM           | Material3 theming for Compose host screens            |
| `androidx.activity:activity-compose`           | 1.10.1            | `setContent` bridge from Activity → Compose           |
| `androidx.lifecycle:lifecycle-runtime-compose` | 2.9.0             | Lifecycle-aware Compose runtime                       |

## In-app Browser (Transitive)

`com.irdb:irkit-ui` depends on `androidx.browser:browser:1.8.0` for Chrome Custom Tabs — an in-app browser with Close (iOS `SFSafariViewController` parity). The library uses it when opening http(s) result links and when microsite navigation ejects cross-host or `target=_blank` destinations.

Clients normally get this **transitively** via the published UI AAR. You do **not** need to wire Custom Tabs yourself. `IRKitLens` opens a result card's web links in the in-app browser too, except a link marked Open in Browser, which goes to the default browser; to open links yourself, see [Result Handling](../integration/result-handling.md#link-and-product-taps). Non-http(s) schemes (`tel:`, `mailto:`, custom) use a system `ACTION_VIEW` instead.

> **Note:** Prefer the sample’s Compose BOM and activity-compose versions when integrating. Mismatched Compose stacks are a common source of runtime crashes.

## Kotlin and Compose Compiler

- Kotlin **2.3 or newer**. The IRKit AARs are built with Kotlin 2.4.21, carry Kotlin 2.4 metadata and depend on `org.jetbrains.kotlin:kotlin-stdlib` 2.4.21, which Gradle resolves for you. With Kotlin 2.2 or older, compiling against them fails with an incompatible-metadata error. Kotlin 2.3 also requires the `kotlin { compilerOptions { jvmTarget… } }` DSL in place of `android { kotlinOptions { jvmTarget = "17" } }`; see the [Migration Guide](../help/migration-26-24-0.md#1-toolchain).
- `org.jetbrains.kotlin.plugin.compose` at your Kotlin version: required when Compose is enabled.
- `compileSdk` 35 or newer: the AARs set `minCompileSdk` 35.
