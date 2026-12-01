---
title: "Offline Recognition"
description: "Recognize IRCODES with no network, from a collection synced to the device ahead of time"
order: 14
---

Offline mode lets `IRKitLens` recognize images **without a network connection**. The device keeps a local copy of your IRCODE collection and matches against it on-device — ideal for arenas, stadiums, backstage areas, and other venues with poor or no connectivity.

> **Caution:** **The one rule:** Turn offline on, sync, then open the lens. Offline recognition only uses what has already been synced to the device.

## At a Glance

1. Initialize IRKit with your `IRKitConfiguration` as usual.
2. Turn offline recognition on: `IRKit.offlineEngineEnabled = true`. It is **off by default**, and the choice is stored on the device.
3. While online (Wi-Fi preferred), call `prepopulateOfflineData` and wait for the result.
4. Then open `IRKitLens` — recognition works even if the phone has no signal.
5. The lens then automatically switches between the network and the on-device collection any time connectivity changes — see [Automatic Switching](automatic-switching.md).

## Quick Checklist

- Initialize IRKit with your subscription key and company identifier.
- Set `IRKit.offlineEngineEnabled = true` (or call `setOfflineEngineEnabled(true)` to get the resulting status).
- Sync offline data while online (Wi-Fi preferred) **before** opening the lens.
- Wait for the sync callback (or watch `IRKit.offlineSyncState`) before enabling the lens.

## The Offline API

All of it lives on the `IRKit` companion (Java: `IRKit.Companion`), except the sync call, which is on `IRKit.getInstance()`.

| API                                                          | Purpose                                                               |
| ------------------------------------------------------------ | --------------------------------------------------------------------- |
| `offlineEngineEnabled` / `setOfflineEngineEnabled(enabled)`  | Turn offline recognition on or off for this app (persisted)           |
| `offlineEngineStatus`                                        | [`IROfflineEngineStatus`](enable-and-status.md#engine-status): not enabled, ready, or unavailable |
| `isOfflineEngineAvailable` / `isOfflineRecognitionAvailable()` | Whether the engine is in the build / whether offline matching can run now |
| `getInstance().prepopulateOfflineData(force, onProgress, onResult)` | Download / refresh the on-device collection, with progress    |
| `offlineSyncState`                                           | Whether a sync is running, and the last sync's date and stats          |
| `offlineResyncWindowMinutes`                                 | How long a synced collection counts as fresh (default 30)              |
| `clearOfflineCache()`                                        | Delete the on-device collection (for example on sign-out)              |
| `recognizeOffline(bitmap)`                                   | Match one still against the on-device collection only                  |

The full signatures are on the [Offline API](offline-api.md) page.

## Related Docs

For Maven setup, initialize timing for the lens host, and `IRKitLens` parameters, see [Getting Started](../getting-started/maven-and-aars.md) and [Integration](../integration/irkitlens-activity.md).
