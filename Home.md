# Automation Library Wiki

> Last updated: 2026-04-09

Welcome to the **Automation Library** wiki — the full reference for integrating and using this Android automation framework.

> [!TIP]
> Use the **sidebar** on the right to navigate between pages quickly.

## Overview

This library provides a complete backend for computer vision-based automation on Android devices. It handles screenshot capture, image processing (via OpenCV), programmatic gesture dispatch, and integrations with external services — so you can focus on your automation logic.

## Architecture

```mermaid
graph TD
    subgraph Core Services
        A[MyAccessibilityService] -- dispatches gestures --> D[Device Screen]
        B[MediaProjectionService] -- captures screenshots --> E[ImageUtils]
        C[BotService] -- manages lifecycle --> A
        C -- manages lifecycle --> B
    end

    subgraph Image Processing
        E -- template matching --> F[OpenCV SDK]
        E -- text recognition --> G[Tesseract OCR]
        E -- text recognition --> H[ML Kit]
    end

    subgraph UI & Notifications
        I[FloatingOverlayButton] -- start/stop --> C
        J[NotificationUtils] -- status updates --> K[System Notification]
        L[ScreenStateReceiver] -- screen off --> C
    end

    subgraph Data & Communication
        M[JSONParser / SettingsHelper] -- loads config --> C
        N[MessageLog] -- persists logs --> O[Log File]
        P[EventBus] -- JSEvent / StartEvent --> Q[Host App]
    end

    subgraph External APIs
        R[DiscordUtils] -- DM notifications --> S[Discord]
        T[TwitterUtils] -- tweet/search --> U[Twitter]
    end
```

## Pages

### Core Services
- [[BotService]] — Manages the bot thread lifecycle, floating overlay button, and coordinates the accessibility and media projection services.
- [[MyAccessibilityService]] — Dispatches programmatic gestures (tap, swipe, long press, text input) on the device screen.
- [[MediaProjectionService]] — Captures screenshots from the device screen for image processing.

### Image Processing
- [[ImageUtils]] — Template matching (OpenCV), OCR (Tesseract & ML Kit), and image manipulation utilities.
- [[ScreenRecorder]] — Captures video from the screen at a fixed FPS.

### UI & Notifications
- [[FloatingOverlayButton]] — Draggable start/stop overlay button with animations.
- [[NotificationUtils]] — Persistent status notification with action buttons.
- [[ScreenStateReceiver]] — Detects screen on/off to gracefully stop automation when the device sleeps.
- [[StopServiceReceiver]] — Handles the stop action dispatched from the notification.

### Configuration & Data
- [[JSONParser]] — Loads and parses `settings.json` files.
- [[SettingsHelper]] — Type-safe access to settings stored in SQLite.
- [[SQLiteSettingsManager]] — Reads/writes settings from a shared SQLite database (used with React Native frontends).
- [[SharedData]] — Singleton holding device configuration, display metrics, and runtime settings.

### Logging & Error Handling
- [[MessageLog]] — Thread-safe, persistent text log.
- [[GlobalExceptionHandler]] — Catches uncaught exceptions and routes them to the log and EventBus.

### Communication
- [[EventBus Events]] — `JSEvent`, `StartEvent`, and `ExceptionEvent` for communication between the library and your host app.

### External Integrations
- [[DiscordUtils]] — Send DM notifications via the Discord API.
- [[TwitterUtils]] — Search and post tweets via Twitter API v1.1.

### Utilities
- [[AndroidComponents]] — Shared UI helpers (e.g. custom Toast with configurable duration).
- [[BatteryOptimizationUtils]] — Check and request battery optimization exemptions.
- [[TextUtils]] — Fuzzy string matching using Jaro-Winkler similarity.

## Quick Links

- [Installation](https://github.com/steve1316/android-cv-automation-library#installation)
- [Local Testing](https://github.com/steve1316/android-cv-automation-library#local-testing-before-publishing-to-jitpack)
- [JitPack Releases](https://jitpack.io/#steve1316/android-cv-automation-library)
- [OpenCV Android SDK](https://github.com/steve1316/opencv-android-sdk)
