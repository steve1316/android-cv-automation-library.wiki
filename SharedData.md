# SharedData

> Last updated: 2026-04-09

`com.steve1316.automation_library.data.SharedData`

**Type:** Class with companion object (static fields)
**Source:** [`SharedData.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/data/SharedData.kt)

---

## Overview

`SharedData` is a centralized data holder for device configuration, display metrics, and runtime settings shared across all framework components.

## Constants

| Property | Type | Value | Description |
|---|---|---|---|
| `loggerTag` | `String` | `"[AUTO_LIB]"` | Prefix for all log tags in the library |
| `baselineWidth` | `Float` | `1080f` | Baseline device width (templates match this) |
| `baselineHeight` | `Float` | `2340f` | Baseline device height |
| `baselineDPI` | `Int` | `450` | Baseline device DPI |

## Display Metrics (Set at Runtime)

> [!NOTE]
> These are populated by [[MediaProjectionService]] when the VirtualDisplay is created, and updated on orientation changes.

| Property | Type | Description |
|---|---|---|
| `mainPackagePath` | `String` | Package name of the host app |
| `displayWidth` | `Int` | Current screen width in pixels |
| `displayHeight` | `Int` | Current screen height in pixels |
| `displayDPI` | `Int` | Current screen DPI |
| `displayDensity` | `Float` | Current screen density factor |

## Template Configuration

| Property | Type | Default | Description |
|---|---|---|---|
| `templateSubfolderPathName` | `String` | `"/"` | Subfolder path within `/assets/` for template images |
| `templateImageExt` | `String` | `"png"` | File extension for template images |

## Overlay Configuration

Dynamic properties that read from [[SettingsHelper]] on each access:

| Property | Type | Default | Setting Key |
|---|---|---|---|
| `overlayButtonSizeDP` | `Float` | 40dp (DPI ≥ 400) / 50dp | `misc.overlayButtonSizeDP` |
| `overlayDismissButtonSizeDP` | `Float` | 50dp (DPI ≥ 400) / 72dp | `misc.overlayDismissButtonSizeDP` |

## Guidance Regions

| Property | Type | Default |
|---|---|---|
| `guidanceRegions` | `Array<IntArray>` | `arrayOf()` (empty = full screen allowed) |

Array of `[x, y, width, height]` regions based on the baseline 1080x2340 resolution. Used by [[FloatingOverlayButton]].

## Recording Configuration

Dynamic properties that read from [[SettingsHelper]]:

| Property | Type | Default | Setting Key |
|---|---|---|---|
| `enableScreenRecording` | `Boolean` | `false` | `debug.enableScreenRecording` |
| `recordingBitRate` | `Int` | `6,000,000` | `debug.recordingBitRate`[^1] |
| `recordingFrameRate` | `Int` | `30` | `debug.recordingFrameRate` |
| `recordingResolutionScale` | `Float` | `1.0` | `debug.recordingResolutionScale`[^2] |

[^1]: Values ≤100 in the setting are treated as Mbps and multiplied by 1,000,000.
[^2]: Clamped to 0.25–1.0.

## Usage in Your App

> [!IMPORTANT]
> Set the template configuration **before** starting the bot.

```kotlin
SharedData.templateSubfolderPathName = "templates/my_game"
SharedData.templateImageExt = "png"

// Optional: configure guidance regions
SharedData.guidanceRegions = arrayOf(
    intArrayOf(800, 100, 250, 250)
)
```

Display metrics and recording settings are managed automatically by the framework.
