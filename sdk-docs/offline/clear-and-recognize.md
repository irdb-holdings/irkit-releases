---
title: "Clear and Recognize"
description: "Delete the on-device collection, and match a still image offline yourself"
order: 21
---

Two more controls on the `IRKit` companion. Both are Kotlin `suspend` functions; call them from a coroutine (for example `lifecycleScope.launch { … }`). From Java, wrap them in a small Kotlin helper as shown on [Enable and Status](enable-and-status.md#from-java).

## Clear the Offline Collection

```kotlin
suspend fun clearOfflineCache()
```

Deletes the offline collection from the device — for example when the user signs out. It:

- aborts a sync that is running (its result is `Failed`),
- resets [`offlineSyncState`](syncing.md#sync-state) (`lastSyncDate` and `lastSyncStats` become `null`),
- keeps the toggle: offline stays on, and the next `prepopulateOfflineData` downloads the collection from scratch.

Throws `IllegalStateException` before `IRKit.initialize`.

```kotlin
lifecycleScope.launch {
    IRKit.clearOfflineCache()
}
```

## Recognize a Still Offline

```kotlin
suspend fun recognizeOffline(bitmap: Bitmap): ImageModelShared?
```

Matches one image against the on-device collection only, whatever the connectivity. It returns the match as an [`ImageModelShared`](../models/imagemodel-shared.md), or `null` when nothing matches or the engine status is not `Ready`. It is not recorded as a scan. Throws `IllegalStateException` before `IRKit.initialize`.

```kotlin
lifecycleScope.launch {
    val match = IRKit.recognizeOffline(bitmap)
    resultLabel.text = match?.title ?: "No offline match"
}
```

> **Note:** For the usual behavior — online recognition when the device can reach the server, offline otherwise — use `IRKit.identifyImage(bitmap)` instead, or let `IRKitLens` decide. `recognizeOffline` is for checking what the on-device collection knows, for example in a diagnostics screen.
