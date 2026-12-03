---
title: "Offline Troubleshooting"
description: "Common offline issues and their fixes"
order: 25
---

## Lens Finds Nothing While Offline

- Confirm a sync completed with `Success` (or `Skipped` after a prior success) **before** opening the lens.
- Do not open the lens during the first sync — wait for the callback.
- If the device never synced successfully, there is no local collection to match against. `IRKit.isOfflineRecognitionAvailable()` returns `true` only when the engine is ready and the collection is not empty.
- Confirm offline is still on (`IRKit.offlineEngineEnabled`).

## `OfflineSyncResult.NotAvailable`

Read `IRKit.offlineEngineStatus`:

- `NotEnabled` — your app has not turned offline on. Set `IRKit.offlineEngineEnabled = true` after `IRKit.initialize` (Java: `IRKit.Companion.setOfflineEngineEnabled(true)`), then sync again. Offline recognition is off by default.
- `Unavailable(NOT_INTEGRATED)` — the on-device engine is not in your build (`IRKit.isOfflineEngineAvailable` is `false`). Check that your build resolves every IRKit artifact at the same version and does not exclude transitive dependencies.
- `Unavailable(PREFLIGHT_FAILED)` — the engine could not start on this device. Offline recognition is not available there; the lens keeps working online.

## Setting `offlineEngineEnabled` Throws `IllegalStateException`

It was set before `IRKit.initialize`. Initialize first; the choice is stored, so later launches apply it during `initialize`.

## `OfflineSyncResult.Failed`

- A `clearOfflineCache()` call during the sync aborts it and reports `Failed`; sync again.
- Confirm the device is online (Wi-Fi preferred).
- Confirm `IRKit.initialize` already succeeded with a valid key.
- Show `Failed.message` to the user and offer Retry.
- Keep the open-lens control disabled for offline use until a later sync succeeds.

## Sync Always Returns `Skipped`

That usually means the local collection is still within the resync window, `IRKit.offlineResyncWindowMinutes` (default 30), or a sync is already running (`IRKit.offlineSyncState.value.isSyncing`). For a forced refresh, call with `force = true`, or shorten the window.

## Java Callback Compile / Runtime Issues

Return `kotlin.Unit.INSTANCE` from the Java lambdas passed to `prepopulateOfflineData`. The `suspend` members (`setOfflineEngineEnabled` with a status, `isOfflineRecognitionAvailable`, `clearOfflineCache`, `recognizeOffline`) cannot be called from Java directly; see [Enable and Status](enable-and-status.md#from-java).

## Initialize / Permissions Failures

Sync needs a successful `IRKit.initialize` (a non-blank subscription key and company identifier); the lens also needs the camera and location permissions. Fix those first with [Initialize IRKit](../getting-started/initialize.md) and [Troubleshooting](../help/troubleshooting.md).

## Need Library Version for Support

Use `IRKitUI.getBuildInfo()` or your sample’s `BuildConfig.IRKIT_VERSION`.
