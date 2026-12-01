---
title: "Product Models"
description: "The products some matched cards link to"
order: 10
---

Some matched cards include linked products; many do not. When a match has no products, the products list is empty and the user never sees a product to tap.

## On a Match — ProductLinkShared

[`ImageModelShared`](imagemodel-shared.md)`.products` is a list of `com.irdb.irkit.shared.ProductLinkShared`; it is empty when the card has no products.

| Field          | Type      | Description       |
| -------------- | --------- | ----------------- |
| `id`           | `String`  | Product id        |
| `title`        | `String`  | Product name      |
| `linkToFollow` | `String`  | URL to open       |
| `imageUrl`     | `String?` | Product image URL |

## When the User Taps a Product

A product tap on a result card reaches `onResultLinkTapped` on [`IRKitLens`](../components/irkitlens-overview.md) or [Tap2Scan](../tap2scan/tap2scanlens-api.md#link-taps) as an `IRResultLinkTapInfo` with `kind == IRResultLinkTapInfo.Kind.PRODUCT`, the product's `title`, and its `url`. Return `true` when you open it yourself; return `false` to let IRKit open it.

| `source`          | Where the tap came from                                                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PRODUCT_BUTTON`  | A product item or its button on a product card                                                                                                                                                           |
| `SIMILAR_PRODUCT` | A row of the **Similar models** list, which retail product IRCODEs show under the card's details or products: up to 8 products that look almost the same as the scanned one, with photo, title and price. It opens in the external browser (`openInNewWindow == true`). |

## Example — Open Product URL

```kotlin
onResultLinkTapped = { info ->
    if (info.kind == IRResultLinkTapInfo.Kind.PRODUCT) {
        startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(info.url)))
        true   // handled
    } else {
        false  // let IRKit open it
    }
}
```
