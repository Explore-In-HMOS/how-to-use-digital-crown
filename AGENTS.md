# How to Control UI Components with the Digital Crown

HarmonyOS smart watch codelab for digital crown input (`onDigitalCrown`). The home page is an `ArcList` menu that the crown scrolls through a `Scroller`; its three entries open a vertical `Slider`, a full-screen `Gauge` and a fruit `TextPicker`, each driven by crown rotation with a small step accumulator. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with an in-code `navDestination` builder |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`); hvigor model 5.1.0 |
| Kits | ArkUI only (`ArcList`, `CrownEvent`, `Slider`, `Gauge`, `TextPicker`) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_use_digital_crown` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `ArcList` menu (SliderPart, GaugePart, "TimePicker" which opens `TextPickerPart`), crown scrolling, `routeMap` builder |
| `entry/src/main/ets/pages/SliderPart.ets` | Vertical inset `Slider`; crown changes `sliderValue` |
| `entry/src/main/ets/pages/GaugePart.ets` | `Gauge` 0 to 1; crown changes the value in 1% steps |
| `entry/src/main/ets/pages/TextPickerPart.ets` | `TextPicker` over four fruits; crown moves `select` |
| `entry/src/main/ets/core/services/NavigationService.ets` | `@ObservedV2` singleton holding the `NavPathStack` |
| `entry/src/main/resources/base/element/color.json` | `base_background_gradient_start`/`_end` used by every page |

## How crown input works

- Each component that handles the crown needs `.focusable(true)`, `.focusOnTouch(true)` and `.defaultFocus(true)`; only the focused component receives `onDigitalCrown`.
- Handlers call `event.stopPropagation()` so the `Navigation` level handler does not scroll the menu at the same time.
- `event.degree` is accumulated and converted to steps every 3 degrees; the remainder is kept for the next event.
- `SliderPart` scales the crown value to 0..1 (`newValue / 100`) while `Slider` uses its default range 0..100, so the crown moves the slider by at most 1. `GaugePart` sets `max: 1` and is consistent.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch to use the crown. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
