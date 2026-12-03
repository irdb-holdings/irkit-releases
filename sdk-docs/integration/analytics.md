---
title: "Analytics for Your App"
description: "Attach your user to IRKit's analytics, set the device ID, and record your own events"
order: 9
---

IRKit records scans, result views and link taps on its own. The `com.irdb:irkit-analytics` AAR lets your app attach its user to those events and record events of its own, with the same user, session, device and location fields. It mirrors `AnalyticsService` on iOS. Call everything here after [`IRKit.initialize`](../getting-started/initialize.md); events recorded earlier are dropped.

## Who the User Is

```kotlin
// Your account ID instead of the SDK's anonymous installation ID; null reverts.
IRKit.identifyUser("account-1234")

// Or attach a context the SDK reads on every event.
AnalyticsService.setHostContext(object : IRAnalyticsHostContext {
    override val userID: String get() = session.accountId   // blank: none
    override val userType: String get() = session.tier      // blank: "anonymous"
})
```

The `userID` sent with an event is the host context's, else the one from `identifyUser`, else the SDK's anonymous ID. The context is read each time an event is recorded, so values that change (sign-in, upgrade) need no second call. IRKit holds the context until you call `AnalyticsService.setHostContext(null)`.

## Device ID

`IRKit.setDeviceID(deviceID)` replaces `IRKitConfiguration.deviceID` from the next event; `null` or blank sends none.

## Your Own Events

```kotlin
AnalyticsService.trackEvent(
    AnalyticsEvent.ButtonPressed(
        buttonType = ButtonType.LINK,
        buttonSource = ButtonSource.IRCODE_VIEW,
        buttonTitle = "Buy tickets",
        image = image, // the ImageModelShared IRKit gave you
    )
)
```

`AnalyticsEvent` is a sealed class with five kinds. Durations are milliseconds (`Long`).

| Event           | Required fields                                                    | Sent as         |
| --------------- | ------------------------------------------------------------------ | --------------- |
| `Scan`          | `scanType`, `durationMs`, `matched`, `trackingId`                  | `scan`          |
| `View`          | `viewType`, `viewSource`, `durationMs`                             | `view`          |
| `ButtonPressed` | `buttonType`, `buttonSource`                                       | `buttonPressed` |
| `Link`          | `buttonType`, `image`, `scanTrackingID`, `linkToFollow`, `viewSource` | `link`       |
| `Status`        | `statusType`                                                       | `status`        |

The value types are enums in `com.irdb.analytics`: `ScanType`, `ViewType`, `ViewSource`, `ButtonType`, `ButtonSource`, `StatusType`. Pass the match as `image`: [`ImageModelShared`](../models/imagemodel-shared.md) implements `IRAnalyticsImageRepresentable`, so its ID, title, campaign and collection go out with the event. A `Status(StatusType.SESSION_STARTED)` starts a new analytics session.

## Java

```java
IRKit.Companion.identifyUser("account-1234");
AnalyticsService.INSTANCE.trackEvent(
        new AnalyticsEvent.Status(StatusType.SESSION_STARTED, null, null));
```
