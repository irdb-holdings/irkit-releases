---
title: "Offline API"
description: "Every offline symbol, with its signature"
order: 23
---

Everything below is in `com.irdb:irkit-library`, package `com.irdb.irkit`, except `ConnectivityMonitor` (`com.irdb.irkit.network`). Members marked *companion* are on `IRKit` itself (Kotlin `IRKit.x`, Java `IRKit.Companion.x`); `prepopulateOfflineData` is on the instance (`IRKit.getInstance()`).

## `IRKit` Members

| Member                                                                 | Where     | Description                                                                                                       |
| ---------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------- |
| `var offlineEngineEnabled: Boolean`                                    | companion | Stored offline toggle; `false` by default. Setting it before `initialize` throws `IllegalStateException`. [More](enable-and-status.md) |
| `suspend fun setOfflineEngineEnabled(enabled: Boolean): IROfflineEngineStatus` | companion | Sets the toggle and returns the resulting status                                                           |
| `val offlineEngineStatus: StateFlow<IROfflineEngineStatus>`            | companion | `NotEnabled`, `Ready` or `Unavailable(reason)`                                                                    |
| `val isOfflineEngineAvailable: Boolean`                                | companion | The on-device engine is in this build                                                                             |
| `suspend fun isOfflineRecognitionAvailable(): Boolean`                 | companion | Status is `Ready` and the on-device collection is not empty                                                       |
| `val offlineSyncState: StateFlow<IROfflineSyncState>`                  | companion | Whether a sync runs; last sync date and stats. [More](syncing.md#sync-state)                                     |
| `var offlineResyncWindowMinutes: Int`                                  | companion | How long a synced collection counts as fresh; default `30`                                                        |
| `suspend fun clearOfflineCache()`                                      | companion | Deletes the on-device collection; keeps the toggle. [More](clear-and-recognize.md)                                |
| `suspend fun recognizeOffline(bitmap: Bitmap): ImageModelShared?`      | companion | Matches one still against the on-device collection only; not recorded as a scan                                   |
| `fun prepopulateOfflineData(force, onProgress, onResult)`              | instance  | Downloads / refreshes the on-device collection (below)                                                            |

The `suspend` members throw `IllegalStateException` before `IRKit.initialize` (except `isOfflineRecognitionAvailable`, which returns `false`).

## `prepopulateOfflineData`

Pre-downloads the offline IRCODE collection so the device can recognize images with no network — no need to open the lens first.

```kotlin
fun prepopulateOfflineData(
    force: Boolean = false,
    onProgress: ((IROfflineSyncProgress) -> Unit)? = null,
    onResult: (OfflineSyncResult) -> Unit = {},
)

// For Java callers, without progress:
fun prepopulateOfflineData(force: Boolean, onResult: (OfflineSyncResult) -> Unit)
```

| Parameter    | Type                               | Default | Description                                                                                                                                                                 |
| ------------ | ---------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `force`      | `Boolean`                          | `false` | When `false`, respects the resync window: if the collection was synced within `offlineResyncWindowMinutes`, the call does nothing and returns `Skipped`. Pass `true` to resync regardless. |
| `onProgress` | `((IROfflineSyncProgress) -> Unit)?` | `null`  | Progress of the download, on the **main thread**                                                                                                                           |
| `onResult`   | `(OfflineSyncResult) -> Unit`      | empty   | Fired on the **main thread** when the sync finishes. Safe to touch UI here.                                                                                                 |

### Behavior

- Returns `NotAvailable` without doing anything while `offlineEngineEnabled` is off or the engine is not in the build.
- Runs its work on a **background thread**; the call itself does not block. It waits for the engine to start, so it can follow right after turning offline on.
- Requires `IRKit.initialize(...)` to have run first.
- Safe to call every launch — it self-throttles via the resync window when `force` is `false`.
- `offlineSyncState` follows the sync.

### Kotlin

```kotlin
IRKit.getInstance().prepopulateOfflineData { result ->
    // handle OfflineSyncResult
}

// Force a refresh, with progress:
IRKit.getInstance().prepopulateOfflineData(
    force = true,
    onProgress = { progress -> /* progress.fractionCompleted */ },
) { result ->
    // handle OfflineSyncResult
}
```

### Java

```java
IRKit.Companion.getInstance().prepopulateOfflineData(false, result -> {
    // handle OfflineSyncResult
    return kotlin.Unit.INSTANCE;
});
```

## Types

### `IROfflineEngineStatus`

Sealed class: `NotEnabled`, `Ready`, `Unavailable(reason: IROfflineEngineUnavailableReason)`. Reasons: `NOT_INTEGRATED` (the engine is not in the build), `PREFLIGHT_FAILED` (it is, but could not start on this device).

### `IROfflineSyncProgress`

| Field                | Type     | Description                                           |
| -------------------- | -------- | ----------------------------------------------------- |
| `phase`              | `Phase`  | `MANIFEST`, `DOWNLOADING`, `FINISHED` or `FAILED`     |
| `completedUnitCount` | `Int`    | Units downloaded so far                               |
| `totalUnitCount`     | `Int`    | Units to download; `0` while unknown                  |
| `fractionCompleted`  | `Double` | `0..1`: `0` while the totals are unknown, `1` once finished |

### `IROfflineSyncStats`

| Field               | Type      | Description                                   |
| ------------------- | --------- | --------------------------------------------- |
| `entriesAdded`      | `Int`     | Entries added or updated by this sync         |
| `entriesRemoved`    | `Int`     | Entries removed by this sync                  |
| `failures`          | `Int`     | Individual non-fatal failures during the sync |
| `totalLocalRecords` | `Int`     | Records on the device after the sync          |
| `aborted`           | `Boolean` | The sync was aborted before completing        |

### `IROfflineSyncState`

`isSyncing: Boolean`, `lastSyncDate: Date?`, `lastSyncStats: IROfflineSyncStats?`. See [Syncing](syncing.md#sync-state).

### `OfflineSyncResult`

`Success(summary, stats)`, `Skipped(minutesSinceLastSync)`, `NotAvailable`, `Failed(message)`. See [OfflineSyncResult](offline-sync-result.md).

## `ConnectivityMonitor`

| Member                                    | Description                                                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `val isOnline: StateFlow<Boolean>`        | `true` while the device has a validated internet connection, once IRKit watches the network      |
| `fun refreshFromSystem(reason: String)`   | Re-reads the state from the default network now; `reason` is only logged                        |

See [Automatic Switching](automatic-switching.md#reading-connectivity-yourself) for when IRKit starts watching.

## Related Symbols

- [`OfflineSyncResult`](offline-sync-result.md) — sealed result type
- [`ImageModelShared`](../models/imagemodel-shared.md) — what `recognizeOffline` returns
