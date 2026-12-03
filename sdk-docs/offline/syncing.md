---
title: "Syncing"
description: "Download your IRCODE collection onto the device, with progress and sync state"
order: 18
---

Syncing downloads your IRCODE collection onto the device so the lens can recognize images with no network. You do **not** need to open the lens first — that is the point of `prepopulateOfflineData`.

## Rules of Thumb

- **Turn offline on first.** While `IRKit.offlineEngineEnabled` is off, a sync does nothing and returns `NotAvailable`.
- **You must be online to sync.** Syncing downloads the collection, so it needs a connection.
- **Wi-Fi is strongly preferred.** The collection can be sizable; Wi-Fi is faster and avoids using the user’s cellular data. Cellular works — fall back to it only when Wi-Fi isn’t available.
- **Sync before the lens opens.** Good moments: on the screen right before the camera, after permissions and init, or any place you can be sure it finishes before the user taps into the lens.
- **Repeat syncs are cheap.** If the collection was synced within the resync window, calling sync again is a no-op and returns `Skipped` immediately, so it is safe to call every time the app launches (with `force = false`).

## Progress

Pass `onProgress` to follow the download. It is called on the **main thread** with an [`IROfflineSyncProgress`](offline-api.md#irofflinesyncprogress):

```kotlin
IRKit.getInstance().prepopulateOfflineData(
    force = false,
    onProgress = { progress ->
        syncBar.progress = (progress.fractionCompleted * 100).toInt()
    },
    onResult = { result -> /* OfflineSyncResult */ },
)
```

```java
IRKit.Companion.getInstance().prepopulateOfflineData(
        false,
        progress -> {
            syncBar.setProgress((int) (progress.getFractionCompleted() * 100));
            return kotlin.Unit.INSTANCE;
        },
        result -> {
            // OfflineSyncResult
            return kotlin.Unit.INSTANCE;
        });
```

| Phase         | Meaning                                                          |
| ------------- | ---------------------------------------------------------------- |
| `MANIFEST`    | Preparing the sync; the totals are not known yet (`fractionCompleted` is `0`) |
| `DOWNLOADING` | Downloading; `completedUnitCount` of `totalUnitCount`            |
| `FINISHED`    | The sync finished successfully (`fractionCompleted` is `1`)      |
| `FAILED`      | The sync failed or was aborted                                   |

## Sync State

`IRKit.offlineSyncState` is a `StateFlow<IROfflineSyncState>` that any screen can observe, whoever started the sync (your code or the lens):

| Field           | Type                   | Description                                                                         |
| --------------- | ---------------------- | ----------------------------------------------------------------------------------- |
| `isSyncing`     | `Boolean`              | A sync is running                                                                   |
| `lastSyncDate`  | `Date?`                | When the last successful sync finished; `null` if none has, or after `clearOfflineCache()` |
| `lastSyncStats` | `IROfflineSyncStats?`  | The counts of that sync; `null` likewise                                            |

The last sync survives an app restart.

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        IRKit.offlineSyncState.collect { state ->
            syncSpinner.isVisible = state.isSyncing
            lastSyncLabel.text = state.lastSyncDate?.let { "Last synced $it" } ?: "Never synced"
        }
    }
}
```

From Java, read the current value with `IRKit.Companion.getOfflineSyncState().getValue()`.

## UI While Syncing

- Show a progress bar (from `onProgress`) or a spinner (from `offlineSyncState.isSyncing`) while sync runs.
- Keep the “open lens” control disabled until the callback fires.
- Handle all four [`OfflineSyncResult`](offline-sync-result.md) cases in the callback.

## `force` and the Resync Window

| Call                                          | Typical use                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------- |
| `prepopulateOfflineData()` or `force = false` | Production default — skip download if the local collection is still fresh |
| `force = true`                                | Manual “Refresh” / “Sync now” button in a settings or prep screen         |

A synced collection counts as fresh for `IRKit.offlineResyncWindowMinutes` minutes (default **30**). Set it after `initialize` if your content changes more or less often:

```kotlin
IRKit.offlineResyncWindowMinutes = 10
```

## Result Summary

| Result         | Meaning for your UI                                                                             |
| -------------- | ----------------------------------------------------------------------------------------------- |
| `Success`      | Collection is ready — enable the lens. `stats` has the counts                                   |
| `Skipped`      | Already fresh (or sync already running) — enable the lens if you previously synced successfully |
| `NotAvailable` | Offline is off, or the engine is not in this build — see `IRKit.offlineEngineStatus`           |
| `Failed`       | Show the message, keep lens disabled for offline use, offer retry when online                   |

> **Note:** `onProgress`, and `onResult` for a sync that ran (`Success` or `Failed`), run on the **main thread**. `NotAvailable` and `Skipped` are reported at once, on the thread that called `prepopulateOfflineData`; switch to the main thread yourself before touching UI if you call it from a background thread. Sync work itself runs in the background and does not block the UI.
