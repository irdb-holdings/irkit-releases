---
title: "IRKitLens Overview"
description: "IRKitLens, the drop-in Compose scanner from irkit-ui"
order: 7
---

`IRKitLens` is the drop-in Compose scanner UI from `irkit-ui`. **This is where the camera lives.** When you place `IRKitLens` on screen, it owns the live camera preview, drives recognition through your `IREngine`, and presents match results. You do not build or manage a separate CameraX / camera Activity for scanning.

> **Note:** Host `IRKitLens` full screen in your lens Activity. The library opens and runs the camera inside that composable; your app supplies the engine, layout, and optional callbacks.

## How It Scans

The lens scans continuously (Live+): point the camera at an IRCODE and its result card appears. For manual capture, add a shutter with `showCaptureButton = true`: a tap captures one photo, shows its result and returns to live scanning. There is no separate Snapshot mode and no mode selector.

## What You Provide

- An [`IREngine`](../reference/irkit-api.md#irengine) (required): `IREngine(context)` after `IRKit.initialize`
- Optional callbacks for matches, link and product taps, frame quality and camera errors
- Optional content for the result cards ([custom cards](../integration/result-handling.md#custom-result-cards))
- Layout `Modifier` (typically `Modifier.fillMaxSize()`)

## What the Library Handles

- The camera session and live preview (inside `IRKitLens`)
- Recognition against the backend, or the on-device catalog when [offline recognition](../offline/index.md) is on
- Result cards, including the expanded card's links, products and similar products
- Opening links in the in-app browser, unless you [handle them yourself](../integration/result-handling.md#link-and-product-taps)

## Next

- [Parameter reference](irkitlens-parameters.md)
- [Result Handling](../integration/result-handling.md)
- [Camera Controls and Feedback](../integration/camera-controls.md)
- [Callback reference](../reference/callback-reference.md)
- [Hosting pattern](../integration/irkitlens-activity.md)
