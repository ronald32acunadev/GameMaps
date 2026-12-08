# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

GameMaps: game-inspired navigation over real roads. Flutter phone app (`app/`) using Google Navigation for maps/routing, with native Android Auto (and later CarPlay) integrations. Product, phases, and architecture decisions live in `Fases/` (01 brief, 02 phases P0–P6, 03 architecture, 05 validation, 07 Android Auto feasibility) — read them before making product or architecture decisions. `app/README.md` holds the current implementation status.

Current scope: Android only (no Mac available, so iOS/CarPlay is unverified). Map home with foreground location and Google Places search exists; no routes, guidance, or game themes yet.

## Commands

Run Flutter commands from `app/`:

```bash
flutter pub get
flutter analyze
flutter test                                              # all Dart tests
flutter test test/features/map_home/map_home_controller_test.dart   # single file
flutter test --plain-name "<test name>"                   # single test
flutter build apk --debug --no-pub
```

Native Kotlin unit tests (JUnit 4), from `app/android/`:

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:testDebugUnitTest --tests "com.example.gamemaps.maphome.PlacesSearchProviderTest"
```

The Android build fails unless `MAPS_API_KEY` is set in the git-ignored `app/android/local.properties`; it is injected via a manifest placeholder. Never put the key in Dart or version control. When building in scratch copies, use dummy local properties — never copy the real key or signing files.

## Architecture

**Single cached engine.** `GameMapsApplication` (Kotlin) lazily creates one `FlutterEngine` via `CarEngineOwner`, caches it under `gamemaps-navigation`, and runs the Dart entrypoint. `MainActivity` reuses it (`provideFlutterEngine`, `shouldDestroyEngineWithHost = false`) so the phone UI and the car host share one engine and never start duplicate navigation sessions.

**Bootstrap before UI.** `main.dart` does not call `runApp` directly. `CarNavigationBootstrap` listens on `gamemaps/car_navigation` (`getHostState`, `hostChanged`) and only runs `GameMapsApp` once the native `CarHostRegistry` reports a phone attached. `MainActivity` attaches/detaches the phone through `CarNavigationBridge`; ownership checks prevent an old Activity from clearing a replacement's channel.

**Feature = Dart gateway + native bridge over a MethodChannel.**
- `features/map_home/`: `MapHomeGateway` (abstract port) → `MethodChannelMapHomeGateway` on `gamemaps/map_home` → Kotlin `MapHomeBridge`, which delegates to `ForegroundLocationProvider` / `PlacesSearchProvider` behind `AndroidLocationPort` / `AndroidPlacesPort`. The Dart side maps native payloads into sealed-ish result types (`LocationResult`, `SearchResult`) and collapses any error into `unavailable`/`failed` categories rather than throwing.
- `MapHomeController` holds state; `MapHomePage` takes an injectable `gateway` and `mapBuilder`, which is how widget tests avoid the real Google map and channels.
- Kotlin providers are tested through fake ports (`src/test/...`), not the Android framework.

**Debug-only probes.** `src/debug/` contains `BootstrapProbe` and `NavigationSetupProbe`, registered only in the debug manifest, plus the `gamemaps/navigation_setup_probe` channel wired in `main.dart` under `kDebugMode`. They exist for lifecycle/feasibility checks; keep them out of main source sets.

**Invariants (from `Fases/03-architecture.md`):** at most one active trip across phone and car; guidance and displayed route share a destination; reconnects must not start duplicate guidance; permission/location/network/quota failures must never present as a successful trip; themes never replace real road data or hide guidance/attribution.

## Constraints

- Pinned versions are deliberate: `google_navigation_flutter` 0.11.2 and `flutter_plugin_android_lifecycle` 2.0.26 keep compileSdk 35 compatibility; native Navigation 7.9.0 is explicit; Places 4.3.1 excludes standalone `play-services-maps` (Navigation bundles Maps). minSdk 24, Java 17, NIO desugaring. Don't bump without re-verifying compatibility.
- No backend, auth, analytics, state-management package, or extra map provider is selected — add a dependency only for a demonstrated requirement and record the tradeoff.
- Only foreground location permissions; no background location, notifications, boot/wake permissions, or logging of keys/queries/coordinates.
- Test-first for app-owned behavior; native SDK/device behavior needs observed device checks. Never report an expected result as observed, and don't treat build/widget tests as proof of real location/Places behavior. Agents must not click OS permission dialogs, change device settings, or run live Places queries without explicit authorization.
- Google Cloud configuration (API enablement, key restrictions, billing) is user-owned; never loosen key restrictions to work around failures.
