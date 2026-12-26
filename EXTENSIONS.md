# CloudStream extension system in ORVE TV

## Root causes found in the original code

1. **The exact PhisherRepo URL from the request was stale.** `https://raw.githubusercontent.com/phisher98/cloudstream-extensions/refs/heads/builds/repo.json` returns HTTP 404. The repository now lives at `phisher98/cloudstream-extensions-phisher`; `https://cutt.ly/phisherrepo` and `https://cutt.ly/864` redirect to the new manifest. ORVE now treats that old raw path as a legacy alias of the renamed repository, while continuing to resolve arbitrary shortcodes through CloudStream's cutt.ly/py.md mechanisms.
2. **The plugin-list parser did not implement the current upstream metadata.** Current lists use `fileHash: "sha256-…"` and `fileSize`; the old parser only read a non-standard `sha256` field. The parser now reads both, validates the digest before committing, checks size, and keeps unsupported digest algorithms as explicit incompatibilities.
3. **Installed `.cs3` files were deliberately never executed.** The former `CloudStreamRuntime.loadPlugin` always returned “Runtime .cs3 DEX loading is disabled by Google Play System Integrity policy,” and install marked the package as “file only”. That made every real CloudStream provider unusable. The host now uses the same Android mechanism as CloudStream (`PathClassLoader` over the app-private `.cs3`, with read-only hardening), registers the plugin's `MainAPI` providers/extractors, and only commits installation after that succeeds.
4. **The shared API was close to upstream but not ABI-complete.** The vendored library lacked upstream's `jvmCommonMain` actuals and its NewPipe-backed YouTube extractor. Those sources/dependencies are now present. The app also lacked the app-level classes that most extensions link against: `CloudStreamApp`, `CommonActivity`, `utils.DataStore`, `network.CloudflareKiller` and its header helper. Compatible shims/implementations were added in the matching packages.
5. **CloudStream provider selection had an ID mismatch.** A `.cs3` Home shelf used `cs3:<extension>:<MainAPI name>` while Home filtering compared the installed extension id (`internalName`). Selecting a loaded provider could therefore show an empty Home. Thumbnails/shelves now normalize to the extension id for Home selection; per-provider ids remain for search/error reporting.
6. **Timeout handling was cancelling the whole aggregate call.** `withTimeout`'s `TimeoutCancellationException` is a `CancellationException`, so it escaped the old error-isolation handlers. Timeouts are now converted to isolated provider failures/empty search groups.

## Layers and guarantees

| Layer | What ORVE does | What it does not claim |
|---|---|---|
| Repository compatibility | Fetches JSON manifests, parses upstream fields, all `pluginLists`, relative URLs, retries transient failures and reports per-list warnings if another list fails. | A saved URL alone is not “successful”; the UI reports the discovered provider count or the list error. |
| Plugin metadata compatibility | Reads `SitePlugin` fields, `fileHash`/legacy `sha256`, `fileSize`, TV types, language, authors, icons and versions; computes update availability. | Metadata parsing alone does not mean the binary is executable. |
| Artifact compatibility | Downloads `.cs3`/`.json`/`.m3u` into app-private storage, enforces size/hash limits, validates ZIP paths/manifest/dex, rejects unsupported types or non-SHA-256 digests. | `.apk`, `.jar`, torrent/DRM-only extensions and arbitrary artifact types are not executed. |
| Runtime compatibility | Instantiate the extension class on Android, call `load(context)`/`load()`, collect `MainAPI`/`ExtractorApi` registrations, load optional resources when requested. A failure is rolled back and persisted/reported. | Extensions that link against CloudStream app-only classes ORVE does not provide (legacy Compose UI helpers, account sync, DRM player internals, etc.) fail with the actual missing-class error; they are not shown as working. |
| Provider API compatibility | Bridges Home (all `mainPage` entries), search, load/details, seasons/episodes, `loadLinks`, extractor registry, multiple subtitles, link headers and Live flags into `OrveProvider`. | Torrent/magnet links and custom CloudStream player UI are not supported by the Media3 pipeline. |

## Lifecycle

- **Discovery:** repository manifest → every plugin list → `SitePluginUiModel` with compatibility and update state.
- **Download/install/update:** per-extension mutex prevents duplicates; three retries for transient HTTP/IO failures; progress is reported to the UI; temporary files are validated then moved. Existing installs are replaced transactionally with backup/restore. `.cs3` load failure does not create a DB row (fresh install) and restores the prior file (update).
- **Persistence:** Room schema v3 adds repository icons, installed artifact SHA-256, last load error and registered provider count. Files live under `filesDir/orve_plugins/<repo>/`; plugin settings use CloudStream's `rebuild_preference` SharedPreferences file.
- **Activation/deactivation:** enabling loads/validates an extension and updates Home eligibility; disabling unloads providers/extractors and removes its shelves. Disabled or failed extensions cannot be selected for Home.
- **Uninstall/remove repository:** unloads runtime registrations, deletes artifacts/rows and resets stale enable flags.

## Verification notes

- Upstream inspection on 2026-12-26 found 103 Phisher plugins. The supplied old manifest URL was HTTP 404; the shortcode redirect and renamed manifest returned `Phisher Repo` with one plugin list at the new repository. A sample plugin's `fileHash` matched its downloaded artifact and its `.cs3` contained `manifest.json` + `classes.dex`.
- Automated JVM/Robolectric tests cover manifest/list parsing, legacy/URL/shortcode resolution, native feed installation and serving, hash rejection, malformed `.cs3` rejection, compiled CloudStream bridge behavior, and the Extensions UI states. There is no emulator/device execution in this environment. Real third-party `.cs3` execution is implemented through Android's runtime, but device-level provider content execution was not launched here.
- The host compiles with the current upstream library API, which targets the upstream Kotlin ABI. Old extensions compiled against long-removed app-only APIs are surfaced as compatibility errors instead of being silently accepted.
