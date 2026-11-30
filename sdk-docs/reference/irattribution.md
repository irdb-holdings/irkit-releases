---
title: "IRAttribution"
description: "A third-party component and the license notice that must ship with it"
---

A third-party component and the license notice that must ship with it.

```swift
struct IRAttribution
```

## Overview

IRKit’s own list is [`attributions`](irvision.md#attributions). Show it in your app’s credits or legal screen, either with [`IRCreditsView`](ircreditsview.md) or in your own UI. Create values of your own to list components your app adds next to IRKit’s, such as an offline recognition engine, through [`init(additionalAttributions:)`](ircreditsview.md#initadditionalattributions).

## Initializers

### init(name:version:license:url:licenseText:)

Creates an attribution for a component your app ships.

```swift
init(name: String, version: String? = nil, license: String, url: URL? = nil, licenseText: String)
```

**Parameters**

- `name`: The component’s name.
- `version`: The version the notice was made for, if any.
- `license`: The license’s SPDX identifier, such as `"MIT"`.
- `url`: Where the component’s source is published.
- `licenseText`: The full notice: the copyright line and the license text.

## Instance Properties

### id

The component’s name.

```swift
var id: String { get }
```

### license

The license’s SPDX identifier, such as `"MIT"` or `"Apache-2.0"`.

```swift
let license: String
```

### licenseText

The full notice to reproduce: the copyright line and the license text.

```swift
let licenseText: String
```

### name

The component’s name, such as `"ProgressHUD"`.

```swift
let name: String
```

### url

Where the component’s source is published.

```swift
let url: URL?
```

### version

The version the notice was made for, or `nil` when it does not apply.

```swift
let version: String?
```
