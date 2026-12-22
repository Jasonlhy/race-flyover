# Screen saver map background fix

## Problem

The map background can be visible when Race Flyover runs from Xcode but blank when the same code runs as an installed screen saver. The route, markers, and HUD can still appear because they are drawn separately from the Apple Maps background.

This is not caused by a missing image in the installer. Apple Maps imagery is loaded at runtime rather than bundled in the `.pkg`.

## Why Xcode and the installed screen saver behave differently

Xcode runs Race Flyover in the preview application. That application owns a normal visible window, so its live `MKMapView` can render Apple Maps imagery.

An installed `.saver` bundle is loaded by macOS into Apple's `legacyScreenSaver` process. Its special full-screen window does not always provide a working MapKit rendering surface. MapKit can report that loading finished while its imagery is not composited on screen.

The previous code switched to flat map imagery only after detecting a collapsed Metal surface or a map that never finished loading. A map that reported success without displaying imagery did not trigger that fallback.

## Fix

1. **`Sources/RaceFlyover/RaceFlyoverView.swift`**:
   - Detects legacy screen saver host variants (`legacyScreenSaver`, `legacyScreenSaver-x86_64`, `WallpaperLegacyExtension`) and selects `TileGroundView` immediately in those hosts.
   - Fixes `setFrameSize(_:)` (and adds `layout()` and `startAnimation()` synchronization) so resizing from an initial `0×0` host frame installs `TileGroundView` instead of leaving `StylizedView` stuck in Midnight mode. (Previously, `setFrameSize` only checked `(liveMap == nil) == wantsLive`, which was always false when `wantsLive` was disabled in `legacyScreenSaver`.)
   - Reloads `ScreenSaverDefaults` on `startAnimation()`, retries flat tiles after transient network outages (e.g. Wi-Fi reconnecting on wake), and logs renderer selection to `com.raceflyover` / `map`.
2. **`Sources/RaceFlyover/StylizedView.swift`**:
   - Synchronizes `layer?.isOpaque` with `!tileMode` so clearing the overlay in tile mode stays transparent over `TileGroundView` instead of compositing black.
3. **`Sources/RaceFlyover/TileGround.swift`**:
   - Retains active `MKMapSnapshotter` instances until completion, delivers snapshots to all waiting tile layers (avoiding blank tiles on camera re-entry or multi-screen setups), clamps Web Mercator tile indices, counts disk-cache hits as loaded, tracks consecutive failures instead of permanent process-wide lockout, and normalizes projective `CATransform3D` transforms (`m44 = 1`).
4. **`Sources/RaceFlyover/Settings.swift` & `Sources/RaceFlyover/ConfigSheetController.swift`**:
   - Defaults `Config.style` to `.satellite` (while preserving automatic Midnight fallback in the System Settings thumbnail and offline) and reloads preferences before presenting the Options sheet.

`TileGroundView` uses `MKMapSnapshotter` to render Apple Maps imagery offscreen. It then displays those images beneath the existing route, markers, and HUD. This path does not depend on the screen-saver host's live MapKit window or Metal surface.

The preview application continues to use live 3D Apple Maps. The installed screen saver uses flat Apple Maps imagery instead of live 3D rendering so that the background remains visible.

## Why this is preferable to a host migration

`legacyScreenSaver` is part of macOS and is not controlled by this project. Rewriting the screen-saver interface or moving away from `ScreenSaverView` would not replace Apple's host for traditional third-party `.saver` bundles.

Using offscreen snapshots is therefore a compatibility solution for the environment in which the installed screen saver actually runs. Live 3D imagery inside that host would require reliable support from Apple or a different product, such as a standalone wallpaper application.

## Verification and release

The source changes passed `git diff --check`. A macOS build and an installed-screen-saver runtime test were not available in the Linux development environment.

To verify the fix on macOS:

1. Rebuild and install with `./build.sh install` or build a new `.pkg` installer with the GitHub Actions workflow.
2. Open **System Settings › Wallpaper › Screen Saver › Options…** and confirm an Apple Maps style is selected (new installs default to **Apple Maps Satellite + labels**; if you previously saved Midnight, switch it in Options).
3. Start the full-screen screen saver with an internet connection.
4. Confirm that Apple Maps imagery appears behind the route, markers, and HUD.
5. If troubleshooting on macOS, inspect unified logs with:
   `log show --last 5m --predicate 'subsystem == "com.raceflyover"'`

The existing Midnight fallback remains in place if Apple Maps imagery cannot be loaded.
