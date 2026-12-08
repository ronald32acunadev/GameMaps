<div align="center">

# GameMaps

*Game-inspired GPS navigation on real roads for phones and projected car displays.*

![Version 0.1.0+1](https://img.shields.io/badge/version-0.1.0%2B1-555555)
![Dart SDK ^3.13.5](https://img.shields.io/badge/dart-%5E3.13.5-555555)
![Android minSdk 24](https://img.shields.io/badge/android-minSdk%2024-555555)
![Phase P0](https://img.shields.io/badge/phase-P0%20in%20progress-555555)

</div>

GameMaps is a standalone Flutter mobile application (`gamemaps`) that brings video-game map aesthetics to real-world GPS navigation without modifying third-party apps like Waze or Google Maps. Starting with a GTA San Andreas-inspired visual direction validated over real Costa Rican roads, it is architected from the ground up to share one navigation engine across handheld phones and automotive head units (Android Auto first, Apple CarPlay later).

## Table of Contents

- [Overview](#overview)
- [Current Status & Roadmap](#current-status--roadmap)
- [Architecture & Engine Ownership](#architecture--engine-ownership)
- [Prerequisites & Android Setup](#prerequisites--android-setup)
- [Running & Verification](#running--verification)
- [AI Workflow & Local LLM Assistance](#ai-workflow--local-llm-assistance)
- [Project Structure](#project-structure)
- [Security & Permissions](#security--permissions)
- [Documentation Index](#documentation-index)
- [Support & Contributing](#support--contributing)

## Overview

GameMaps solves the gap between utilitarian navigation apps and stylized game radar maps by pairing Google's real-world mapping and navigation SDKs with an independent, multi-surface Flutter and native host architecture:

- **Real Geography**: Streets, search results, and planned turn-by-turn routing use real-world road networks (initial validation context: San José, Costa Rica).
- **Stylized Map Direction**: Designed for high-contrast, game-inspired vector map styling with clear route and destination markers while preserving essential navigation legibility and Google attribution.
- **Shared Phone & Car Runtime**: Engineered so a single Flutter engine can serve both the phone UI and an automotive projection surface without duplicating active trips.

## Current Status & Roadmap

The project follows the phased roadmap in [`Fases/02-implementation-phases.md`](Fases/02-implementation-phases.md):

| Phase | Milestone | Status | Key Focus |
| :--- | :--- | :--- | :--- |
| **P0** | Development & Cloud Setup | **In Progress** | Flutter shell, application-owned Android engine, map home, Cloud key restrictions. |
| **P1** | Styled Car Map Feasibility | Planned | Proving Google Navigation custom styling on projected Android Auto surfaces. |
| **P2** | Android Phone Navigation MVP | Planned | End-to-end routing, turn guidance, voice instructions, and off-route recovery on phone. |
| **P3** | Validated Android Auto MVP | Planned | Native car service, templates, and synchronized guidance on in-vehicle head units. |
| **P4** | iOS & Apple CarPlay | Blocked (no Mac) | Requires macOS/Xcode, Apple signing, and CarPlay entitlements. |
| **P5** | Extensible Theme Engine | Future | Selectable game-inspired themes decoupled from routing state. |
| **P6** | Release & Distribution | Future | Release signing, attribution checks, and store compliance. |

> [!NOTE]
> Current development is Android-only because no macOS build environment is available for iOS/CarPlay. The Android map home (`google_navigation_flutter`), foreground location (`AndroidLocationPort`), and Google Places autocomplete (`AndroidPlacesPort`) are implemented and covered by 22 Flutter tests and 19 native Kotlin unit tests; live routing, custom map styling, and Android Auto surfaces are not yet implemented.

## Architecture & Engine Ownership

To support headless automotive startup and seamless transitions between phone and car displays, GameMaps decouples the Flutter engine lifecycle from Android's `MainActivity`:

```mermaid
flowchart LR
  App["GameMapsApplication (CarEngineOwner)"] --> Engine["Shared FlutterEngine"]
  Activity["MainActivity (Borrows Engine)"] --> Engine
  Engine --> CarBridge["CarNavigationBridge (gamemaps/car_navigation)"]
  CarBridge --> Bootstrap["CarNavigationBootstrap (Dart)"]
  Bootstrap --> UI["GameMapsApp / MapHomePage"]
  Activity --> MapBridge["MapHomeBridge (gamemaps/map_home)"]
  UI --> MapBridge
  MapBridge --> Loc["AndroidLocationPort"]
  MapBridge --> Places["AndroidPlacesPort"]
```

- **Application-Owned Flutter Engine**: `GameMapsApplication` instantiates and caches one engine (`gamemaps-navigation`) through `CarEngineOwner`. `MainActivity` borrows it (`provideFlutterEngine`, `shouldDestroyEngineWithHost() = false`) so detaching the phone UI does not destroy the shared runtime.
- **Dynamic Host Bootstrap**: `app/lib/main.dart` starts `CarNavigationBootstrap` instead of calling `runApp` unconditionally. `GameMapsApp` mounts only when `CarHostRegistry` reports an attached phone host.
- **Platform Channels**:

| Channel | Direction / Scope | Implemented Methods & Purpose |
| :--- | :--- | :--- |
| `gamemaps/car_navigation` | Engine-scoped (Dart ↔ Kotlin) | `getHostState`, `ackHostState`, `bootstrapReady`, and native-to-Dart `hostChanged` host revision events. Exposes no routing commands. |
| `gamemaps/map_home` | Activity-scoped (Dart ↔ Kotlin) | `locate` (foreground GPS fix via `ForegroundLocationProvider`) and `search` (Google Places autocomplete via `PlacesSearchProvider`). |
| `gamemaps/navigation_setup_probe` | Debug-only (`kDebugMode`) | `runSetup` zero-destination preflight checking SDK terms and session cleanup; native probes live in `app/android/app/src/debug/`. |

For architectural boundaries and invariants, see [`Fases/03-architecture.md`](Fases/03-architecture.md).

## Prerequisites & Android Setup

### Environment Requirements

| Requirement | Verified Value / Source |
| :--- | :--- |
| **Dart SDK** | `^3.13.5` (`app/pubspec.yaml`; observed with Flutter `3.47.7` stable in [`Fases/06-development-environment.md`](Fases/06-development-environment.md)) |
| **Java / JVM Target** | JDK 17 bytecode (`app/android/app/build.gradle.kts`) |
| **Android SDK** | `minSdk = 24`, `compileSdk = flutter.compileSdkVersion` (plugins pinned for `compileSdk 35` compatibility) |
| **Core Library Desugaring** | `com.android.tools:desugar_jdk_libs_nio:2.1.5` |
| **Gradle Wrapper** | `9.3.1` (`app/android/gradle/wrapper/gradle-wrapper.properties`) |

### Pinned Dependencies

Versions are deliberately pinned in [`app/pubspec.yaml`](app/pubspec.yaml) and [`app/android/app/build.gradle.kts`](app/android/app/build.gradle.kts) to avoid Android SDK version conflicts and duplicate Maps classes:

| Package / Artifact | Version | Reason |
| :--- | :--- | :--- |
| `google_navigation_flutter` | `0.11.2` | Pinned for `compileSdk 35` compatibility. |
| `flutter_plugin_android_lifecycle` | `2.0.26` | Keeps lifecycle plugin compatible with `google_navigation_flutter` (`compileSdk 35`). |
| `com.google.android.libraries.navigation:navigation` | `7.9.0` | Explicit native Navigation SDK compile classpath dependency. |
| `com.google.android.libraries.places:places` | `4.3.1` | Native Places autocomplete; excludes transitive `com.google.android.gms:play-services-maps` because Navigation already bundles Maps. |

### Google Maps API Key Configuration

> [!IMPORTANT]
> `app/android/app/build.gradle.kts` aborts Android builds unless `MAPS_API_KEY` is nonblank in `app/android/local.properties`. Never commit `local.properties`, paste real keys into Dart code, or copy real credentials into scratch directories.

1. Ensure `app/android/local.properties` defines your Flutter SDK path and a restricted Google Maps API key:

   ```properties
   MAPS_API_KEY=your_restricted_google_maps_api_key
   ```

2. Restrict the key in Google Cloud Console to your Android package name (`com.example.gamemaps` during local dev) and signing-certificate SHA-1, with only the required APIs enabled:
   - **Maps SDK for Android**
   - **Navigation SDK for Android**
   - **Places API (New)**

See [`Fases/04-google-cloud-setup.md`](Fases/04-google-cloud-setup.md) for billing allowances, quota guidance, and cost controls.

## Running & Verification

Run Flutter commands from [`app/`](app/):

```bash
cd app

# Install Dart and Flutter dependencies
flutter pub get

# Static analysis (covers Dart only; Kotlin is checked by Gradle)
flutter analyze

# Run all Flutter unit and widget tests
flutter test

# Run a single Flutter test file
flutter test test/features/map_home/map_home_controller_test.dart

# Build the Android debug APK
flutter build apk --debug --no-pub

# Launch on a connected Android device or emulator
flutter run
```

Run native Kotlin unit tests from `app/android/` (run `flutter build apk --debug --no-pub` in `app/` once first if `./gradlew` has not yet been generated by Flutter):

```bash
cd app/android

# Run all Android native unit tests
./gradlew :app:testDebugUnitTest

# Run a single Kotlin test class
./gradlew :app:testDebugUnitTest --tests "com.example.gamemaps.car.CarEngineOwnerTest"
```

## AI Workflow & Local LLM Assistance

AI agent contributions in this repository are governed by [`AGENTS.md`](AGENTS.md) and [`CLAUDE.md`](CLAUDE.md):

- **Backlog-First Approval**: Planned changes are documented as user stories under `docs/userstories/<feature-name>/README.md` and explicitly approved before editing implementation files.
- **Local-First Code Authorship**: Source code and tests are synthesized via local LLM providers (`pumbastudio` on LM Studio or `pumbalama` on Ollama) using the cache-aside `.context/` Library Context Brief workflow.
- **CLI Fallback Helper**: When an MCP call times out or needs reasoning disabled, invoke [`scripts/ask_local_llm.py`](scripts/ask_local_llm.py):

  ```bash
  python3 scripts/ask_local_llm.py --user request.md --out answer.md --code-out app/lib/example.dart
  ```

  Supported flags verified in `scripts/ask_local_llm.py`: `--user` (required), `--out` (required), `--code-out`, `--system`, `--provider {lmstudio,ollama}` (default `lmstudio`), `--think`, and `--timeout` (default `1800`).

## Project Structure

```text
GameMaps/
├── AGENTS.md                          # Unified AI agent workflow, backlog, and local-LLM rules
├── CLAUDE.md                          # Project commands, architecture notes, and constraints
├── README.md                          # Root project overview and developer guide
├── Fases/                             # Product brief, roadmap, architecture, and verification docs
│   ├── 01-product-brief.md
│   ├── 02-implementation-phases.md
│   ├── 03-architecture.md
│   ├── 04-google-cloud-setup.md
│   ├── 05-validation-and-release.md
│   ├── 06-development-environment.md
│   └── 07-android-auto-feasibility.md
├── scripts/                           # Local LLM helper and Ollama host setup scripts
│   ├── ask_local_llm.py               # Local LLM HTTP CLI with LM Studio / Ollama support
│   └── configure_ollama_models.sh     # Systemd drop-in helper for local Ollama models directory
└── app/                               # Flutter application root (package: gamemaps)
    ├── README.md                      # Android map home behavior and verification notes
    ├── pubspec.yaml                   # Dart SDK constraint and pinned Flutter dependencies
    ├── lib/
    │   ├── main.dart                  # CarNavigationBootstrap entrypoint & debug setup probe
    │   ├── app.dart                   # Top-level GameMapsApp widget
    │   └── features/
    │       ├── car_navigation/        # Host bootstrap channel & zero-destination setup probe
    │       └── map_home/              # Map surface, controller, models, and MethodChannel gateway
    ├── test/                          # Flutter unit and widget tests (22 tests)
    └── android/
        ├── build.gradle.kts           # Root Android Gradle configuration
        ├── settings.gradle.kts        # Flutter Gradle plugin loader (AGP 9.1.0, Kotlin 2.4.0)
        └── app/
            ├── build.gradle.kts       # MAPS_API_KEY guard, minSdk 24, Navigation 7.9.0, Places 4.3.1
            └── src/
                ├── main/              # AndroidManifest.xml, MainActivity, car/ & maphome/ Kotlin
                ├── debug/             # Debug-only BootstrapProbe & NavigationSetupProbe
                └── test/              # Kotlin JUnit 4 unit tests (19 tests)
```

## Security & Permissions

- **Foreground Location Only**: [`app/android/app/src/main/AndroidManifest.xml`](app/android/app/src/main/AndroidManifest.xml) requests only `INTERNET`, `ACCESS_FINE_LOCATION`, and `ACCESS_COARSE_LOCATION`. Inherited `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, and `WAKE_LOCK` permissions are explicitly stripped with `tools:node="remove"`.
- **No Sensitive Logging or History**: Search queries, coordinates, and API keys are not logged or persisted remotely.
- **Credential Boundaries**: `MAPS_API_KEY` is injected at packaging time through `manifestPlaceholders["MAPS_API_KEY"]` from gitignored `app/android/local.properties`. Debug instrumentation probes live exclusively under `app/android/app/src/debug/` and are excluded from release manifests.

## Documentation Index

- [`Fases/01-product-brief.md`](Fases/01-product-brief.md) — Product vision, confirmed requirements, visual direction, and non-goals.
- [`Fases/02-implementation-phases.md`](Fases/02-implementation-phases.md) — Phased roadmap (P0–P6) and exit gates.
- [`Fases/03-architecture.md`](Fases/03-architecture.md) — Component responsibilities, state flow, and platform invariants.
- [`Fases/04-google-cloud-setup.md`](Fases/04-google-cloud-setup.md) — Google Cloud setup, API key restrictions, and pricing baseline.
- [`Fases/05-validation-and-release.md`](Fases/05-validation-and-release.md) — Cross-platform validation matrix and release checklist.
- [`Fases/06-development-environment.md`](Fases/06-development-environment.md) — Observed toolchain versions, device tests, and diagnostic records.
- [`Fases/07-android-auto-feasibility.md`](Fases/07-android-auto-feasibility.md) — Android Auto feasibility proof ledger and bounded debug probe results.
- [`app/README.md`](app/README.md) — Android map home flow and device-validation notes.
- [`AGENTS.md`](AGENTS.md) — AI agent workflow, story contracts, and local-LLM delegation rules.
- [`CLAUDE.md`](CLAUDE.md) — Quick-reference commands and architectural constraints.

## Support & Contributing

- **Maintainer**: [`ronald32acunadev`](https://github.com/ronald32acunadev)
- **Issues & Help**: Report bugs or ask questions via [GitHub Issues](https://github.com/ronald32acunadev/GameMaps/issues).
- **Contributions**: Follow the English-only artifact rule, Conventional Commits (without AI attribution lines), and the workflow constraints in [`AGENTS.md`](AGENTS.md) and [`CLAUDE.md`](CLAUDE.md). Do not bump pinned Android/Navigation versions or commit credentials in `app/android/local.properties`.
