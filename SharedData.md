# SharedData

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.data.SharedData`

**Type:** Class with a companion object (static fields)
**Source:** [`SharedData.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/data/SharedData.kt)

---

## Overview

`SharedData` holds process-wide values that many components need: the baseline resolution templates are authored for, the live display metrics, where templates live in assets, overlay sizes, and recording options. Some fields are plain variables you set. Others are computed properties that read [[SettingsHelper]] on every access.

## Constants

| Property | Type | Value | Description |
|---|---|---|---|
| `loggerTag` | `String` | `"[AUTO_LIB]"` | Prefix of every log tag in the library. Filter Logcat with it. |
| `baselineWidth` | `Float` | `1080f` | Width templates and coordinates are authored for |
| `baselineHeight` | `Float` | `2340f` | Height templates and coordinates are authored for |
| `baselineDPI` | `Int` | `450` | DPI of the baseline device |

## Display Metrics

Set by [[MediaProjectionService]] every time it creates the virtual display, including after a rotation. They are `0` (or `""`) until the service has started.

| Property | Type | Description |
|---|---|---|
| `mainPackagePath` | `String` | The host app's package name |
| `displayWidth` | `Int` | Real screen width in pixels, including system bars |
| `displayHeight` | `Int` | Real screen height in pixels, including system bars |
| `displayDPI` | `Int` | `densityDpi` |
| `displayDensity` | `Float` | `density` (dp to px factor) |

> [!NOTE]
> These are written by the library. Read them, but do not assign them yourself.

## Template Location

| Property | Type | Default | Description |
|---|---|---|---|
| `templateSubfolderPathName` | `String` | `"/"` | Folder inside `src/main/assets/` that holds template images. A trailing `/` is added when missing. |
| `templateImageExt` | `String` | `"png"` | Template file extension, without the dot |

With `templateSubfolderPathName = "images"`, `findImage("home_button")` loads `assets/images/home_button.png`. The same values are used by [[MyAccessibilityService]] for tap randomization.

> [!IMPORTANT]
> Set `templateSubfolderPathName` to your template folder before the first template lookup, for example in your [[ImageUtils]] subclass's `init` block. Keeping templates in a subfolder also keeps them apart from `eng.traineddata` and other assets.

## Overlay Configuration

| Property | Type | Default | Setting read |
|---|---|---|---|
| `overlayButtonSizeDP` | `Float` | 40 when `displayDPI >= 400`, else 50 | `misc.overlayButtonSizeDP` |
| `overlayDismissButtonSizeDP` | `Float` | 50 when `displayDPI >= 400`, else 72 | `misc.overlayDismissButtonSizeDP` |
| `guidanceRegions` | `Array<IntArray>` | `arrayOf()` | None. Set it from code. |

`guidanceRegions` is a list of `[x, y, width, height]` in baseline 1080x2340 pixels. Empty means the button may be placed anywhere. See [guidance regions](FloatingOverlayButton#guidance-regions) for scaling and edge rules. Set it before [[MediaProjectionService]] starts, because it is read once when the button is created.

## Recording Configuration

| Property | Type | Default | Setting read | Notes |
|---|---|---|---|---|
| `enableScreenRecording` | `Boolean` | `false` | `debug.enableScreenRecording` | |
| `recordingBitRate` | `Int` | `6_000_000` | `debug.recordingBitRate` (default `6`) | Values of 100 or less are multiplied by 1,000,000 (Mbps). Larger values are used as bits per second. |
| `recordingFrameRate` | `Int` | `30` | `debug.recordingFrameRate` | 30 or 60 intended |
| `recordingResolutionScale` | `Float` | `1.0` | `debug.recordingResolutionScale` | Clamped to 0.25 to 1.0 |

See [[ScreenRecorder]].

## Example

```kotlin
// Once, before starting MediaProjectionService.
SharedData.templateSubfolderPathName = "images"
SharedData.guidanceRegions = arrayOf(intArrayOf(520, 0, 280, 110))

// Anywhere during a run.
Log.d(SharedData.loggerTag + "MyBot", "Screen is ${SharedData.displayWidth}x${SharedData.displayHeight}")
```
