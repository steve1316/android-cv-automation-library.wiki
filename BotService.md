# BotService

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.BotService`

**Type:** Android `Service`
**Source:** [`BotService.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/BotService.kt)

---

## Overview

`BotService` is the central orchestrator of the automation framework. It is an Android `Service` that manages the entire bot lifecycle — from displaying the floating overlay button, to starting and stopping the automation thread, to coordinating cleanup when the process ends (whether by user action, completion, or exception).

> [!IMPORTANT]
> **Do not start `BotService` directly.** It is started automatically by [[MediaProjectionService]] after a successful MediaProjection setup.

When the user taps the floating overlay button, `BotService` spins up a new thread that:

1. Posts a `JSEvent` to clear the frontend message log.
2. Optionally starts screen recording via [[MediaProjectionService]].
3. Optionally starts Discord notifications via [[DiscordUtils]].
4. Posts a sticky `StartEvent` via EventBus to signal your app's entry point to begin execution.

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

The typical startup chain is:

1. Your Activity requests screen capture permission.
2. On approval, start [[MediaProjectionService]] with the result code and data intent.
3. `MediaProjectionService.onStartCommand()` creates the virtual display, then starts `BotService`.

## Key Static Members

| Member | Type | Description |
|---|---|---|
| `isRunning` | `Boolean` | `true` while the bot thread is actively running. Checked by other components (e.g., [[MyAccessibilityService]], [[ImageUtils]]) to know if the bot is active. |
| `interruptBotThread()` | Function | Interrupts the bot thread. Called by [[ScreenStateReceiver]] when the device goes to sleep. |

> [!WARNING]
> Gestures should be disabled via `MyAccessibilityService.disableGestures()` **before** calling `interruptBotThread()` to prevent any gestures from slipping through during interrupt handling.

## Cleanup Behavior

The `performCleanUp()` method runs in the `finally` block of the bot thread and also when the user manually stops the bot:

1. **Stops screen recording** — calls `MediaProjectionService.stopRecording()` to finalize the video file.
2. **Stops Discord** — sets `DiscordUtils.isRunning = false` to terminate the message loop.
3. **Saves the message log** — calls `MessageLog.saveLogToFile()` to persist the current session's log.
4. **Updates the notification** — shows "Completed successfully" or the exception details.
5. **Resets the overlay button** — switches the icon back from stop to play and restarts the idle animation.

## Exception Handling

`BotService` subscribes to `ExceptionEvent` via EventBus. When your automation code throws an unhandled exception caught by [[GlobalExceptionHandler]], it posts an `ExceptionEvent`. `BotService` then:

- Updates the notification with the exception class name.
- Logs the full stack trace to [[MessageLog]].
- Sends the stack trace to the Discord message queue (splitting it if over 2,500 characters).
- Waits 2 seconds for the Discord queue to flush before performing cleanup.

> [!NOTE]
> `InterruptedException` is treated specially — it's interpreted as a manual stop and shows a success notification instead of an error.

## Overlay Button Dismissal

When the user drags the overlay button to the dismiss target, `BotService`:

1. Interrupts the bot thread if running.
2. Performs full cleanup.
3. Sends a stop intent to [[MediaProjectionService]].
4. Verifies that the service and notification are fully stopped (with retry logic).
5. Calls `stopSelf()` to destroy the service.

## Service Flags

> [!CAUTION]
> `BotService` uses **`START_NOT_STICKY`** — if Android kills this service, it will **not** be automatically restarted. This is intentional to prevent zombie bot processes.

## Integration Notes

Your automation entry point should listen for `StartEvent` via EventBus and begin execution when received:

```kotlin
@Subscribe(sticky = true, threadMode = ThreadMode.BACKGROUND)
fun onStartEvent(event: StartEvent) {
    if (event.message == "Entry Point ON") {
        // Start your automation logic here
        myBot.run()
    }
}
```

To stop the bot programmatically, disable gestures first, then interrupt:

```kotlin
MyAccessibilityService.disableGestures()
BotService.interruptBotThread()
```

The service registers [[GlobalExceptionHandler]] in `onCreate()`, so uncaught exceptions on any thread will be logged and trigger cleanup.
