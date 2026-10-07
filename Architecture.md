# Architecture

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

This page explains how the pieces fit together at runtime: who starts whom, which thread runs what, how a run is stopped, what global state exists, and where files are written. Read [[Getting Started]] first if you have not integrated the library yet.

## Components and Ownership

```mermaid
graph TD
    APP[Host Activity] -- "1. consent + getStartIntent()" --> MPS[MediaProjectionService<br/>foreground service]
    MPS -- "2. startService()" --> BS[BotService]
    BS -- "3. creates" --> FOB[FloatingOverlayButton]
    MPS -- owns --> VD[VirtualDisplay + ImageReader]
    MPS -- "startForeground()" --> NU[NotificationUtils]
    BS -- "4. bot thread posts" --> SE((StartEvent))
    SE --> ENTRY[Host entry point]
    ENTRY -- "findImage / findText" --> IU[ImageUtils]
    IU -- "takeScreenshotNow / captureArea" --> VD
    ENTRY -- "tap / swipe / scroll" --> MAS[MyAccessibilityService<br/>enabled by the user]
    SSR[ScreenStateReceiver] -. "screen off: interrupt" .-> BS
    SSTOP[StopServiceReceiver] -. "notification Stop" .-> MPS
```

| Component | Kind | Started by | Lives until |
|---|---|---|---|
| [[MyAccessibilityService]] | `AccessibilityService` | The user, in Settings > Accessibility | The user disables it or the app is force-stopped |
| [[MediaProjectionService]] | Foreground `Service` (`mediaProjection` type) | The host app, after the screen capture consent dialog | A STOP intent, the projection being revoked, or `stopService()` |
| [[BotService]] | `Service` | [[MediaProjectionService]] once the virtual display exists | MediaProjection stops, or the user drags the button onto the dismiss target |
| [[FloatingOverlayButton]] | Plain class holding overlay windows | `BotService.onCreate()` | `BotService` is destroyed or the button is dismissed |
| Bot thread | `Thread` | A tap on the floating button | The entry point returns, throws, or is interrupted |

Both services return `START_NOT_STICKY`, so Android never restarts them on its own after killing them.

## Startup Sequence

```mermaid
sequenceDiagram
    participant App as Host Activity
    participant Sys as Android
    participant MPS as MediaProjectionService
    participant BS as BotService
    participant FOB as FloatingOverlayButton

    App->>Sys: startActivityForResult(getScreenCaptureIntent())
    Sys-->>App: onActivityResult(RESULT_OK, data)
    App->>MPS: startService(getStartIntent(resultCode, data))
    MPS->>MPS: create files/temp, warn if battery optimized
    MPS->>Sys: startForeground(notification "Automation is ready to go")
    MPS->>MPS: getMediaProjection(), createVirtualDisplay(), set SharedData display metrics
    MPS->>BS: startService(BotService)
    BS->>BS: register GlobalExceptionHandler and EventBus, SettingsHelper.initialize()
    BS->>FOB: FloatingOverlayButton(this, windowManager)
    FOB->>FOB: add guidance, dismiss and button windows (one per frame), flash guidance
```

## A Single Run

```mermaid
sequenceDiagram
    participant User
    participant BS as BotService (main thread)
    participant BT as Bot thread
    participant Host as Host entry point

    User->>BS: tap floating button
    BS->>BS: read debug/Discord settings, enableGestures(), clear files/temp, MessageLog.start()
    BS->>BT: thread { ... }
    BT->>BT: post JSEvent("BotService", "Running")
    BT->>BT: start ScreenRecorder (if enabled), start Discord loop (if enabled)
    BT->>Host: postSticky(StartEvent("Entry Point ON"))
    Note over Host: Runs synchronously on the bot thread
    Host-->>BT: returns (or throws, swallowed by EventBus)
    BT->>BT: finally: performCleanUp()
    Note over BT: stop recording, stop Discord, isRunning = false,<br/>save log, update notification, reset button
```

`performCleanUp()` can run more than once per run (for example from the UI thread on a manual stop and again from the bot thread's `finally`). It is written to tolerate that. The log file is saved only once because [[MessageLog]] guards the save with an atomic flag.

## How a Run Stops

The library uses three separate stop signals. Your code sees all three:

| Signal | Set by | Effect |
|---|---|---|
| Bot thread interrupt flag | `thread.interrupt()` from [[BotService]] or [[ScreenStateReceiver]] | `Thread.sleep()`, gesture waits and `checkInterruption()` throw `InterruptedException`. |
| `BotService.isRunning = false` | `performCleanUp()` | [[ImageUtils]] template matching throws `InterruptedException`. `MyAccessibilityService.getInstance()` throws `IllegalStateException`. |
| `MyAccessibilityService.isGestureAllowed = false` | `disableGestures()`, called by [[ScreenStateReceiver]] | `tap()`, `swipe()` and `scroll()` return `false` without touching the screen. Re-enabled at the start of the next run. |

What each trigger actually does:

| Trigger | Code path | Services afterwards |
|---|---|---|
| Entry point returns | Bot thread `finally` -> `performCleanUp()` | Both still running, ready for another tap |
| Tap the floating button while running | `thread.interrupt()`, then `performCleanUp()` on the main thread | Both still running |
| Screen turns off | [[ScreenStateReceiver]]: `disableGestures()`, `interruptBotThread()` | Both still running |
| Uncaught exception, or host posts `ExceptionEvent` | `BotService.onExceptionEvent()` -> notification, Discord, `performCleanUp()` | Both still running |
| Drag the button onto the X target | `dismissOverlayButton()`: interrupt, clean up, `stopService(MediaProjectionService)`, `stopSelf()` | Both stopped, projection released |
| Notification Stop action | [[StopServiceReceiver]]: `stopService(MediaProjectionService)` -> its `onDestroy()` stops the projection -> `onStop()` | Both stopped, active run ended |
| Host sends `getStopIntent()` with `startService()` | `MediaProjection.stop()` -> `MediaProjectionStopCallback.onStop()` | Both stopped, notification cancelled, `JSEvent("MediaProjectionService", "Not Running")` posted, active run ended |
| Android revokes the projection | Same `onStop()` callback as above | Both stopped, active run ended |

> [!NOTE]
> Every path that stops [[MediaProjectionService]] ends in `MediaProjectionStopCallback.onStop()`, which releases the virtual display, stops [[BotService]] and posts the "Not Running" event. The STOP intent and a system revoke reach it directly. `stopService()` reaches it through the service's `onDestroy()`, which stops the projection (since v2.8.2).

When the services stop in the middle of a run, `BotService.onDestroy()` ends the run the same way the screen turning off does. It disables gestures, interrupts the bot thread and runs `performCleanUp()`. Neither that cleanup nor the bot thread's own `finally` posts a notification or touches the overlay afterwards, and screenshots return `null` once the projection is gone.

> [!WARNING]
> Before v2.8.2, the last three rows left the bot thread running on stale screenshots with no overlay or notification left to stop it. On the emulator it kept tapping until the app was force-stopped. On older versions, call `MyAccessibilityService.disableGestures()` and `BotService.interruptBotThread()` before stopping the services yourself.

## Threading Model

| Thread | What runs on it |
|---|---|
| Main | Service lifecycles, overlay touch handling, the floating button's click handler, notification updates from the UI, `MediaProjection` and orientation callbacks (the service's handler is bound to the main looper), ML Kit success and failure listeners, [[AppUpdater]] UI. |
| Bot thread | Everything your `StartEvent` subscriber does: screenshots, matching, OCR, gestures, `MessageLog` calls. Created fresh for every run. |
| Discord thread | `DiscordUtils.main()` inside `runBlocking`, polling the queue every 100 ms. Only when Discord notifications are enabled. |
| `VideoCaptureThread`, `VideoEncoderThread` | [[ScreenRecorder]], only while recording. |
| `Dispatchers.IO` | [[AppUpdater]] network calls and APK download. |

> [!CAUTION]
> Do not call `ImageUtils.findText()` on the main thread. ML Kit delivers its result on the main thread, so a main-thread caller blocks its own callback, waits out the 5 second timeout, and then falls back to Tesseract.

Gestures block the calling thread for the gesture's duration (100 ms per tap, the full duration for long presses and swipes), so calling them from the bot thread keeps the bot's steps in order.

## Global State

Most of the library is static. Knowing what lives where helps when something leaks from one run into the next.

| Owner | State | Reset when |
|---|---|---|
| [[BotService]] | `isRunning` (volatile), the bot `thread` | `isRunning` is set at start and cleared in `performCleanUp()` |
| [[MyAccessibilityService]] | `instance`, `isGestureAllowed`, `enableTextToPaste`, `textToPaste` | `isGestureAllowed` is re-enabled on each start. `textToPaste` clears itself after one paste. |
| [[MediaProjectionService]] | `mediaProjection`, `imageReader`, `virtualDisplay`, `isRunning`, cached `lastBitmap` | `onStop()` clears `mediaProjection`, `isRunning` and `lastBitmap`, and releases `virtualDisplay`. `imageReader` is never closed. Every stop path reaches `onStop()` since v2.8.2. |
| [[SharedData]] | Display metrics, template folder and extension, `guidanceRegions` | Display metrics on every virtual display (re)creation. The rest only when you change them. |
| [[MessageLog]] | In-memory log lines, start time, `debugMode`, `disableOutput`, file name prefix and suffix | `MessageLog.start()` at the start of each run. `debugMode` is set by [[BotService]] just before that. |
| [[DiscordUtils]] | `queue`, `client`, `dmChannel`, `discordToken`, `discordUserID` | The queue is cleared at run start only when Discord is enabled, so it grows with exception traces when Discord is off. Credentials stay cached until the process dies. |
| [[SettingsHelper]] | The `SQLiteSettingsManager` | Replaced on every `initialize()` call |
| [[UserStorageManager]] | Singleton, tree `Uri` in `SharedPreferences` | Persisted until `setTreeUri(null)` |
| [[AppUpdater]] | `AppUpdateDialog.current` | When the dialog is dismissed |

## Files on Disk

| Path | Written by | Contents |
|---|---|---|
| `filesDir/temp/` | [[MediaProjectionService]], [[ImageUtils]] in debug mode | `source.png`, `exception.png`, `match.png`, `matchAll.png`, `debug_<name>_cropped.png`, `debug_<name>_threshold.png`. Emptied at the start of every run. |
| `filesDir/tesseract/tessdata/` | [[ImageUtils]] | The `.traineddata` file copied from assets on first use |
| `filesDir/SQLite/settings.db` | Your frontend (read by [[SQLiteSettingsManager]]) | `settings` table |
| `<storage root>/logs/` | [[MessageLog]] | One `.txt` per run, newest 50 kept |
| `<storage root>/recordings/` | [[ScreenRecorder]] | `recording_<yyyyMMdd_HHmmss>.mp4` |
| `cacheDir/app-update/` | [[AppUpdater]] | The downloaded APK. Deleted on the next check and after a successful update. |
| `SharedPreferences` `OverlayPrefs` | [[FloatingOverlayButton]] | `lastX`, `lastY` of the floating button |
| `SharedPreferences` `UserStorage` | [[UserStorageManager]] | `treeUri` |

`<storage root>` is the folder the user picked through [[UserStorageManager]], or `getExternalFilesDir(null)` (`/storage/emulated/0/Android/data/<package>/files`) when no folder is configured.

## Coordinates and Resolution

Two coordinate systems are in play:

- **Device pixels.** Everything [[MyAccessibilityService]] and [[MediaProjectionService]] take, and every `Point` [[ImageUtils]] returns, is in real screen pixels of the current device.
- **Baseline pixels.** Template images, `SharedData.guidanceRegions`, and any hard-coded offsets in your bot are authored for a 1080x2340 screen at 450 DPI. [[ImageUtils]] scales templates at match time and offers `relWidth()` / `relHeight()` / `relX()` / `relY()` to convert offsets. [[FloatingOverlayButton]] scales guidance regions itself.
