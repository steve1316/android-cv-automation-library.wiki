# BotService

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.BotService`

**Type:** Android `Service` (started, not bound)
**Source:** [`BotService.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/BotService.kt)

---

## Overview

`BotService` is the orchestrator of a run. It owns the [[FloatingOverlayButton]], starts a fresh bot thread every time the user taps it, hands control to your code through a `StartEvent`, and cleans up afterwards no matter how the run ended.

> [!IMPORTANT]
> **Do not start `BotService` yourself.** [[MediaProjectionService]] starts it once the virtual display exists, because nothing can run without screenshots. You only need to declare it in your manifest:
> ```xml
> <service android:name="com.steve1316.automation_library.utils.BotService" />
> ```

## Lifecycle

### `onCreate()`

1. Registers [[GlobalExceptionHandler]] as the default uncaught exception handler.
2. Registers itself with EventBus (to receive `ExceptionEvent`).
3. Calls `SettingsHelper.initialize(this)`.
4. Creates the [[FloatingOverlayButton]], which immediately adds its windows. This needs the overlay permission.
5. Wires the button's click and dismiss listeners.

### Tap to start

When the button is tapped and no run is active, on the main thread:

1. Logs the library version (`BuildConfig.VERSION_NAME`) and shows a 1 second toast.
2. Reads `discord.enableDiscordNotifications` into `DiscordUtils.enableDiscordNotifications` and `debug.enableDebugMode` into `MessageLog.debugMode`.
3. Sets `isRunning = true` and switches the button to its stop icon.
4. Updates the notification to "Automation is now running".
5. Calls `MyAccessibilityService.enableGestures()`.
6. Deletes every file in `filesDir/temp/`.
7. Calls `MessageLog.start()`, which clears the previous run's log and restarts the elapsed-time clock.
8. Starts the bot thread.

The bot thread then:

1. Posts `JSEvent("BotService", "Running")`. Frontends use this to clear their log view.
2. Starts screen recording if `SharedData.enableScreenRecording` is on.
3. Starts the [[DiscordUtils]] message loop on another thread if Discord notifications are on.
4. Posts `StartEvent("Entry Point ON")` with `postSticky()`. **Your subscriber runs here, on this thread, until it returns.**
5. In `finally`, calls `performCleanUp()`.

```mermaid
sequenceDiagram
    participant User
    participant FOB as FloatingOverlayButton
    participant BS as BotService
    participant BT as Bot thread
    participant Host as Your subscriber

    User->>FOB: tap
    FOB->>BS: click listener
    BS->>BT: start thread
    BT->>Host: StartEvent (synchronous)
    Host-->>BT: return
    BT->>BS: performCleanUp()
    BS->>FOB: setRunningState(false)
```

### Tap to stop

When the button is tapped during a run, `BotService` interrupts the bot thread, sets the notification to "Bot was manually stopped.", and calls `performCleanUp()` right away on the main thread, which immediately replaces that text with "Completed successfully with no errors.". Your code sees the interrupt as an `InterruptedException` from the next gesture, sleep or `checkInterruption()` call, and template matching starts throwing as soon as `isRunning` is `false`.

### `performCleanUp()`

1. Stops screen recording (`MediaProjectionService.stopRecording()`), so the MP4 is finalized.
2. Sets `DiscordUtils.isRunning = false` to end the Discord loop.
3. Sets `isRunning = false`.
4. Saves the run log with `MessageLog.saveLogToFile()`.
5. Sets the notification to "Completed successfully with no errors." unless an exception was just reported.
6. Resets the floating button to its play icon and idle animation.

Steps 3 to 5 are skipped on the second call that follows an exception, so the exception notification is not overwritten.

### Dismissing the button

Dragging the button onto the X target calls `dismissOverlayButton()`:

1. Removes all overlay windows.
2. If a run is active, interrupts it and calls `performCleanUp()`.
3. Stops [[MediaProjectionService]] with `stopService()`.
4. After 500 ms, checks that `MediaProjectionService.isRunning` is false and that no notifications remain. If either check fails, it cancels all notifications, asks the service to stop again, and re-checks after another 300 ms. Because `stopService()` never clears `MediaProjectionService.isRunning`, this retry path effectively always runs.
5. Calls `stopSelf()`.

### `onDestroy()`

Unregisters from EventBus, removes the overlay windows, and calls `stopService()` on [[MyAccessibilityService]]. It does **not** interrupt the bot thread, reset `isRunning`, or run `performCleanUp()`. When the service is destroyed through the MediaProjection stop path during a run, the bot thread keeps going until its next screenshot or gesture fails, and its `finally` block then posts a notification again. The system binds accessibility services itself, so this does not turn the service off. It stays enabled until the user disables it.

## Exception Handling

`BotService` subscribes to `ExceptionEvent` with the default `ThreadMode.POSTING`, so the handler runs on whichever thread posted the event.

| `event.exception` | Notification | Other effects |
|---|---|---|
| `InterruptedException` | "Completed successfully with no errors." | Treated as a manual stop. No cleanup is triggered from here. |
| Anything else | Title "Encountered Exception", expandable text with the exception's class name and "Tap me to see more details." | Stack trace logged to [[MessageLog]] and queued for [[DiscordUtils]] (split in two if 2,500 characters or longer). Waits 2 seconds if Discord is enabled so the queue can flush, then runs `performCleanUp()`. |

> [!WARNING]
> Exceptions thrown inside your `StartEvent` subscriber are **caught by EventBus** and never reach `BotService`'s own `try`/`catch`. EventBus logs them and posts a `SubscriberExceptionEvent`. Catch exceptions in your entry point and post `ExceptionEvent(e)` yourself, as shown on [[EventBus Events]].

## Companion Members

| Member | Type | Description |
|---|---|---|
| `isRunning` | `@Volatile Boolean` | `true` from the tap that starts a run until `performCleanUp()`. Read by [[ImageUtils]], [[MyAccessibilityService]], [[ScreenStateReceiver]] and [[AppUpdater]]. Treat it as read-only. |
| `interruptBotThread()` | Function | Interrupts the bot thread if one was ever created. Used by [[ScreenStateReceiver]]. |

> [!WARNING]
> Call `MyAccessibilityService.disableGestures()` **before** `interruptBotThread()` if you stop a run from your own code. Otherwise a gesture that is already being prepared can still be dispatched while the interrupt is handled.

## Settings Read

| Category | Key | Default | Effect |
|---|---|---|---|
| `discord` | `enableDiscordNotifications` | `false` | Starts the [[DiscordUtils]] loop for this run |
| `debug` | `enableDebugMode` | `false` | Sets `MessageLog.debugMode` for this run |
| `debug` | `enableScreenRecording` | `false` | Starts [[ScreenRecorder]] for this run (through [[SharedData]]) |

Settings are read at the moment the run starts, so changes take effect on the next tap.

## Notes

- `onStartCommand()` returns `START_NOT_STICKY`. If Android kills the service it stays dead until the host starts [[MediaProjectionService]] again.
- The notification's content intent opens the host app's launcher activity, found through `packageManager.getLaunchIntentForPackage()`. An app without a launcher activity will crash here.
- `app_name` comes from resources, so override it in your app to get your app's name in the toast.
