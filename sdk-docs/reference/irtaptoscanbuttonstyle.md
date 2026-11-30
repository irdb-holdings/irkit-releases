---
title: "IRTapToScanButtonStyle"
description: "Look and placement of the built-in “SCAN WITH IRCODE” button that IRTapToScanView can show over the host’s player"
---

Look and placement of the built-in “SCAN WITH IRCODE” button that [`IRTapToScanView`](irtaptoscanview.md) can show over the host’s player.

```swift
struct IRTapToScanButtonStyle
```

## Overview

Pass a style as the view’s `scanButton` parameter to turn the button on; leave it `nil` (the default) when the host provides its own trigger. The defaults draw a dark pill with “SCAN WITH”, the IRCODE scan mark and the IRCODE wordmark, `16` points from the top and trailing edges of the safe area.

```swift
IRTapToScanView(isActive: $isScanActive,
                captureFrame: { player.currentFrame() },
                scanButton: .default)

var style = IRTapToScanButtonStyle.default
style.leadingText = "SHOP WITH"
style.padding = EdgeInsets(top: 24, leading: 24, bottom: 24, trailing: 24)
```

## Initializers

### init(leadingText:trailingText:icon:showsIcon:alignment:padding:contentPadding:backgroundColor:foregroundColor:iconAccentColor:cornerRadius:fontSize:fontWeight:tracking:iconSize:itemSpacing:accessibilityLabel:)

Creates a style. Every parameter defaults to the stock IRCODE button.

```swift
init(leadingText: String = "SCAN WITH", trailingText: String = "IRCODE", icon: Image? = nil, showsIcon: Bool = true, alignment: Alignment = .topTrailing, padding: EdgeInsets = EdgeInsets(top: 16, leading: 16, bottom: 16, trailing: 16), contentPadding: EdgeInsets = EdgeInsets(top: 5, leading: 12, bottom: 5, trailing: 12), backgroundColor: Color = Color(.sRGB, red: 0x12 / 255, green: 0x12 / 255, blue: 0x1A / 255, opacity: 0xE6 / 255), foregroundColor: Color = .white, iconAccentColor: Color? = nil, cornerRadius: CGFloat? = nil, fontSize: CGFloat = 12, fontWeight: Font.Weight = .bold, tracking: CGFloat = 0.4, iconSize: CGFloat = 18, itemSpacing: CGFloat = 6, accessibilityLabel: String = "Scan with IRCODE")
```

## Instance Properties

### accessibilityLabel

What VoiceOver reads for the button. Default `"Scan with IRCODE"`.

```swift
var accessibilityLabel: String
```

### alignment

Where the button sits over the view. Default `.topTrailing`.

```swift
var alignment: Alignment
```

### backgroundColor

The button’s fill. Default a dark, slightly translucent grey.

```swift
var backgroundColor: Color
```

### contentPadding

Space between the button’s edge and its content. Default `5` vertical, `12` horizontal.

```swift
var contentPadding: EdgeInsets
```

### cornerRadius

Corner radius of the button. `nil` (the default) makes it a capsule.

```swift
var cornerRadius: CGFloat?
```

### fontSize

Size of the text, in points. The wordmark scales with it. Default `12`.

```swift
var fontSize: CGFloat
```

### fontWeight

Weight of the text. Default `.bold`.

```swift
var fontWeight: Font.Weight
```

### foregroundColor

Color of the text, the mark and the wordmark. Default `.white`.

```swift
var foregroundColor: Color
```

### icon

Replaces the IRCODE scan mark. It is drawn at [`iconSize`](irtaptoscanbuttonstyle.md#iconsize) and tinted with [`foregroundColor`](irtaptoscanbuttonstyle.md#foregroundcolor). `nil` (the default) draws the IRCODE mark.

```swift
var icon: Image?
```

### iconAccentColor

Color of the upright bar inside the IRCODE mark. `nil` (the default) cuts the bar out of the mark so [`backgroundColor`](irtaptoscanbuttonstyle.md#backgroundcolor) shows through.

```swift
var iconAccentColor: Color?
```

### iconSize

Width and height of the mark, in points. Default `18`.

```swift
var iconSize: CGFloat
```

### itemSpacing

Space between the text, the mark and the wordmark. Default `6`.

```swift
var itemSpacing: CGFloat
```

### leadingText

Text before the mark. Empty hides it. Default `"SCAN WITH"`.

```swift
var leadingText: String
```

### padding

Distance from the edges of the screen’s safe area (clear of the status bar, the Dynamic Island and the home indicator, even when the host’s player ignores the safe area), applied on the sides [`alignment`](irtaptoscanbuttonstyle.md#alignment) places the button against. Default `16` on every side.

```swift
var padding: EdgeInsets
```

### showsIcon

Whether the mark (or [`icon`](irtaptoscanbuttonstyle.md#icon)) is shown. Default `true`.

```swift
var showsIcon: Bool
```

### tracking

Letter spacing of the text, in points. Default `0.4`.

```swift
var tracking: CGFloat
```

### trailingText

Text after the mark. `"IRCODE"` (the default) draws the IRCODE wordmark rather than text; any other value is set in the button’s font, and an empty string hides it.

```swift
var trailingText: String
```

## Type Properties

### default

The stock IRCODE button: top-trailing, a dark pill with “SCAN WITH”, the IRCODE mark and the IRCODE wordmark.

```swift
static let `default`: IRTapToScanButtonStyle
```
