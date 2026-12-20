# How to Build Map Overlay Config

HarmonyOS smart watch codelab for Map Kit overlay settings. The map shows a short hiking trail in Amsterdamse Bos with four `PointAnnotation` waypoints and a green rest-zone polygon. "Prev" and "Next" arc buttons (or tapping a marker) move a simulated hiker: the active marker gets a higher z-index and a `FontSizeAnimation` on its title, every marker pulses with a looping `AlphaAnimation`, the "Hidden Orchard Clearing" waypoint is limited to zoom 16 to 20 with `setZoom`, and `SpatialRelationUtil.isPointContainedInPolygon` shows a "Resting point nearby" banner plus a hidden "Rest Zone" annotation when the hiker is inside the polygon. No GPS is used. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `PointAnnotation`, `MapPolygon`, `AlphaAnimation`, `FontSizeAnimation`, `SpatialRelationUtil`, `MapEventManager`), ArkUI (`ArcButton`), Basic Services Kit (`AsyncCallback`), Performance Analysis Kit (`hilog`) |
| Permissions | None declared (`module.json5` has no `requestPermissions`, not even `INTERNET`) |
| Bundle | `com.hmosdemos.wearable.how_to_build_map_overlay_config` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Map setup, polygon, annotations, animations, proximity check, waypoint chip, arc buttons |
| `entry/src/main/ets/model/WaypointData.ets` | `WAYPOINTS` (id, name, category, position, priority), `REST_ZONE_POLYGON`, `TRAIL_CENTER` |
| `entry/src/main/ets/constants/Constants.ets` | Zoom range, z-indices, animation timing, polygon colors (Map Kit takes numbers, not resources) |
| `entry/src/main/resources/base/element/` | `color.json`, `float.json`, `string.json` for the chip, alert and buttons |

## Before it runs

- Enable Map Kit for the app in AppGallery Connect before generating the signing profile; a profile created before the capability was enabled does not show the map. The bundle name must match `AppScope/app.json5`.
- Map tiles need network access; `ohos.permission.INTERNET` is not declared, so add it to `entry/src/main/module.json5` if tiles do not load.

## How the overlays work

- Markers are found again by tag: `setTag(waypoint.id)` on creation, `getTag()` in the `pointAnnotationClick` handler.
- `priority` is set once from `WAYPOINTS` at creation; selection changes only the z-index (10 base, 100 active, 200 alert).
- Only the last waypoint ("Bosmuseum Rest Area") lies inside `REST_ZONE_POLYGON`; keep that true if you edit coordinates, or the alert never shows.
- The alert annotation is placed at the polygon centroid computed from points 0 and 2, which assumes a rectangle.
- `onPageShow`/`onPageHide` call `mapController.show()`/`hide()`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK API 21); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, enable Map Kit under open capabilities, then generate the signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- UI strings, colors and sizes go to `resources/base/element`; numeric Map Kit settings stay in `Constants.ets`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
