# GameMaps Android App

See the [repository README](../README.md) for the project overview, architecture diagram, and full roadmap.

**Current status:** Direct map home, native foreground-location and Google Places connectors, the retained-engine car bootstrap foundation, and debug-only setup probes are implemented for Android. Automated coverage includes 22 Flutter unit/widget tests (`test/`) and 19 native JVM unit tests (`android/app/src/test/kotlin/`). Live routing, turn-by-turn guidance, custom game themes, Android Auto car templates, and iOS/CarPlay validation remain pending.

## Phone Flow

Open GameMaps to show the real Google map directly without a launcher screen. With foreground location permission (coarse or fine) and a fresh fix, the camera centers on the user. **Recenter** requests another foreground fix, and resuming the app refreshes location silently without re-prompting or stealing the camera from an active destination. Denial, disabled providers, or a 15-second timeout leave the map and search usable with an explicitly non-current San Jose reference (`9.9281, -84.0907`).

**Search places** opens Google's native autocomplete UI (`PlaceAutocomplete`). Selecting a place resolves its identity, display name, formatted address, and coordinates within one `AutocompleteSessionToken` (`30s` timeout) and displays one destination marker and summary tile. Cancellation or failure preserves the previous selection; **Clear destination** removes it. There are no routes, turn-by-turn guidance, game themes, or Android Auto car templates yet.

## Retained Engine & Car Bootstrap

`GameMapsApplication` retains a single shared `FlutterEngine` (`gamemaps-navigation`) through `CarEngineOwner`, and `MainActivity` borrows it (`shouldDestroyEngineWithHost() = false`) instead of owning its lifecycle. `CarNavigationBridge` and `CarNavigationBootstrap` coordinate versioned phone/car host states over `MethodChannel('gamemaps/car_navigation')` so phone UI mounts only when a phone host attaches.

Debug builds also include bounded verification probes (`BootstrapProbe` and `NavigationSetupProbe` over `MethodChannel('gamemaps/navigation_setup_probe')`) to validate headless engine identity and zero-destination navigation setup without triggering route requests. See [Android Auto feasibility](../Fases/07-android-auto-feasibility.md).

## Android Configuration

Keep `MAPS_API_KEY` in the git-ignored `android/local.properties`, never in Dart or version control. The native build in `android/app/build.gradle.kts` validates a non-blank key and injects it through a manifest placeholder (`com.google.android.geo.API_KEY`). APK credentials remain extractable: use Android package/signing-certificate and API restrictions, not secrecy of the binary.

The Google Cloud project and key require the Maps/Navigation services and **Places API (New)** for search. Billing applies according to Google's service, field, and session rules. Do not remove key restrictions to work around a failure. Cloud configuration is user-owned; no automatic service enablement is performed.

### Pinned Integration

- `google_navigation_flutter` `0.11.2` and `flutter_plugin_android_lifecycle` `2.0.26` preserve Android SDK plugin compatibility.
- Native Navigation SDK `7.9.0` (`com.google.android.libraries.navigation:navigation:7.9.0`) is explicit on the app compile classpath.
- Places SDK `4.3.1` (`com.google.android.libraries.places:places:4.3.1`) excludes standalone `play-services-maps`, because Navigation already bundles Maps.
- Android `minSdk` `24`, core library desugaring `desugar_jdk_libs_nio:2.1.5`, Java `17` bytecode, AGP `9.1.0`, Kotlin `2.4.0`.

Only foreground coarse and fine location permissions (`ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`) are requested; approximate permission works. `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, and `WAKE_LOCK` remain explicitly removed via `tools:node="remove"`. No app-owned location history or key/query/coordinate logging is added.

## Verification

Run Flutter checks from `app/`:

```bash
flutter pub get
dart format lib test
flutter analyze
flutter test
flutter build apk --debug --no-pub
```

Run native JVM unit tests from `app/android/` (after Flutter prepares the untracked local Gradle wrapper):

```bash
./gradlew :app:testDebugUnitTest
```

Independent native and build checks run in fresh outside-worktree copies with dummy `local.properties`; never copy real API keys or signing files into scratch checkouts.

Device validation must separately observe actual OS permission/location fixes and a bounded live Places selection. The user accepts native OS consent; automation does not click permission dialogs or alter device settings. Build and widget proof alone is not real-service proof.

Android-only current evidence does not establish iOS or CarPlay support. No Mac is available, and release-signing defaults remain development-only (`signingConfigs.getByName("debug")`).

See [implementation phases](../Fases/02-implementation-phases.md), [architecture](../Fases/03-architecture.md), [Google Cloud setup](../Fases/04-google-cloud-setup.md), and [environment report](../Fases/06-development-environment.md).
