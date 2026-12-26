# ORVE TV

ORVE TV is an Android TV / mobile streaming app with a Jetpack Compose, Apple TV-inspired interface and a real CloudStream-compatible extension system.

## Build

Requirements: JDK 21, Android SDK platform 37.0, Android SDK build-tools 37.0.0. On Windows, run `gradlew.bat` if present or the checked-in `gradlew` through Git Bash. Create `local.properties` with `sdk.dir=...`.

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

The optional release signing configuration still expects the project's release keystore/environment variables. Debug builds use the standard local `debug.keystore`.

## Extension system

Open **Extensions**, then add a repository by direct manifest URL or shortcode. Supported inputs include:

- `phisherrepo` (also `864`)
- `https://raw.githubusercontent.com/phisher98/cloudstream-extensions-phisher/refs/heads/builds/repo.json`
- `cloudstreamrepo://https://…/repo.json`
- a GitHub `blob` URL for a `repo.json`
- compatible repositories using the upstream `name / description / manifestVersion / pluginLists` format

A repository manifest produces one or more plugin lists. Each plugin is parsed from the upstream `SitePlugin` shape (`url`, `internalName`, `version`, `name`, `authors`, `language`, `tvTypes`, `fileHash`, `fileSize`, …), and can be installed, updated, enabled, disabled, repaired, or uninstalled individually.

Installed extensions and downloaded artifacts persist in Room and app-private storage across restarts. `.cs3` artifacts are validated (size, SHA-256, ZIP paths, `manifest.json`, `classes.dex`) **and actually loaded through Android's `PathClassLoader` against the vendored CloudStream `MainAPI` / `ExtractorApi` ABI before an install is committed**. Updates are transactional: if the new version fails to load, the previous artifact is restored and the real error is shown.

See [EXTENSIONS.md](EXTENSIONS.md) for the architecture, PhisherRepo root-cause analysis, compatibility boundary and remaining limitations.

## App features

Existing ORVE screens are retained: adaptive TV/mobile shell, Home, search, details with seasons/episodes and source selection, Media3 player, subtitles, library, downloads, settings and diagnostics. Extension work did not redesign the UI; it updates the Extensions screen and provider plumbing.
