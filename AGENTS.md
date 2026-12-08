# Repository Guidelines

GameMaps is a Flutter navigation app with native Android integrations. Start in [app/README.md](app/README.md) for setup and [Fases/03-architecture.md](Fases/03-architecture.md) for architectural constraints.

## Project Structure

- `app/lib/` contains the Flutter entry point and feature modules under `features/map_home/` and `features/car_navigation/`. Flutter tests mirror feature modules in `app/test/`.
- Under `app/android/app/src/`, `main/kotlin/` contains native bridges and providers, `main/res/` holds Android resources (including launcher icons), `debug/` holds debug-only probes, and `test/kotlin/` contains JVM tests.
- `app/ios/` contains the iOS runner; Android verification does not validate iOS or CarPlay. `Fases/` holds product, architecture, and validation notes.

## Build, Test, and Run

Run these commands from `app/`:

| Command | Purpose |
| --- | --- |
| `flutter pub get` | Install Dart dependencies. |
| `flutter analyze` | Run the configured Flutter lints and static analysis. |
| `flutter test` | Run Dart and widget tests. |
| `flutter run` | Launch on a connected device or emulator. |
| `flutter build apk --debug --no-pub` | Build a debug APK after fetching dependencies. |

Set `MAPS_API_KEY` in the ignored `app/android/local.properties` before Android builds or JVM tests. Never commit keys or copy real credentials into scratch checkouts. After Flutter prepares the local Gradle wrapper (which is not tracked), run `./gradlew :app:testDebugUnitTest` from `app/android/`.

## Style and Testing

Format Dart with `dart format lib test` from `app/` (two-space indentation). Use `snake_case.dart` filenames, `UpperCamelCase` types, and `lowerCamelCase` members. Match existing four-space Kotlin indentation and class-aligned filenames.

Use `flutter_test` for `*_test.dart` and JUnit 4 for `*Test.kt`. Test app-owned behavior with fake gateways or native ports; verify real permission, location, and Places behavior separately on a device.

## Commits and Pull Requests

Follow the Conventional Commits pattern used in recent changes, such as `feat(android): connect foreground location and Places search`. Keep PRs focused. Explain the change, link a related issue when available, list checks actually run, and include screenshots for visible UI changes.
