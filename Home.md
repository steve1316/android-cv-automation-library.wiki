# Automation Library Wiki

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

Welcome to the **Automation Library** wiki - the reference for building and maintaining Android automation apps on top of this framework.

The library gives an Android app everything it needs to "look at the screen and act on it": screen capture through `MediaProjection`, template matching and OCR through OpenCV, ML Kit and Tesseract, gesture dispatch through an `AccessibilityService`, a floating start/stop button, a status notification, persistent logs, screen recording, and a few external integrations (Discord, Twitter, GitHub release updates). Your app supplies the automation logic. The library supplies the plumbing around it.

> [!TIP]
> Use the **sidebar** to jump between pages. Every class page links to its source file on `main`.

## Start Here

If you are new to the codebase, read these in order:

1. [[Getting Started]] - add the library to an app, declare the manifest entries, and wire up your entry point.
2. [[Architecture]] - how the services start each other, which thread runs what, how a run is stopped, and where files end up.
3. [[Troubleshooting]] - the problems people actually hit, with causes and fixes.
4. [[Contributing]] - building, formatting, testing, local SNAPSHOT testing, and releasing through JitPack.

## Architecture At A Glance

```mermaid
graph TD
    subgraph Host["Your app"]
        ACT[Activity / React Native module]
        ENTRY["Entry point<br/>(@Subscribe onStartEvent)"]
    end

    subgraph Core["Core services"]
        MPS[MediaProjectionService] -- starts --> BS[BotService]
        BS -- owns --> FOB[FloatingOverlayButton]
        BS -- enables gestures --> MAS[MyAccessibilityService]
    end

    subgraph Vision["Image processing"]
        IU[ImageUtils] -- screenshots --> MPS
        IU --> CV[OpenCV]
        IU --> MLK[ML Kit]
        IU --> TESS[Tesseract]
        SR[ScreenRecorder] -- frames --> MPS
    end

    subgraph Infra["Logging, settings, storage"]
        ML[MessageLog] --> USM[UserStorageManager]
        SR --> USM
        SH[SettingsHelper] --> SQL[SQLiteSettingsManager]
    end

    ACT -- "getStartIntent()" --> MPS
    BS -- "StartEvent" --> ENTRY
    ENTRY --> IU
    ENTRY --> MAS
    ML -- "JSEvent" --> ACT
```

## Pages

### Guides
- [[Getting Started]] - Step-by-step integration into a new or existing app.
- [[Architecture]] - Lifecycle, threading, stop paths, global state, and on-disk files.
- [[Troubleshooting]] - Symptoms, causes, and fixes for common integration problems.
- [[Contributing]] - Working on the library itself.

### Core Services
- [[BotService]] - Owns the overlay button, runs the bot thread, posts `StartEvent`, and cleans up after every run.
- [[MyAccessibilityService]] - Dispatches taps, long presses, swipes and scrolls, and pastes text into `EditText` fields.
- [[MediaProjectionService]] - Foreground service that captures the screen into an `ImageReader` and starts [[BotService]].

### Image Processing
- [[ImageUtils]] - Template matching (OpenCV), OCR (ML Kit with Tesseract fallback), pixel checks, and coordinate scaling.
- [[ScreenRecorder]] - Records the screen to MP4 from the same `ImageReader` used for screenshots.

### UI & Notifications
- [[FloatingOverlayButton]] - Draggable start/stop button with guidance regions and drag-to-dismiss.
- [[NotificationUtils]] - The persistent status notification and its Stop action.
- [[ScreenStateReceiver]] - Stops the bot when the screen turns off.
- [[StopServiceReceiver]] - Handles the notification's Stop action.

### Configuration, Data & Storage
- [[SharedData]] - Global display metrics, template settings, overlay sizes and recording options.
- [[SettingsHelper]] - Safe, typed reads from the shared SQLite settings database.
- [[SQLiteSettingsManager]] - The `SQLiteOpenHelper` behind [[SettingsHelper]].
- [[JSONParser]] - Base class for loading a `settings.json` file.
- [[UserStorageManager]] - Writes logs and recordings to a user-picked folder (SAF) or the app's external files directory.

### Logging & Error Handling
- [[MessageLog]] - Thread-safe run log that is streamed to the frontend and saved to a file.
- [[GlobalExceptionHandler]] - Routes uncaught exceptions to [[MessageLog]] and [[BotService]].

### Communication
- [[EventBus Events]] - `StartEvent`, `JSEvent` and `ExceptionEvent`, and how to subscribe to them safely.

### App Updates
- [[AppUpdater]] - Checks GitHub releases, downloads the APK for the device's ABI, and installs it in-app.

### External Integrations
- [[DiscordUtils]] - Sends status messages and stack traces to a Discord user by DM.
- [[TwitterUtils]] - Twitter API v1.1 client base class.

### Utilities
- [[AndroidComponents]] - Toast with a custom duration.
- [[BatteryOptimizationUtils]] - Check for and request a battery optimization exemption.
- [[TextUtils]] - Fuzzy string matching (Jaro-Winkler) for cleaning up OCR output.

## Quick Facts

| | |
|---|---|
| Package | `com.steve1316.automation_library` |
| Current version | `2.8.1` (from `app-versionName` in `gradle/libs.versions.toml`) |
| minSdk / compileSdk | 24 / 36 |
| Java / Kotlin | 17 / 2.2.0 |
| Baseline device for templates and coordinates | 1080x2340 at 450 DPI |
| Log tag prefix | `[AUTO_LIB]` |

## Quick Links

- [Repository README](https://github.com/steve1316/android-cv-automation-library#readme)
- [JitPack releases](https://jitpack.io/#steve1316/android-cv-automation-library)
- [OpenCV Android SDK fork](https://github.com/steve1316/opencv-android-sdk)
- [Uma Android Automation](https://github.com/steve1316/uma-android-automation) - a full app built on this library, useful as a reference integration.
