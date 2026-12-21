# How To Use Mediaquery

SportWatch codelab that adapts one layout to different screens with CSS `@media` rules. A looping swiper shows four cards (steps, heart rate, calories, distance) with fixed demo values; colors, sizes and corner radius change with screen height, aspect ratio and shape. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | Compatible and target 4.0.0(10) (`build-profile.json5`) |
| System modules | None imported; the feature is CSS only |
| Permissions | None |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5/6 Pro, Watch Fit 3/4/5, Watch D2, Watch Ultimate, Watch GT Runner 2 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | App and module config: bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Base styles followed by the `@media` rules; the subject of the sample |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Swiper with four pages |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Static demo values and labels |

## Media rules in `index.css`

- `min-height: 454px` (two blocks): 200 x 200 px card with `wheat` background, dark red calories value.
- `min-aspect-ratio: 1/2`: blue steps value.
- `max-aspect-ratio: 1`: yellow title.
- `round-screen: false`: square card corners and a smaller pink title for rectangular screens. It comes last, so it wins over the yellow title.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (`modelVersion` 6.1.1 in `hvigor/hvigor-config.json5`) and let it sync.
2. Open `pages/index/index.hml` in the Previewer and compare a round and a rectangular device profile to see the rules apply.
3. `signingConfigs` is empty in `build-profile.json5`; set up signing locally before installing on a watch. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. There are no tests in the repo.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` imports, no ArkUI components.
- Keep `@media` rules after the base styles so that they override them.
- The displayed health values are constants; do not add sensor permissions unless sensor code is added.
- A new page needs its `.hml`, `.css` and `.js` files plus an entry in `module.js[0].pages` of `config.json`.
- Write "SportWatch" in this repo, not the older platform name. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and no space.
- The first line of `README.md` is the catalog index note; keep it first. Title-case "How To ..." in every word.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
