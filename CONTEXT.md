# AppTime
> Android app to reduce phone addiction through awareness, without blocking.
> goal: [startapps](../../brain/goals/startapps.md)
> spec: SPECS.md

Android only (min SDK 23): Flutter UI ↔ `SharedPreferences` (`FlutterSharedPreferences`) ← Kotlin `MonitoringService` / `OverlayService` / `BootReceiver`. No network/analytics (`usesCleartextTraffic=false`).
Traps: day boundary is **04:00**; Flutter plugin prefixes keys with `flutter.` and stores ints as `Long` (Kotlin must call `getLong()`, never `getInt()`); `disabledApps` is a JSON string (`setString`, not `setStringList`); `com.google.android.googlequicksearchbox` counts as a launcher.
Consult and keep updated: [`SPECS.md`](SPECS.md) (architecture, schema, MethodChannel, invariants) · [`SETUP.md`](SETUP.md) · [`ROADMAP.md`](ROADMAP.md).

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| `lib/` | — |
| `refs/` | Captured references for apptime — tier-1 links in [REFS.md](refs/REFS.md); promote to `<slug>.yaml` for deep study (schema: `academy/papers/*/refs/CONTEXT.md`). |
| `test/` | Dart tests; fixtures/ holds cases shared with the Kotlin unit tests |

| File | Description |
|------|-------------|
| `ISSUES.md` | What is currently untrue that we know about in this repo: hand-written issues first, every measured number inside its own generated block. |
| `README.md` | AppTime |
| `ROADMAP.md` | AppTime — Roadmap |
| `SETUP.md` | Flutter + Kotlin Android dev environment |
| `SPECS.md` | AppTime — Code Structure & Reference |
| `analysis_options.yaml` | This file configures the analyzer, which statically analyzes Dart code to check for errors, warnings, and lints. |
| `docs/privacy_policy.html` | ← add first-line comment |
| `docs/store_listing.md` | AppTime — Play Store Listing Copy |
| `flutter_launcher_icons.yaml` | ← add first-line comment |
| `pubspec.yaml` | ← add first-line comment |
<!-- routing:end -->
