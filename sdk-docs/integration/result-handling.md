---
title: "Result Handling"
description: "React to matches, intercept link and product taps, and draw your own result cards"
order: 6
---

`IRKitLens` shows a result card for every match. These parameters let your app react to the match, take over the result UI, open links itself, or draw the card's content.

## Matches: onIRCodeRecognized

```kotlin
IRKitLens(
    irEngine = irEngine,
    onIRCodeRecognized = { image: ImageModelShared ->
        showMyResult(image)
        true // hide IRKit's result UI for this match
    },
)
```

- Called on the main thread with the [`ImageModelShared`](../models/imagemodel-shared.md) of the match, once its details have loaded.
- Called for live scanning and for a capture with the shutter.
- Called once per IRCODE per match cycle: again only after the IRCODE left view or another one was recognized.
- Return `true` to hide all of IRKit's result UI for that match (result cards, a page IRKit would open on its own, the capture details sheet) and show your own. Return `false` to let IRKit show it as well.
- The scan is recorded in IRCODE's statistics either way.

Same as `onIRCodeRecognized` on iOS.

### Pausing Live+ Behind Your Own UI

When `onIRCodeRecognized` returns `true` and your app covers the lens with its own screen or sheet, Live+ keeps scanning behind it. Bind `pausesLiveScanning` to that UI to stop it:

```kotlin
var selected by remember { mutableStateOf<ImageModelShared?>(null) }

IRKitLens(
    irEngine = irEngine,
    onIRCodeRecognized = { image -> selected = image; true },
    pausesLiveScanning = selected != null,
)
selected?.let { image ->
    MyDetailSheet(image, onDismiss = { selected = null })
}
```

While `pausesLiveScanning` is `true`, Live+ sends no frames for recognition, as it does while a result card is expanded; the camera preview keeps running and capture-button captures are unaffected. A live match still in flight when the pause starts is dropped: it never reaches `onIRCodeRecognized` and shows no card. IRKit's own compressed result card comes down when the pause starts (an expanded card stays), and [`lastSeenImageShared`](#watching-the-last-match) keeps the last match through the pause. Set back to `false`, Live+ resumes and forgets the last match, so the IRCODE still in view is reported again. Same name and behaviour as iOS `pausesLiveScanning`.

## Link and Product Taps

```kotlin
IRKitLens(
    irEngine = irEngine,
    onResultLinkTapped = { info: IRResultLinkTapInfo ->
        when (info.kind) {
            IRResultLinkTapInfo.Kind.PRODUCT -> { openInMyStore(info.url); true }
            else -> false // IRKit opens info.url
        }
    },
)
```

`onResultLinkTapped` is called for every link or product tap on a result card, after IRKit records the tap and before it navigates. Return `true` when you handled it (IRKit does not open it), `false` to let IRKit open it. It is also called before a page IRKit opens on its own: see [Pages IRKit Opens on Its Own](#pages-irkit-opens-on-its-own).

The type, `com.irdb.irkitui.IRResultLinkTapInfo`, is the one Tap2Scan uses too; its fields are listed under [Tap2ScanLens API › Link Taps](../tap2scan/tap2scanlens-api.md#link-taps). If you open the link yourself, open `info.url`: on a third-party website it already carries the scan's attribution (`irclid`, `irsid`).

| Tap                                     | `kind`         | `source`                                         |
| --------------------------------------- | -------------- | ------------------------------------------------ |
| A link chip or button on the card       | `LINK`         | `LINK_CHIP`, `CALL_TO_ACTION_BUTTON`             |
| The collapsed card of a scan-to-site    | `SCAN_TO_SITE` | `COLLAPSED_CARD_TAP`                             |
| A product                               | `PRODUCT`      | `PRODUCT_BUTTON`                                 |
| A row of the **Similar models** list    | `PRODUCT`      | `SIMILAR_PRODUCT` (`openInNewWindow == true`)    |

IRKit opens a web link in the in-app browser (Chrome Custom Tabs), except a link marked Open in Browser, which goes to the default browser; non-web links (`tel:`, `mailto:`, custom schemes) go to the app that handles them.

### Pages IRKit Opens on Its Own

Some matches open a page without a tap:

- **Live+**, with `autoLaunchScanToSite` on: an IRCODE whose scan-to-site link opens in a new window opens in a browser tab, with no card.
- **A capture** (the shutter): the IRCODE's on-scan link decides, whatever `autoLaunchScanToSite` says. A link marked Open in Browser, or one that is not a web address, opens in the default browser or the app that handles it, and the expanded result card waits underneath for the user's return. A link with private details opens in the in-app browser, with no card. As on iOS.

IRKit asks your app twice before it opens such a page:

1. `onIRCodeRecognized` runs first. Return `true` and nothing opens.
2. Then `onResultLinkTapped` runs, with `kind` `SCAN_TO_SITE`, `source` `CALL_TO_ACTION_BUTTON`, and `info.url` carrying the scan's attribution and its `clickID`. Return `true` to open `info.url` yourself: IRKit opens nothing and shows no card. Return `false` and IRKit opens the page.

A handler that returns `true` for every tap therefore also receives these pages, and has to open them itself. An app with neither callback sees the pages open as described above. The Live+ case asks `onResultLinkTapped` on Android only: on iOS, Live+ shows the site inside its expanded card and opens no page outside it.

### Similar Models

When an IRCODE is a retail product with near-identical models, the expanded result card lists up to 8 **Similar models** under its details or products, each with photo, title and price. A tap opens that product's page in the external browser, after `onResultLinkTapped`. Cards without similar products are unchanged.

## Custom Result Cards

Draw the content of the collapsed (preview) and expanded (detail) card yourself, from the match:

```kotlin
IRKitLens(
    irEngine = irEngine,
    previewCard = { image -> MyPreviewRow(image) },
    detailCard = { image -> MyDetail(image) },
)
```

IRKit keeps the card around your content: its colors, border, grip and position, the close (X) button, the tap that expands it, the landscape panel and all of its analytics. Either slot can be used alone.

- **`previewCard`** replaces the thumbnail, title and subtitle. It shows once the match's details load; IRKit's placeholder shows until then.
- **`detailCard`** replaces the products, links, metadata and microsite. With it, a tap on the preview always expands into your detail, whatever the card type, and a capture expands straight into it.
- Links inside your content are yours: `onResultLinkTapped` does not see them.
- A scan-to-site that `autoLaunchScanToSite` opens still shows the site, not your detail.

Same as `.previewCard {}` / `.detailCard {}` on iOS.

## A Result Card Outside the Lens

`IRResultCardPreview` draws IRKit's own result card anywhere in your Compose UI, for a result from the lens, [headless recognition](headless-recognition.md) or `IRKit.fetchIRCode`:

```kotlin
IRResultCardPreview(
    image = image,           // ImageModelShared
    modifier = Modifier.fillMaxWidth(),
    expanded = false,        // true: the full card with details, links, products and microsite
    onResultLinkTapped = { info -> false },
)
```

You draw the surface around it and decide its size and placement. Link taps behave as in the lens. Pass the `ImageModelShared` IRKit gave you: a copy made with `copy()` carries no card content and draws nothing. iOS `IRResultCardPreview`.

## Watching the Last Match

`IRKit.getInstance().getImageRecognitionObserver().lastSeenImageShared` is a `StateFlow<ImageModelShared?>` of the most recent match.
