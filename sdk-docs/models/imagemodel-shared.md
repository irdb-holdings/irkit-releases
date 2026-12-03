---
title: "ImageModelShared"
description: "The client-facing description of a matched image"
order: 9
---

`com.irdb.irkit.shared.ImageModelShared` is the client-facing description of a matched image. Every recognition API hands it to you directly: [`IRKitLens(onIRCodeRecognized = …)`](../components/irkitlens-overview.md), [`Tap2ScanLens.setOnImageRecognized`](../tap2scan/tap2scanlens-api.md), and the headless `IRKit.identifyImage` / `IRKit.fetchIRCode`.

```kotlin
onIRCodeRecognized = { shared ->
    Log.d(TAG, shared.title ?: shared.previewTitle)
    shared.products.forEach { product ->
        Log.d(TAG, "${product.title} → ${product.linkToFollow}")
    }
    false // also let IRKit show its result card; true hides it
}
```

You can also observe the last match as a flow:

```kotlin
IRKit.getInstance().getImageRecognitionObserver().lastSeenImageShared  // StateFlow<ImageModelShared?>
```

`null` means no recognition yet; a non-null value is always a real match.

## Fields

| Field                         | Type                      | Description                                                                                                                                                                                                         |
| ----------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `imageID`                     | `String`                  | Unique image id                                                                                                                                                                                                     |
| `previewTitle`                | `String`                  | Short title for lists / cards                                                                                                                                                                                       |
| `previewSubTitle`             | `String`                  | Short subtitle                                                                                                                                                                                                      |
| `title`                       | `String?`                 | Full title when present                                                                                                                                                                                             |
| `subtitle`                    | `String?`                 | Subtitle when present                                                                                                                                                                                               |
| `imageDescription`            | `String?`                 | Longer description                                                                                                                                                                                                  |
| `displayUrl`                  | `String?`                 | Display image URL                                                                                                                                                                                                   |
| `tags`                        | `List<String>`            | Tags                                                                                                                                                                                                                |
| `products`                    | `List<ProductLinkShared>` | Linked [products](product-model.md) when present; often empty                                                                                                                                                       |
| `category`                    | `String?`                 | Category when present                                                                                                                                                                                               |
| `artistName`                  | `String?`                 | Artist (art cards)                                                                                                                                                                                                  |
| `firstName` / `lastName`      | `String?`                 | Contact name                                                                                                                                                                                                        |
| `company` / `jobTitle`        | `String?`                 | Contact org                                                                                                                                                                                                         |
| `email` / `phone` / `address` | `String?`                 | Contact details                                                                                                                                                                                                     |
| `campaignID`                  | `Int`                     | Campaign id                                                                                                                                                                                                         |
| `campaignName`                | `String`                  | Campaign name                                                                                                                                                                                                       |
| `collectionName`              | `String`                  | Collection the image belongs to; `""` when unknown                                                                                                                                                                  |
| `micrositeURL`                | `String?`                 | The IRCODE's microsite: the first link flagged to open on scan that is a normal web link (not opened in a new window, not private details), with `https://` added when it has no scheme. `null` when there is none. |
| `primaryLanguage`             | `String?`                 | Language of the IRCODE's primary metadata, lowercase BCP 47 (`en` when the IRCODE never set one). `null` when the request asked for no metadata language                                                           |
| `languages`                   | `List<String>`            | Every language the IRCODE can be shown in, primary first. Empty when the request asked for no metadata language                                                                                                    |
| `servedLanguage`              | `String?`                 | The language served: the most preferred of your [`preferredMetadataLanguages`](../getting-started/initialize.md) the IRCODE has, else its primary language. `null` when the request asked for no metadata language |

Not every field is filled for every card type. Read what you need; treat nullables as optional.

### Microsite URL and Attribution

For a match from the headless recognition API (`IRKit.identifyImage`), `micrositeURL` already carries the scan's attribution: pairing parameters on an ircode.tv microsite, `irclid` and `irsid` on any other site. Open it as returned, so a later conversion joins back to the scan. For a match from `IRKitLens` or Tap2Scan it is the plain link; when the user taps a link on a result card, open the attributed `url` from [`IRResultLinkTapInfo`](../tap2scan/tap2scanlens-api.md#link-taps) instead.

## Analytics

`ImageModelShared` implements `com.irdb.analytics.IRAnalyticsImageRepresentable`, so you can pass a match as the `image` of an event your app sends with `AnalyticsService.trackEvent`.

## ImageModel

`com.irdb.irkit.ImageModel` is the type a few older entry points still carry (`IRKitLens(onImageTapForFullDetails = …)` and `IRKit.getInstance().getImageRecognitionObserver().lastSeenImage`). It is opaque: it exposes only `imageId`, `title`, `description`, `displayImageUrl`, `campaignId` and `campaignName`. Convert it with `imageModel.toShared()` for everything else, and prefer `lastSeenImageShared` to `lastSeenImage`.
