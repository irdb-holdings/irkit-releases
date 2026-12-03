---
title: "IRCreditsView"
description: "A credits screen listing the open-source components IRKit ships, with their license notices"
---

A credits screen listing the open-source components IRKit ships, with their license notices.

```swift
@MainActor struct IRCreditsView
```

## Overview

Push it from your settings or legal screen, or present it as a sheet with `.irCreditsSheet(isPresented:additionalAttributions:)`. Each component expands to its full notice. It needs no navigation container of its own.

```swift
NavigationLink("Open-Source Licenses") {
    IRCreditsView()
}
```

From UIKit, wrap it: `UIHostingController(rootView: IRCreditsView())`.

## Initializers

### init(additionalAttributions:)

Creates the credits screen.

```swift
@MainActor init(additionalAttributions: [IRAttribution] = [])
```

**Parameters**

- `additionalAttributions`: Components your app ships next to IRKit (an offline recognition engine, for example), listed after IRKit’s own.
