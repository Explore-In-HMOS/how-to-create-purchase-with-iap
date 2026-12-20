# How to create purchase with IAP Kit

HarmonyOS smart watch codelab for IAP Kit. A `Swiper` shows two consumable products (`test_product_1`, `test_product_2`) with a "BUY NOW" button. Tapping it calls `iap.createPurchase`, decodes the payload of the returned JWS purchase order, and calls `iap.finishPurchase` when the order needs finishing. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.0.2(14), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | IAP Kit (`iap`), ArkTS (`util.Base64Helper`, `util.TextDecoder`), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.INTERNET` |
| Bundle name | `com.hmosdemos.wearable.how_to_create_purchase_with_iap_kit` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Product list (`productTypes`), `createPurchase`, `finishPurchase`, `dealPurchaseOrderJws` |
| `entry/src/main/ets/pages/JwsUtil.ets` | `JWSUtil.decodeJwsObj`: base64url decode of the JWS payload (second segment) |
| `entry/src/main/ets/pages/PurchaseOrderPayload.ets` | Purchase order payload interface and `FinishStatus` enum |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Ability; exports `getGlobalContext()` |

## Before it runs

- Create the app in AppGallery Connect, enable IAP Kit, and use the same bundle name (or change `bundleName` in `AppScope/app.json5`).
- Create consumable products in AGC with the IDs `test_product_1` and `test_product_2`, or change `productTypes` in `Index.ets`.
- Sign with a manual profile from AGC and add its certificate fingerprint in AGC.
- The watch must be signed in with a Huawei ID and online. Purchases cannot be tested in the Previewer or emulator.

## How the purchase flow works

- `createPurchase` -> `CreatePurchaseResult.purchaseData` (a JWS) -> `JWSUtil.decodeJwsObj` -> `PurchaseOrderPayload` -> `finishPurchase` if `needFinish` is true and `finishStatus` is not `FINISHED`.
- The JWS signature is not verified on the device; production apps must verify the purchase order on their server before granting goods.
- `handlePurchase` does not catch errors from `createPurchase` (cancel, not signed in, product missing); add handling before reusing it.
- `buildModeSet` in `build-profile.json5` lists `release` twice and no `debug`.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. IAP needs a manual signing profile tied to your AGC app.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
