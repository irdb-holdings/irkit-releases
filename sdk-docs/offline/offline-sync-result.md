---
title: "OfflineSyncResult"
description: "What prepopulateOfflineData reports when a sync finishes"
order: 24
---

Sealed type passed to the `onResult` callback of `prepopulateOfflineData`. Exactly four cases.

| Case           | Meaning                                                           | Payload                                                                                                           |
| -------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `Success`      | Collection synced.                                                | `summary: String` — short human-readable download summary; `stats: IROfflineSyncStats` — the counts ([fields](offline-api.md#irofflinesyncstats)) |
| `Skipped`      | No sync ran — cache still fresh, or a sync was already in flight. | `minutesSinceLastSync: Long` — age of the cached collection (`-1` if it never synced / one was already in flight) |
| `NotAvailable` | Offline is off (`IRKit.offlineEngineEnabled` is `false`) or the engine is not in this build; `IRKit.offlineEngineStatus` says which. | _(none)_ |
| `Failed`       | Sync attempted but failed or was aborted (no network, server error, `clearOfflineCache()` during the sync, etc.). | `message: String` |

## Kotlin

```kotlin
when (result) {
    is OfflineSyncResult.Success -> {
        // result.summary, result.stats.totalLocalRecords
    }
    is OfflineSyncResult.Skipped -> {
        // result.minutesSinceLastSync
    }
    is OfflineSyncResult.NotAvailable -> {
        // Offline is off, or the engine is not in this build
    }
    is OfflineSyncResult.Failed -> {
        // result.message
    }
}
```

## Java

```java
if (result instanceof OfflineSyncResult.Success) {
    OfflineSyncResult.Success success = (OfflineSyncResult.Success) result;
    String summary = success.getSummary();
    int records = success.getStats().getTotalLocalRecords();
} else if (result instanceof OfflineSyncResult.Skipped) {
    long minutes = ((OfflineSyncResult.Skipped) result).getMinutesSinceLastSync();
} else if (result instanceof OfflineSyncResult.NotAvailable) {
    // Offline is off, or the engine is not in this build
} else if (result instanceof OfflineSyncResult.Failed) {
    String message = ((OfflineSyncResult.Failed) result).getMessage();
}
```

> **Note:** Treat both `Success` and a healthy `Skipped` (collection already on device) as “ready for offline scanning.” Treat `NotAvailable` and `Failed` as “do not rely on offline recognition yet.”
