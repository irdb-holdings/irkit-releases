---
title: "IRBuildInfo"
description: "Version and build information for the IRKit framework your app links"
---

Version and build information for the IRKit framework your app links.

```swift
struct IRBuildInfo
```

## Overview

Read it from [`buildInfo`](irvision.md#buildinfo). Include it in support requests and diagnostics so a report names the exact IRKit release.

```swift
let info = IRVision.buildInfo
print(info)   // IRKit 26.24.0 (1), production
```

## Instance Properties

### buildNumber

The framework’s build number (`CFBundleVersion`).

```swift
let buildNumber: String
```

### description

A one-line summary, such as `IRKit 26.24.0 (1), production`.

```swift
var description: String { get }
```

### environment

The environment passed to [`configure(with:)`](irvision.md#configurewith), or `nil` before IRKit is configured.

```swift
let environment: IREnvironment?
```

### sdkVersion

The IRKit release version, such as `"26.24.0"`.

```swift
let sdkVersion: String
```

#### Discussion

The same value as [`sdkVersion`](irvision.md#sdkversion): the release tag of `irkit-releases` and the version your `Package.swift` pins.
