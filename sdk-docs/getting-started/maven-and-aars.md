---
title: "Maven Repository & AARs"
description: "Add IRCODE's public Maven repository and the IRKit libraries to your build"
order: 2
---

IRKit publishes Android libraries (AARs) to a public Maven host. No credentials are required for the client releases repository.

**Documented library version:** `26.25.1`

> **Version number:** IRKit Android now uses the same version number as IRKit iOS. `26.24.0` is the release after `2026.3.082020261126`, even though Gradle, Maven and other build tools order it as lower, so update the version by hand this once:
>
> - Move all four artifacts (`irkit-library`, `irkit-ui`, `irkit-analytics`, `irkit-logging`) to the same `26.x` version together. Gradle's conflict resolution picks `2026.3.082020261126` for any IRKit artifact that is still requested at 2026.3, directly or through another library.
> - Dependabot and Renovate will not offer the `26.x` versions, and may offer `2026.3.082020261126` as an upgrade. Ignore that update.
> - Dynamic versions such as `2026.+` or `+` keep resolving to 2026.3. Pin the version, such as `26.25.1`.

## Repository

Clients **must** resolve IRKit libraries from the published Maven host. Do not use a local Maven path or file-based AAR copies.

```kotlin
maven {
    url = uri("https://irdb-holdings.github.io/irkit-releases")
}
```

Add this in `settings.gradle.kts` under `dependencyResolutionManagement.repositories` (alongside `google()` and `mavenCentral()`).

## Required AARs

All four artifacts are published under the same version. Use one version string for the whole set.

| Coordinate                 | What it provides (client view)                                                                                                                                                                                                                                    |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `com.irdb:irkit-logging`   | Internal logging used by the other IRKit libraries; it has no public API (turn logging on with `IRKitConfiguration.enableDebugLogging`). Delivered with the release set; often resolved transitively.                                                                                                                                                    |
| `com.irdb:irkit-library`   | Core SDK: [`IRKit`](../reference/irkit-api.md), [`IRKitConfiguration`](initialize.md#irkitconfiguration), [`IREngine`](../reference/irkit-api.md#irengine), [headless recognition](../integration/headless-recognition.md), [offline controls](../offline/index.md), result models ([`ImageModelShared`](../models/imagemodel-shared.md), products).                                                                                   |
| `com.irdb:irkit-ui`        | Scanner UI: [`IRKitLens`](../components/irkitlens-overview.md) Compose composable, [`IRKitUI`](../reference/irkit-api.md) helpers (`deInitialize`, build info, credits), and [Tap2Scan](../tap2scan/overview.md) (`Tap2Scan` / `Tap2ScanLens`) — not a fifth AAR. |
| `com.irdb:irkit-analytics` | Required companion AAR, same version. Also holds [analytics for your app](../integration/analytics.md) (`AnalyticsService`)                                                                                                                                                                                             |

## Gradle Dependencies

```kotlin
val irkitVersion = "26.25.1" // pin the version IRKit provides

implementation("com.irdb:irkit-library:$irkitVersion")
implementation("com.irdb:irkit-ui:$irkitVersion")
implementation("com.irdb:irkit-analytics:$irkitVersion")
// irkit-logging is published with the same version and typically arrives transitively
```

> **Caution:** Pin the same `irkitVersion` for every IRKit artifact. Mixing versions is unsupported.

> **Note:** The AARs need Kotlin 2.3 or newer and `compileSdk` 35 or newer. See [App Dependencies](dependencies.md#kotlin-and-compose-compiler).

## Transitive Dependencies

Camera, networking, image loading, and related libraries are pulled in by the AARs. Do not re-declare those transitives unless your app already needs a different direct dependency for its own code.
