---
title: "Offline Glossary"
description: "Terms used in the offline docs"
order: 26
---

| Term                       | Meaning                                                                                            |
| -------------------------- | -------------------------------------------------------------------------------------------------- |
| Offline mode               | Recognize IRCODEs with no network by matching against a collection previously synced to the device |
| Offline toggle             | `IRKit.offlineEngineEnabled`: whether your app uses offline recognition; off by default, stored on the device |
| Engine status              | `IRKit.offlineEngineStatus`: `NotEnabled`, `Ready` or `Unavailable(reason)`                        |
| Sync / prepopulate         | Download or refresh the on-device IRCODE collection via `prepopulateOfflineData`                   |
| `OfflineSyncResult`        | Sealed result: Success, Skipped, NotAvailable, or Failed                                           |
| `force`                    | When `true`, always attempt a sync; when `false`, skip if the local collection is still fresh      |
| Resync window              | `IRKit.offlineResyncWindowMinutes` (default 30): period after a successful sync during which a non-forced call returns `Skipped` |
| Sync state                 | `IRKit.offlineSyncState`: whether a sync runs, and the last sync's date and stats                  |
| IRKitLens                  | Compose scanner UI where the camera lives — same host pattern online or offline                    |
| IRCODE collection          | The set of recognizable assets available to your account after sync                                |
| API key / subscription key | Credential passed to `IRKit.initialize` in `IRKitConfiguration`                                    |
