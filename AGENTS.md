# Perfume Collection

Smart watch app for browsing a small built-in perfume catalog: splash screen, an `ArcSwiper` home with three cards (Perfume of the Day, Perfumes, Favorites), a searchable list with crown scrolling, detail pages and favorites with vibration feedback. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 6.0.0(20) compatible; no target set (`build-profile.json5`) |
| Kits | ArkUI (`ArcSwiper`, `ArcList`, `ArcButton`), Sensor Service Kit (`vibrator`), Crypto Architecture Kit (random), Basic Services Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/SplashPage.ets` | Entry page: hosts `Navigation`, provides `mainStack`, maps route names to pages in `pageMap` |
| `pages/HomePage.ets` | Three-card `ArcSwiper`; picks the random Perfume of the Day |
| `pages/MenuPage.ets`, `pages/ChooseGenderPage.ets` | Redirect page, then the WOMAN / MAN choice |
| `pages/PerfumePage.ets`, `pages/PerfumeDetailPage.ets` | Search and list, details with favorite toggle |
| `pages/PerfumeOfTheDayPage.ets`, `pages/FavoritesPage.ets` | Remaining screens |
| `model/PerfumeModel.ets` | `Perfume` type and the `dummyPerfume` data (3 items) |
| `viewmodel/PerfumeViewModel.ets` | Search by name or category |
| `service/PreferencesService.ets` | Favorite ids singleton |
| `service/HapticService.ets` | Vibration presets with timed fallback |
| `constants/` | Route names and app constants |

## Behavior to know

- Favorites live in memory only: `PreferencesService` does not use the preferences API, and the `PREFERENCES_NAME` and `PREF_KEY_FAVORITES` constants are unused. They are lost when the app closes.
- WOMAN and MAN open the same full list; the choice is not passed on.
- `module.json5` has no `routerMap` entry, so `resources/base/profile/route_map.json` has no effect. A new page needs a `RouteNames` value and a branch in `SplashPage.pageMap`.
- Pages read the stack with `@Consume('mainStack')`; they work only inside the `SplashPage` navigation.
- `GenderButton`, `PerfumeComponent` and `PerfumeDetailComponent` in `components/` are not used by any page.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Visible text goes to `string.json`, colors to `color.json`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
