# Vibe TV documentation

Use these guides to install Vibe TV, understand its features, or test it on another TV. This page is the GitHub Wiki's Home page. The README remains the shorter project introduction.

[Install](https://github.com/pukrvi/vibe-tv/wiki/Getting-Started) · [Feature status](https://github.com/pukrvi/vibe-tv/wiki/Features) · [Hardware and apps](https://github.com/pukrvi/vibe-tv/wiki/Hardware-and-Apps) · [Contribute](https://github.com/pukrvi/vibe-tv/wiki/Contributing) · [Privacy](https://github.com/pukrvi/vibe-tv/wiki/Privacy) · [Security](https://github.com/pukrvi/vibe-tv/wiki/Security)

## Recommendations

![Existing TMDB recommendation shelves on the TCL](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/recommendations-baseline.png)

The current For You, Anime, Movies and TV Shows shelves use TMDB picks filtered to installed services. This earlier TCL detail capture shows For You and Anime. The new Stremio/Kitsu engine remains in development; this image does not show that implementation.

[Recommendation behavior and upcoming work](https://github.com/pukrvi/vibe-tv/wiki/Feature-Stories#recommendations) · [Capture provenance](https://github.com/pukrvi/vibe-tv/wiki/Screenshots#current-recommendation-shelves-earlier-capture)

## Continue Watching

![Continue Watching with artwork, titles and progress](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/feature-assets/continue-watching.png)

The published TCL capture shows YouTube and Stremio artwork/progress. Reopening a specific title or saved position depends on the streaming app and build. Netflix and Prime have metadata limits; the separate saved-resume hotfix remains subject to its PR landing.

[Feature guide](https://github.com/pukrvi/vibe-tv/wiki/Feature-Stories#continue-watching) · [Provider results](https://github.com/pukrvi/vibe-tv/blob/main/PLAYBACK_STATUS.md) · [Hardware and app matrix](https://github.com/pukrvi/vibe-tv/wiki/Hardware-and-Apps)

## Performance and complete comparisons

![Three-state Home response and available-memory comparison](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/performance/comparison.png)

![Percentage changes with their comparison baselines](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/performance/highlights.png)

![Actual About screen after optimization and restart](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/tcl-g10-about-performance.png)

The Original Google TV readings are historical. The earlier Vibe readings came from the owner; optimized values followed a restart. These are snapshots under different conditions, not a controlled three-way benchmark. The separate warm-return test measured 80 versus 63 ms; better cold-start and typical frame times were not established.

[Full results, raw values and recovery](https://github.com/pukrvi/vibe-tv/wiki/Performance) · [Image data and formulas](https://github.com/pukrvi/vibe-tv/blob/main/documentation/performance/README.md)

## Stremio catalog add-ons

![Anime Kitsu and Streaming Catalogs, two draft catalog adapters](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/feature-assets/catalog-addons.png)

Anime Kitsu and Streaming Catalogs are the two adapters being developed. They read catalog metadata; arbitrary add-on installation and stream/subtitle execution are outside that draft.

[Add-on scope and contribution requirements](https://github.com/pukrvi/vibe-tv/wiki/Add-ons)

## Ads and optional collection

![Stock-home illustration compared with actual Vibe TV, with the privacy limits stated](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/feature-assets/privacy-and-ads.png)

Vibe TV has no sponsored launcher rows. The TCL test also disabled optional Google feedback, Play Movies and printing reversibly. The comparison uses an upstream illustration and a real Vibe capture, not matched before/after tracker measurements. In-app ads and all TCL telemetry are not blocked.

[Audit and cleanup details](https://github.com/pukrvi/vibe-tv/wiki/Performance#cleanup-and-recovery) · [Privacy policy](https://github.com/pukrvi/vibe-tv/wiki/Privacy)

## Settings, layout and themes

![Vibe TV home on the TCL](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/home-playback.png)

![Theme picker](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/settings-themes.png)

![Home Layout controls](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/settings-sections.png)

![Preferences](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/settings-preferences.png)

![Widgets](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/settings-widgets.png)

![Lamplight theme](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/theme-lamplight.png)

![Simba original theme](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/theme-simba.png)

Capture dates and build versions differ. The gallery labels each image, including historical theme evidence, branded app-art fallbacks and the earlier reboot capture.

[Complete screenshot gallery and provenance](https://github.com/pukrvi/vibe-tv/wiki/Screenshots) · [Design and remote navigation](https://github.com/pukrvi/vibe-tv/wiki/Design) · [Settings verification](https://github.com/pukrvi/vibe-tv/blob/main/design/SETTINGS_VERIFICATION.md)

## Build, test and contribute

[Installation](https://github.com/pukrvi/vibe-tv/wiki/Getting-Started) covers Android TV plus the inherited webOS/Tizen packages. [Contributing](https://github.com/pukrvi/vibe-tv/wiki/Contributing) covers patches, translations and hardware reports. Device testing follows the [Android TV runbook](https://github.com/pukrvi/vibe-tv/blob/main/ANDROID_TV_TESTING.md); the [compatibility matrix](https://github.com/pukrvi/vibe-tv/wiki/Hardware-and-Apps) states what was actually tested.

[Editable SVG/PNG assets and the one-minute video plan](https://github.com/pukrvi/vibe-tv/wiki/Asset-Guide) · [Wiki publication from these same source files](https://github.com/pukrvi/vibe-tv/blob/main/documentation/WIKI.md) · [Credits and license](https://github.com/pukrvi/vibe-tv/wiki/Credits)

Source: [documentation/INDEX.md](https://github.com/pukrvi/vibe-tv/blob/main/documentation/INDEX.md). This page is generated; edit the source guide.
