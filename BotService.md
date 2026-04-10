# BotService

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.BotService`

**Type:** Android `Service`
**Source:** [BotService.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/BotService.kt)

## Overview

`BotService` is the central orchestrator of the automation framework. It is an Android `Service` that manages the entire bot lifecycle — from displaying the floating overlay button, to starting and stopping the automation thread, to coordinating cleanup when the process ends (whether by user action, completion, or exception).

When the user taps the floating overlay button, `BotService` spins up a new thread that:

1. Posts a `JSEvent` to clear the frontend message log.
2. Optionally starts screen recording via `MediaProjectionService`.
3. Optionally starts Discord notifications via `DiscordUtils`.
4. Posts a sticky `StartEvent` via EventBus to signal your app's entry point to begin execution.

When the user taps the button again (or the bot thread finishes/crashes), `BotService` performs cleanup: saving logs, stopping Discord, stopping recording, updating the notification, and resetting the overlay button state.

## Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant FloatingOverlayButton
    participant BotService
    participant MyAccessibilityService
    participant MediaProjectionService
    participant HostApp

    User->>FloatingOverlayButton: Tap (Start)
    FloatingOverlayButton->>BotService: onClick
    BotService->>MyAccessibilityService: enableGestures()
    BotService->>MediaProjectionService: startRecording() (if enabled)
    BotService->>HostApp: StartEvent via EventBus
    Note over HostApp: Your automation logic runs here

    User->>FloatingOverlayButton: Tap (Stop)
    FloatingOverlayButton->>BotService: onClick (interrupt)
    BotService->>BotService: thread.interrupt()
    BotService->>BotService: performCleanUp()
```

## How It Starts

`BotService` is started by `MediaProjectionService` after a successful MediaProjection setup. It is **not** started directly by the host app. The typical startup chain is:

1. Your Activity requests screen capture permission.
2. On approval, start `MediaProjectionService` with the result code and data intent.
3. `MediaProjectionService.onStartCommand()` creates the virtual display, then starts `BotService`.

## Key Static Members

| Member | Type | Description |
|---|---|---|
| `isRunning` | `Boolean` | `true` while the bot thread is actively running. Checked by other components (e.g., `MyAccessibilityService`, `ImageUtils`) to know if the bot is active. |
| `interruptBotThread()` | Function | Interrupts the bot thread. Called by `ScreenStateReceiver` when the device goes to sleep. **Important:** Gestures should be disabled via `MyAccessibilityService.disableGestures()` before calling this. |

## Cleanup Behavior

The `performCleanUp()` method runs in the `finally` block of the bot thread and also when the user manually stops the bot. It performs:

1. **Stops screen recording** — calls `MediaProjectionService.stopRecording()` to finalize the video file.
2. **Stops Discord** — sets `DiscordUtils.isRunning = false` to terminate the message loop.
3. **Saves the message log** — calls `MessageLog.saveLogToFile()` to persist the current session's log.
4. **Updates the notification** — shows "Completed successfully" or the exception details.
5. **Resets the overlay button** — switches the icon back from stop to play and restarts the idle animation.

## Exception Handling

`BotService` subscribes to `ExceptionEvent` via EventBus. When your automation code throws an unhandled exception that gets caught by `GlobalExceptionHandler`, it posts an `ExceptionEvent`. `BotService` then:

- Updates the notification with the exception class name.
- Logs the full stack trace to `MessageLog`.
- Sends the stack trace to the Discord message queue (splitting it if over 2,500 characters).
- Waits 2 seconds for the Discord queue to flush before performing cleanup.

## Overlay Button Dismissal

When the user drags the overlay button to the dismiss target, `BotService`:

1. Interrupts the bot thread if running.
2. Performs full cleanup.
3. Sends a stop intent to `MediaProjectionService`.
4. Verifies that the service and notification are fully stopped (with retry logic).
5. Calls `stopSelf()` to destroy the service.

## Service Flags

- **`START_NOT_STICKY`** — If Android kills this service, it will **not** be automatically restarted. This is intentional to prevent zombie bot processes.

## Integration Notes

- **Do not start `BotService` directly.** It is started automatically by `MediaProjectionService`.
- **Your automation entry point** should listen for `StartEvent` via EventBus and begin execution when received.
- **To stop the bot programmatically**, call `BotService.interruptBotThread()` after disabling gestures.
- The service registers `GlobalExceptionHandler` in `onCreate()`, so uncaught exceptions on any thread will be logged and trigger cleanup.
