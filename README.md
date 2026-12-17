# Asset icons

WebP artwork for [Crypto Converter Widget](https://github.com/dejurin/crypto-converter-widget). This repository contains only the icons and their documentation.

## File layout

The top-level directory identifies the image format. All current icons are under `webp/`.

| Path | Contents |
| --- | --- |
| `webp/assets/BTC.webp` | A named cryptocurrency icon |
| `webp/assets/USD.webp` | A fiat currency flag |
| `webp/assets/XAU.webp` | A precious metal icon |
| `webp/crypto/1/ccw-87251.webp` | An additional cryptocurrency icon indexed by asset ID |

The 1,260 named files keep the widget's existing asset names and overrides. For example, Mantle uses `MANTLE.webp` and the Mongolian tugrik uses `MNT.webp`. The 11,091 additional files use the last decimal digit of the asset ID as their directory. The names are case-sensitive. Some assets have no artwork. Use a placeholder if an image is unavailable.

## Delivery

Examples using the main branch on jsDelivr

- [Bitcoin](https://cdn.jsdelivr.net/gh/co-w-io/asset-icons@main/webp/assets/BTC.webp)
- [Asset 87251](https://cdn.jsdelivr.net/gh/co-w-io/asset-icons@main/webp/crypto/1/ccw-87251.webp)

For reproducible builds, replace `main` in the URL with the full commit SHA.

## Artwork

The images come from the [original widget artwork](https://github.com/dejurin/crypto-converter-widget/tree/3d9995ddae940731cfb1aa6525b4c733678cd89f/assets). Each image fits inside 64 × 64 pixels. Larger originals were resized with their aspect ratio preserved. Smaller images retain their original dimensions. WebP encoding is lossless after resizing. Third-party logos and trademarks belong to their respective owners.
