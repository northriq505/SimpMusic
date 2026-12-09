# SimpMusic debloat-lite

Fork: https://github.com/northriq505/SimpMusic (branch `debloat-lite`, local only, not pushed).
Goal: run well on a potato device. Kept: search, background playback, library/playlists,
download/cache, plain synced lyrics, SponsorBlock.

Package name: `com.northriq.simpmusic` (debug: `com.northriq.simpmusic.dev`), changed from
upstream `com.maxrave.simpmusic`. Kotlin packages/namespaces are unchanged. This installs
side-by-side with upstream SimpMusic; existing upstream data (library, downloads, settings,
login) does not carry over.

## Status per item (1-23)

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | FOSS build (no Sentry/Cast/Play Services/Last.fm) | Done (config) | `isFullBuild=false` in gradle.properties; uses existing cast-empty/lastfm-empty/crashlytics-empty stubs |
| 2 | arm64-v8a + armeabi-v7a only | Done (config) | x86_64 removed from abiFilters/splits, universal APK off |
| 3 | en + id locales only | Done | localeFilters en/id/in, other composeResources values-* deleted, locale_config trimmed |
| 4 | Audio-only, no video/PiP/subtitles | Partial | PiP off in manifest + FullscreenPlayer; video quality default 360p. Video playback code remains (default off upstream); media3 DASH/RTSP/SmoothStreaming deps removed (HLS kept for live streams) |
| 5 | Heavy audio effects | Partial | 8D/reverb/delay/EQ/crossfade already default off upstream; code remains |
| 6 | Android Auto | Done | Manifest service/meta-data/permission removed; carapp package deleted; car-app deps removed |
| 7 | Widgets + QS tile | Done | Receivers/tile removed from manifest, widget+tile source deleted, Glance deps removed |
| 8 | Liquid glass + Haze blur | Partial | Liquid glass default off upstream; haze blur radius set to 0 / tint-only bars. Libraries remain |
| 9 | Canvas/animated art/animated lyrics bg | Partial | All default off upstream; code remains |
| 10 | Now Playing Classic + Light/Dark/AMOLED | Partial | Default style/theme unchanged (Spotify style, Dark); other styles remain selectable |
| 11 | Dynamic color from cover | Partial | Now Playing glow tint disabled (returns null); palette code remains elsewhere |
| 12 | Alternate icons 5->1, AboutLibraries | Partial | Alternate icon aliases + resources deleted; AboutLibraries remains |
| 13 | Discord Rich Presence | Partial | Default off upstream; code remains |
| 14 | Listen Together | Partial | Idle until joined upstream; code remains |
| 15 | QR Login Sync (CameraX/ZXing) | Partial | CAMERA + local-network permissions removed; scanner code/deps remain |
| 16 | Song recognition | Partial | RECORD_AUDIO removed, QS tile deleted; recognition code remains |
| 17 | AI features | Partial | AI translation default off, no key; code remains |
| 18 | Spotify integration | Partial | Logged out / canvas+lyrics default off; code remains |
| 19 | ListenBrainz | Partial | Scrobble default flipped to off; code remains |
| 20 | Wrapped/analytics | Partial | Local tracking default off upstream; usage statistics default flipped to off; code remains |
| 21 | YouTube comments | Partial | On-demand sheet remains |
| 22 | Lyrics romanization/word-by-word/share-image | Partial | Romanization default off (empty); plain synced lyrics kept; word-by-word remains for rich-synced data |
| 23 | Smart downloads/notifications/periodic sync | Partial | Smart downloads default off; followed-artist NotifyWork cancelled instead of enqueued; blog notifications default off |

## Extra tuning

- Coil disk cache 512 MB -> 64 MB, crossfade off; marquee text default off.
- ExoPlayer precache off; song cache default capped at 250 MB (was unlimited).
- 
## Build

Built by GitHub Actions: `.github/workflows/debloat.yml` (workflow_dispatch + push to
`debloat-lite`). The branch was pushed as a file snapshot, which cannot carry deletions,
so the workflow first removes the 58 debloated files (widgets, QS recognition tile,
alternate launcher icons, and non-EN/ID locale strings) before building; the branch
tree still contains them, but the CI APK does not. The workflow checks out submodules,
removes those files, and applies `patches/core-debloat.patch` to the
`core` submodule (the submodule is upstream `maxrave-dev/core`, so debloat edits there
are carried as a patch instead of a fork), sets up JDK 21, installs SDK platform 37.2 +
build-tools 36, and runs `./gradlew :androidApp:assembleRelease` (FOSS).

Outputs separate arm64-v8a and armeabi-v7a APKs (no universal), signed in CI with a
throwaway generated keystore so they are installable. Each CI run uses a NEW key, so a
later build will not update-install over an earlier one (uninstall first; data is lost).
For updateable builds, add a persistent signing keystore as a repository secret.

Local build (JDK 21 + SDK platform 37.2 / build-tools 36):

```
git -C core apply ../patches/core-debloat.patch
./gradlew :androidApp:assembleRelease
```
