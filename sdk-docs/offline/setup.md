---
title: "Setup"
description: "What to set up before a device can recognize offline"
order: 16
---

Three steps: initialize IRKit, turn offline recognition on, then run a sync while online before showing the lens.

## 1. Initialize IRKit

Use the same initialize call as a normal integration, with your IRKit-issued subscription / API key and company identifier:

```kotlin
IRKit.initialize(
    context,
    IRKitConfiguration(
        subscriptionKey = BuildConfig.IRKIT_SUBSCRIPTION_KEY,
        analyticsCompany = "your-company-id",
    ),
)
```

```java
IRKit.Companion.initialize(
        getApplicationContext(),
        new IRKitConfiguration(BuildConfig.IRKIT_SUBSCRIPTION_KEY, "your-company-id"));
```

The subscription key and company identifier must not be blank, and the lens still needs the camera and location permissions. See [Initialize IRKit](../getting-started/initialize.md) for the full host pattern.

> **Note:** For offline apps, initialize early enough that you can finish a sync **before** the user opens the lens (for example on the screen before the camera, or right after the user grants permissions). Do not open `IRKitLens` until sync has completed.

## 2. Turn Offline Recognition On

Offline recognition is **off by default**. Turn it on once, after `initialize`:

```kotlin
IRKit.offlineEngineEnabled = true
```

```java
IRKit.Companion.setOfflineEngineEnabled(true);
```

Setting the property stores the choice on the device (it holds across launches and is applied by the next `initialize`) and starts the on-device engine in the background. Setting it before `initialize` throws `IllegalStateException`.

To find out whether the engine actually started, use the suspending form, which returns the resulting [status](enable-and-status.md#engine-status):

```kotlin
lifecycleScope.launch {
    val status = IRKit.setOfflineEngineEnabled(true)
    if (status is IROfflineEngineStatus.Unavailable) {
        // e.g. switch a settings toggle back off and explain why
    }
}
```

See [Enable and Status](enable-and-status.md) for the status values and how to observe them.

## 3. Run a Sync

A single call downloads (or refreshes) the on-device IRCODE collection:

```kotlin
IRKit.getInstance().prepopulateOfflineData { result ->
    // result: OfflineSyncResult — on the main thread when a sync ran; NotAvailable and Skipped
    // arrive at once, on the calling thread
    // e.g. enable the "open lens" button here
}
```

### Java

```java
IRKit.Companion.getInstance().prepopulateOfflineData(false, result -> {
    // Handle OfflineSyncResult (main thread when a sync ran; NotAvailable and Skipped on this thread)
    return kotlin.Unit.INSTANCE;
});
```

> **Caution:** **Java callback:** The Kotlin lambda returns `Unit`. From Java, return `kotlin.Unit.INSTANCE` from the callback.

You can call `prepopulateOfflineData` right after turning offline on: the sync waits for the engine to start.

## What Sync Needs

- `IRKit.initialize(...)` must have succeeded first.
- Offline recognition must be on (`IRKit.offlineEngineEnabled`); otherwise the result is `NotAvailable`.
- The device must be online to download the collection.
- Wi-Fi is strongly preferred (the collection can be sizable).

## Then Open the Lens

Host `IRKitLens` as usual. After a successful or skipped sync (cache already fresh), the lens can recognize against the local collection even with no network.
