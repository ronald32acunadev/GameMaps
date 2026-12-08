<div align="center">

# GameMaps

_Game-inspired GPS navigation for real roads, built with Flutter and Google Navigation._

![Version](https://img.shields.io/badge/version-0.1.0%2B1-informational)
![Dart SDK](https://img.shields.io/badge/Dart-%5E3.13.5-0175C2)
![Android](https://img.shields.io/badge/Android-minSdk%2024-3DDC84)

</div>

GameMaps is a standalone mobile navigation app (`gamemaps` in [`app/pubspec.yaml`](app/pubspec.yaml)) designed to pair ordinary real-road GPS guidance with video-game-inspired map visuals, starting with a GTA San Andreas radar visual direction. Instead of modifying consumer navigation apps, it builds directly on Flutter, the Google Navigation SDK, and native platform bridges for Android phone and future in-car surfaces.

> [!IMPORTANT]
> **Early development (Android-first):** Direct map home, native foreground location, Google Places destination search, and the retained-engine car bootstrap foundation are implemented for Android. Route calculation, turn-by-turn voice guidance, custom game map styles, Android Auto templates, and iOS/CarPlay builds are not implemented yet.

## Contents

- [Current Features](#current-features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Development & Testing](#development--testing)
- [Documentation & Roadmap](#documentation--roadmap)
- [Maintainer & Contributing](#maintainer--contributing)

## Current Features

- **Direct Map Home** (`app/lib/features/map_home/`): Opens straight onto a live `GoogleMapsMapView` backed by `google_navigation_flutter` (`0.11.2`), without an intermediate launcher screen.
- **Foreground Location** (`ForegroundLocationProvider`, `AndroidLocationPort`): Requests only foreground coarse or fine location (`ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`). Supports approximate fixes, refreshes silently on app resume without stealing the destination camera, provides a manual **Recenter** action, and falls back to an explicit non-current San Jose reference (`9.9281, -84.0907`) after denial, disabled providers, or a 15-second timeout.
- **Destination Search** (`PlacesSearchProvider`, `AndroidPlacesPort`): Launches Google's native `PlaceAutocomplete` UI with **Places API (New)** using a single `AutocompleteSessionToken`, biases predictions near the current position, fetches only identity/name/address/coordinates (`30s` timeout), renders one destination marker and summary tile, and supports **Clear destination**.
- **Retained Engine & Car Bootstrap** (`GameMapsApplication`, `CarEngineOwner`, `CarNavigationBridge`, `CarNavigationBootstrap`): Keeps a single shared `FlutterEngine` (`gamemaps-navigation`) across host attachments and coordinates versioned phone/car host states over `gamemaps/car_navigation` without starting navigation or routes during car-only startup.
- **Restricted Permission Footprint** (`app/android/app/src/main/AndroidManifest.xml`): Explicitly removes `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, and `WAKE_LOCK` via `tools:node="remove"`.

## Architecture

```mermaid
flowchart LR
  App["GameMapsApplication (Shared Engine)"] -->|borrows| Activity["MainActivity"]
  App -->|"gamemaps/car_navigation"| Boot["CarNavigationBootstrap"]
  Boot -->|phone attached| Home["MapHomePage"]
  Home --> Map["GoogleMapSurface (Navigation SDK)"]
  Home -->|"gamemaps/map_home"| Bridge["MapHomeBridge"]
  Bridge --> Loc["ForegroundLocationProvider"]
  Bridge --> Places["PlacesSearchProvider (Places API New)"]
```

### Pinned Stack & Native Dependencies

| Layer | Component | Pinned Version / Target | Source |
| :--- | :--- | :--- | :--- |
| Framework | Flutter / Dart SDK | Dart `^3.13.5` | [`app/pubspec.yaml`](app/pubspec.yaml) |
| Flutter Maps | `google_navigation_flutter` | `0.11.2` | [`app/pubspec.yaml`](app/pubspec.yaml) |
| Lifecycle Bridge | `flutter_plugin_android_lifecycle` | `2.0.26` | [`app/pubspec.yaml`](app/pubspec.yaml) |
| Android Navigation | `com.google.android.libraries.navigation:navigation` | `7.9.0` | [`app/android/app/build.gradle.kts`](app/android/app/build.gradle.kts) |
| Android Places | `com.google.android.libraries.places:places` | `4.3.1` (excludes `play-services-maps`) | [`app/android/app/build.gradle.kts`](app/android/app/build.gradle.kts) |
| Android Runtime | `minSdk`, Java, Desugaring | `minSdk 24`, Java `17`, `desugar_jdk_libs_nio:2.1.5` | [`app/android/app/build.gradle.kts`](app/android/app/build.gradle.kts) |
| Gradle Plugins | Android Gradle Plugin / Kotlin | `9.1.0` / `2.4.0` | [`app/android/settings.gradle.kts`](app/android/settings.gradle.kts) |

## Prerequisites

- **Flutter SDK** providing Dart `^3.13.5`
- **Android SDK** and toolchain (`minSdk 24`, Java `17` target)
- **Google Cloud project** with billing enabled and an Android-restricted API key permitted for Maps/Navigation services and **Places API (New)** (see [`Fases/04-google-cloud-setup.md`](Fases/04-google-cloud-setup.md))
- **Android device or emulator** for runtime verification (iOS/CarPlay builds require macOS/Xcode and are not currently verified)

## Configuration

The Android build fails fast in [`app/android/app/build.gradle.kts`](app/android/app/build.gradle.kts) unless `MAPS_API_KEY` is present and non-blank in the git-ignored `app/android/local.properties` file.

1. Install Flutter dependencies so Flutter populates `flutter.sdk` in `app/android/local.properties`:

```bash
cd app
flutter pub get
```

2. Add your Android-restricted Google Maps API key to `app/android/local.properties`:

```properties
MAPS_API_KEY=your_restricted_android_api_key
```

> [!WARNING]
> Never commit `MAPS_API_KEY` to source control or place it in Dart code. Android APK metadata remains extractable, so restrict the key by Android package name (`com.example.gamemaps`), signing-certificate SHA-1, and enabled APIs in Google Cloud, and configure billing alerts before live testing.

## Usage

Run commands from the `app/` directory:

```bash
# Launch on a connected Android device or running emulator
cd app
flutter run

# Build an Android debug APK after dependencies are fetched
flutter build apk --debug --no-pub
```

### Phone Flow

1. Launch **GameMaps** to open the map surface directly.
2. Grant foreground location permission (approximate or precise) to center on a fresh fix, or tap **Recenter** to request another fix.
3. Tap **Search places** to open Google's native autocomplete UI, select a destination to pin its marker and summary tile, and tap **Clear destination** to remove it.

## Project Structure

```text
GameMaps/
├── app/
│   ├── lib/
│   │   ├── main.dart                     # Bootstraps CarNavigationBootstrap and debug setup probe
│   │   ├── app.dart                      # GameMapsApp widget wiring MapHomePage
│   │   └── features/
│   │       ├── map_home/                 # Map surface, controller, models, MethodChannel gateway
│   │       └── car_navigation/           # Host bootstrap channel and zero-destination setup probe
│   ├── android/
│   │   └── app/src/
│   │       ├── main/kotlin/.../car/      # GameMapsApplication, CarEngineOwner, CarHostRegistry, CarNavigationBridge
│   │       ├── main/kotlin/.../maphome/  # MapHomeBridge, ForegroundLocationProvider, PlacesSearchProvider
│   │       ├── debug/kotlin/.../car/     # Debug-only BootstrapProbe and NavigationSetupProbe
│   │       └── test/kotlin/.../          # JUnit 4 tests for engine ownership, location, and Places
│   ├── ios/                              # Flutter iOS runner scaffold (unverified; no macOS/Xcode)
│   ├── test/                             # Flutter unit and widget tests
│   ├── pubspec.yaml                      # Flutter manifest and pinned dependencies
│   └── README.md                         # Android map home and verification details
└── Fases/                                # Product brief, architecture, roadmap, Cloud setup, and evidence
```

## Development & Testing

Format Dart code, run static analysis, and run all Flutter unit/widget tests from `app/`:

```bash
cd app
dart format lib test
flutter analyze
flutter test
```

Run Android JVM unit tests from `app/android/` after Flutter has prepared the local Gradle wrapper:

```bash
cd app/android
./gradlew :app:testDebugUnitTest
```

### Automated Test Suites

| Suite | Location | Coverage |
| :--- | :--- | :--- |
| Flutter unit & widget tests (22 tests) | `app/test/` | Map home controller/gateway/widget flow, car bootstrap protocol, zero-destination navigation setup probe |
| Android JVM unit tests (19 tests) | `app/android/app/src/test/kotlin/` | Single-engine ownership and host attachment (`CarEngineOwnerTest`), foreground location lifecycle (`ForegroundLocationProviderTest`), Places session and error sanitization (`PlacesSearchProviderTest`) |

Unit and widget tests validate app-owned behavior through fake gateways and native ports. Live OS location permission flows, Google Places selections, and real-device navigation behavior require separate physical-device verification (see [`app/README.md`](app/README.md) and [`Fases/05-validation-and-release.md`](Fases/05-validation-and-release.md)).

## Documentation & Roadmap

Detailed planning, architecture constraints, and verification records live in `Fases/` and `app/`:

| Document | Purpose |
| :--- | :--- |
| [`app/README.md`](app/README.md) | Android map home behavior, key/permission setup, and verification notes |
| [`Fases/01-product-brief.md`](Fases/01-product-brief.md) | Product goals, confirmed requirements, visual direction, and non-goals |
| [`Fases/02-implementation-phases.md`](Fases/02-implementation-phases.md) | Phased roadmap (`P0`–`P6`) from environment bootstrap to Android Auto, iOS/CarPlay, and themes |
| [`Fases/03-architecture.md`](Fases/03-architecture.md) | Component boundaries, state invariants, and platform constraints |
| [`Fases/04-google-cloud-setup.md`](Fases/04-google-cloud-setup.md) | Google Cloud project prerequisites, key restrictions, and billing baseline |
| [`Fases/05-validation-and-release.md`](Fases/05-validation-and-release.md) | Cross-platform validation matrix and release gates |
| [`Fases/06-development-environment.md`](Fases/06-development-environment.md) | Observed local toolchain and bootstrap verification results |
| [`Fases/07-android-auto-feasibility.md`](Fases/07-android-auto-feasibility.md) | Retained-engine bootstrap probe results and Android Auto feasibility proof ledger |

## Maintainer & Contributing

Maintained by [`ronald32acunadev`](https://github.com/ronald32acunadev). Report bugs or track open questions in the [GitHub issue tracker](https://github.com/ronald32acunadev/GameMaps/issues).

Pull requests should stay focused, follow Conventional Commits (for example `feat(android): connect foreground location and Places search`), list the checks actually executed, include screenshots for visible UI changes, and never commit API keys or signing files.
