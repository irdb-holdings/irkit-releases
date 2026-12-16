---
title: "Intercepting Result Links"
description: "Use onResultLinkTapped(_:) to take control of navigation when a user taps a link inside IRKit’s built-in result UI"
order: 4
---

Use [`onResultLinkTapped(_:)`](../reference/ircameraview.md#onresultlinktapped_) to take control of navigation when a user taps a link inside IRKit’s built-in result UI.

## Overview

IRKit can surface several tap targets from a recognized result:

- generic links
- scan-to-site actions
- product buttons

When a tap occurs, IRKit creates an [`IRResultLinkTapInfo`](../reference/irresultlinktapinfo.md) value and passes it to your handler.

IRKit analytics are still recorded before your handler runs.

## Return Value Semantics

Your handler returns a `Bool`:

- return `true` when your app handled the action and IRKit should stop
- return `false` when IRKit should continue with its default navigation

```swift
IRCameraView()
    .onResultLinkTapped { info in
        print(info.url)
        return true
    }
```

## Inspecting the Tap

[`IRResultLinkTapInfo`](../reference/irresultlinktapinfo.md) exposes the information host apps usually need:

- `kind`: whether the action came from a general link, scan-to-site action, or product
- `source`: where in the UI the tap happened. `.similarProduct` is a row in a result card's **Similar models** list (see [Similar products on result cards](camera-view.md#similar-products-on-result-cards)): `kind` is `.product`, `openInNewWindow` is `true`, and IRKit opens it in the external browser when you return `false`. `Source` can gain cases in later releases, so a `switch` over it needs `@unknown default`:

  ```swift
  switch info.source {
  case .similarProduct: openProductInApp(info.url)
  case .productButton: addToCart(info.url)
  case .linkChip, .callToActionButton, .collapsedCardTap: break
  @unknown default: break
  }
  ```
- `url`: the destination to open, with the scan’s attribution already added
- `urlString`: the destination as the IRCODE’s owner entered it, before attribution
- `clickID`: the click ID IRKit sent on this tap’s statistics event
- `title` and `icon`: presentation metadata when available
- `imageID`, `imagePreviewTitle`, and `imagePreviewSubtitle`: context about the recognized result

## Open `url`, Not `urlString`

When your app opens the destination itself, open `url`. IRKit has added the scan’s attribution to it: the pairing parameters on an ircode.tv microsite, and `irclid` and `irsid` on any other site. A purchase or sign-up on that site can then be joined back to the scan. `urlString` is the link as it was entered, without that attribution, so a conversion that follows from opening it can’t be joined to the scan. A link that isn’t a web link, such as `tel:` or `mailto:`, comes through in `url` unchanged.

Use `urlString` only to show or compare the original link, for example to recognize your own domain.

## Example: Present a Confirmation Dialog

The demo app intercepts result taps, stores the `IRResultLinkTapInfo`, and then decides whether to open the URL itself. It opens `url` and shows `urlString` in the dialog.

```swift
import SwiftUI
import IRKit

struct CameraScreen: View {
    @Environment(\.openURL) private var openURL

    @State private var pendingLinkTap: IRResultLinkTapInfo?
    @State private var showLinkDialog = false

    var body: some View {
        IRCameraView()
            .onResultLinkTapped { info in
                pendingLinkTap = info
                showLinkDialog = true
                return true
            }
            .confirmationDialog(
                "Link tapped",
                isPresented: $showLinkDialog,
                titleVisibility: .visible
            ) {
                if let url = pendingLinkTap?.url {
                    Button("Open manually") {
                        openURL(url)
                    }
                }

                Button("Cancel", role: .cancel) {}
            } message: {
                Text(pendingLinkTap?.urlString ?? "")
            }
    }
}
```

## Pages IRKit Opens on Its Own

A capture-button shot can open a page without a tap: the matched IRCODE's on-scan link, when it is marked to open in a new window, isn't a web link, or has private details (see [Auto-launching Scan-to-site](camera-view.md#auto-launching-scan-to-site)). IRKit asks your app twice before it opens such a page:

1. [`onIRCodeRecognized(_:)`](../reference/ircameraview.md#onircoderecognized_) runs first. Return `true` and nothing opens: IRKit sends no link or view event and shows no card, and the match stays in [`IRVision.lastRecognizedIRCode`](../reference/irvision.md#lastrecognizedircode).
2. Then `onResultLinkTapped(_:)` runs, with `kind` `.scanToSite`, `source` `.callToActionButton`, the page's `url` with its click ID, and the link's own `openInNewWindow` and `privateDetails`. Return `true` to open `info.url` yourself: IRKit opens nothing and shows no card. Return `false` and IRKit opens the page.

A handler that returns `true` for every tap therefore also receives these pages, and has to open them itself. An app with neither callback sees the pages open as before.

## Common Patterns

Typical host-app implementations include:

- opening `url` inside an in-app browser
- routing products into a native commerce experience
- showing a confirmation alert before leaving the app
- recording additional partner analytics
