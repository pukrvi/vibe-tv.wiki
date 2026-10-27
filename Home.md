# Vibe TV

**No Ads, No Bloat, Only Vibes.**

An Android TV home for your apps, recommendations and unfinished watching. Built on [Free My TV](https://github.com/simbasjungles/free-my-tv), with credit to its creators.

[Install](https://github.com/pukrvi/vibe-tv/wiki/Getting-Started) · [Features](https://github.com/pukrvi/vibe-tv/wiki/Features) · [Hardware & apps](https://github.com/pukrvi/vibe-tv/wiki/Hardware-and-Apps) · [Guides and screenshots](https://github.com/pukrvi/vibe-tv/wiki/Feature-Stories) · [Wiki](https://github.com/pukrvi/vibe-tv/wiki) · [Contribute](https://github.com/pukrvi/vibe-tv/wiki/Contributing)

![Vibe TV on the tested TCL: shortcuts, weather, apps and Continue Watching](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/screenshots/home-playback.png)

TCL Android 12 capture from `3e382d0`. [Build details and provider limits](https://github.com/pukrvi/vibe-tv/wiki/Screenshots).

## Recommendations from your apps

The current For You, Anime, Movies and TV Shows shelves use TMDB picks filtered to installed services. They need your TMDB key. Hold OK on a title to hide it.

A larger recommendation engine using Stremio catalogs is in development. Its new shelves and app routing will be documented after the implementation merges and passes device tests. [Recommendation guide and release status](https://github.com/pukrvi/vibe-tv/wiki/Feature-Stories#recommendations).

## Continue Watching on Home

See recent titles with artwork and progress, then choose a card with your remote. Enable it in Settings, Widgets, Continue Watching. Hold OK to remove a card.

YouTube and Stremio artwork/progress are verified on our TCL. Exact-title and saved-position reopening depend on the app; Netflix and Prime still have metadata limits. [Working examples and app-by-app results](https://github.com/pukrvi/vibe-tv/wiki/Feature-Stories#continue-watching).

## Performance on our TCL

![Home response and available memory: Original Google TV, Vibe before optimization, and optimized Vibe](https://raw.githubusercontent.com/pukrvi/vibe-tv/main/documentation/performance/comparison.png)

The snapshots show Home response changing from 219 to 90 ms and available memory from 680 to 782 MiB after optimization and a restart. These readings came from different conditions. The Google TV values are historical, and reboot/cache state affects RAM.

A separate controlled test measured warm Home returns at 80 versus 63 ms, about 21% lower. Better cold starts and typical frame times were not established. [Full data, percentage graphics and test method](https://github.com/pukrvi/vibe-tv/wiki/Performance).

## Stremio catalog add-ons

Two catalog integrations are being developed: Anime Kitsu and Streaming Catalogs. They supply discovery metadata; they are not a general plug-in installer or a video-stream resolver.

Contributors can build and test another catalog adapter in code. Support for an arbitrary add-on has to be verified; it is not promised by these two integrations. [Add-on scope and contribution requirements](https://github.com/pukrvi/vibe-tv/wiki/Add-ons).

## Fewer launcher ads, optional cleanup

Vibe TV has no sponsored launcher rows or autoplaying launcher promos. In the TCL support test, Google feedback, Play Movies and printing were disabled reversibly. Calendar sync and protected TV services stayed enabled.

Streaming apps keep their own ads and privacy practices. The cleanup does not block all TCL telemetry or provide a measured tracker-blocking count. [Visual comparison, audit and recovery](https://github.com/pukrvi/vibe-tv/wiki/Feature-Stories#ads-and-optional-collection).

## Try it or contribute

Follow [installation](https://github.com/pukrvi/vibe-tv/wiki/Getting-Started) to build this fork. A generic build has no private configuration or TMDB recommendations:

```sh
./build.sh --generic
```

Vibe TV 1, Simba (Free-My-TV) and Lamplight are selectable homes. Vibe TV 1 has section ordering and visibility controls; Google TV remains the recovery choice. The primary test target is TCL Smart TV Pro, Android 12, at 1920 × 1080. Other hardware and the inherited LG/Samsung builds need their own test reports.

Settings says Vibe TV; Android's installed app label remains Free My TV, package `io.freemytv`, APK `FreeMyTV.apk`. Updates need the same signing key. No tagged Vibe TV binary release is claimed here.

If you fork or test it, please report the exact model, firmware, commit and app versions, with what worked and what failed. Start with [CONTRIBUTING.md](https://github.com/pukrvi/vibe-tv/wiki/Contributing) or the [hardware report](https://github.com/pukrvi/vibe-tv/blob/main/.github/ISSUE_TEMPLATE/hardware_report.yml).

The wiki is generated from these same guides. [Publication workflow](https://github.com/pukrvi/vibe-tv/blob/main/documentation/WIKI.md) · [Editable assets and video plan](https://github.com/pukrvi/vibe-tv/wiki/Asset-Guide) · [Privacy](https://github.com/pukrvi/vibe-tv/wiki/Privacy) · [Security](https://github.com/pukrvi/vibe-tv/wiki/Security) · [Credits](https://github.com/pukrvi/vibe-tv/wiki/Credits)

[MIT license](https://github.com/pukrvi/vibe-tv/blob/main/LICENSE). Preserve upstream notices when redistributing.

Source: [README.md](https://github.com/pukrvi/vibe-tv/blob/main/README.md). This page is generated; edit the source guide.
