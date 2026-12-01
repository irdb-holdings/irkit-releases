---
title: "Enable and Status"
description: "Turn offline recognition on or off, and read whether it can run"
order: 17
---

Your app decides whether offline recognition is on. The choice is stored on the device, so a settings switch you show the user keeps its position across launches. All of these members are on the `IRKit` companion (Java: `IRKit.Companion`).

## The Toggle

| API                                                   | Description                                                                                                                                                                                          |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `var offlineEngineEnabled: Boolean`                   | The stored toggle; `false` by default and before `initialize`. Setting it stores the choice and starts or stops the engine in the background. Setting it before `initialize` throws `IllegalStateException`. |
| `suspend fun setOfflineEngineEnabled(enabled): IROfflineEngineStatus` | Same, and returns the resulting status once the engine has started or stopped. Throws `IllegalStateException` before `initialize`.                                                         |

While offline recognition is on, the lens recognizes with the on-device collection whenever the device has no internet, and [`prepopulateOfflineData`](syncing.md) can download the collection. While it is off, the lens recognizes online only and a sync returns `NotAvailable`.

Turning it off keeps the synced collection on the device; call [`clearOfflineCache()`](clear-and-recognize.md) to delete it.

### A Settings Switch

```kotlin
offlineSwitch.isChecked = IRKit.offlineEngineEnabled
offlineSwitch.setOnCheckedChangeListener { switch, isChecked ->
    lifecycleScope.launch {
        val status = IRKit.setOfflineEngineEnabled(isChecked)
        if (isChecked && status is IROfflineEngineStatus.Unavailable) {
            switch.isChecked = false // calls this listener again, which turns the toggle back off
        }
    }
}
```

## Engine Status

`val offlineEngineStatus: StateFlow<IROfflineEngineStatus>` is `NotEnabled` until `initialize`, then follows the toggle and the on-device engine.

| Value                                                    | Meaning                                                              |
| -------------------------------------------------------- | -------------------------------------------------------------------- |
| `IROfflineEngineStatus.NotEnabled`                       | The toggle is off; recognition stays online                          |
| `IROfflineEngineStatus.Ready`                            | The engine is in the build, started, and ready                       |
| `IROfflineEngineStatus.Unavailable(reason)`              | Offline is on but cannot run, for `reason`                           |
| `IROfflineEngineUnavailableReason.NOT_INTEGRATED`        | The on-device engine is not part of this build                       |
| `IROfflineEngineUnavailableReason.PREFLIGHT_FAILED`      | The engine is in the build but could not be started on this device   |

### Observe It

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        IRKit.offlineEngineStatus.collect { status ->
            offlineLabel.text = when (status) {
                IROfflineEngineStatus.NotEnabled -> "Offline off"
                IROfflineEngineStatus.Ready -> "Offline ready"
                is IROfflineEngineStatus.Unavailable -> "Offline unavailable (${status.reason})"
            }
        }
    }
}
```

From Java, read the current value with `IRKit.Companion.getOfflineEngineStatus().getValue()`.

## Availability Checks

| API                                           | Description                                                                                       |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `val isOfflineEngineAvailable: Boolean`       | The on-device engine is in this build. Does not depend on the toggle                               |
| `suspend fun isOfflineRecognitionAvailable(): Boolean` | Offline matching can run right now: the status is `Ready` and the on-device collection is not empty |

```kotlin
lifecycleScope.launch {
    openLensButton.isEnabled = IRKit.isOfflineRecognitionAvailable()
}
```

## From Java

The suspending members (`setOfflineEngineEnabled(enabled)` returning a status, `isOfflineRecognitionAvailable()`, `clearOfflineCache()`, `recognizeOffline(bitmap)`) are Kotlin `suspend` functions and are awkward to call from Java. Use the plain members (`IRKit.Companion.setOfflineEngineEnabled(true)` sets the toggle, `getOfflineEngineStatus().getValue()`, `isOfflineEngineAvailable()`), or wrap the suspending ones in a small Kotlin helper in your app:

```kotlin
// OfflineHelper.kt in your app
object OfflineHelper {
    @JvmStatic
    fun isOfflineRecognitionAvailable(callback: java.util.function.Consumer<Boolean>) {
        MainScope().launch { callback.accept(IRKit.isOfflineRecognitionAvailable()) }
    }
}
```
