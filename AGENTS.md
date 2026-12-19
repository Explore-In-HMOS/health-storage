# HealthStorage App

Smart wearable (HarmonyOS watch) health logger behind an in-app purchase gate. A splash screen requests permissions and routes to a package picker (Essential: heart rate; Extra: heart rate and steps) on first launch, or straight to the data page afterwards. The data page shows the live heart rate and step count and lists records saved to a local relational database. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map (`route_map.json`) |
| SDK | HarmonyOS 5.0.2(14), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | IAP Kit (`iap.createPurchase`), Sensor (`@ohos.sensor` HEART_RATE, PEDOMETER), ArkData (`@ohos.data.relationalStore`, `@ohos.data.preferences`), Ability Kit, Core File Kit (backup ability) |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION` (both requested in `SplashScreen`), `ohos.permission.INTERNET` |
| Third-party packages | `@ohos/lottie` ^2.0.22 in the root `oh-package.json5` (not imported in the code) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashScreen.ets` | Entry page: permissions, Preferences init, routes by saved purchase type |
| `entry/src/main/ets/pages/PurchaseProduct.ets` | Swiper of packages, `iap.createPurchase` with product id `test_product_1` |
| `entry/src/main/ets/pages/HealthData.ets` | Live values, saves heart rate every 60 s and steps, lists stored records |
| `entry/src/main/ets/utils/HealthDataManager.ets` | RDB singleton, tables `heart_rate` and `step_count` |
| `entry/src/main/ets/utils/PreferencesManager.ets` | Stores the chosen package (`ESSENTIAL`, `EXTRA`, default `none`) |
| `entry/src/main/ets/data/ProductTypes.ets` | Package names, descriptions and prices shown in the picker |
| `entry/src/main/ets/types/` | `HeartRateRecord`, `StepCountRecord`, `ProductType` |
| `entry/src/main/resources/en_US/`, `zh_CN/` | Localized strings |

## Before it runs

- `module.json5` has `metadata` `client_id` with value `***`: replace it with the AppGallery Connect client ID of your app, and use a bundle name and signing that match an AGC project with IAP enabled.
- `productId: 'test_product_1'` in `PurchaseProduct.ets` must exist as a consumable product in AGC.
- The purchase result is not checked: success and failure both save the package and open the data page.
- Does not work in the Previewer or emulator (no sensors, no IAP). On the watch, grant health permissions and enable health activity tracking.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. IAP needs a manual signature tied to the AGC app (automatic signing is not enough).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit a real `client_id`, `agconnect-services.json` or signing material (`*.p12`, `*.cer`, `*.p7b`).
- Sensor `interval` values are in nanoseconds; unsubscribe with `sensor.off` when leaving the page.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
