# ScreenStateReceiver

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.ScreenStateReceiver`

**Type:** `BroadcastReceiver`
**Source:** [ScreenStateReceiver.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/ScreenStateReceiver.kt)

## Overview

`ScreenStateReceiver` detects when the device screen turns on or off. Its primary purpose is to **gracefully stop the bot when the device goes to sleep**, preventing gestures from being dispatched on a sleeping device (which could cause unintended behavior or system issues).

## Why This Is Important

When the device screen turns off, Android's `AccessibilityService` can still dispatch gestures. Without this receiver, the bot would continue tapping and swiping on a locked/sleeping screen, which:

- Wastes battery and resources.
- Could trigger unintended actions when the screen wakes up.
- May cause the system to behave unpredictably.

## Registration

This receiver **must be registered dynamically** at runtime — it cannot be declared in `AndroidManifest.xml` because `ACTION_SCREEN_OFF` and `ACTION_SCREEN_ON` are only delivered to dynamically registered receivers.

### In Your Activity

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        ScreenStateReceiver.register(this)
    }

    override fun onDestroy() {
        super.onDestroy()
        ScreenStateReceiver.unregister(this)
    }
}
```

### Static Methods

| Method | Description |
|---|---|
| `register(context)` | Registers the receiver for `ACTION_SCREEN_OFF` and `ACTION_SCREEN_ON`. No-op if already registered. |
| `unregister(context)` | Unregisters the receiver. No-op if not registered. |

Both methods are safe to call multiple times — they track registration state internally.

## Behavior

### Screen Off (`ACTION_SCREEN_OFF`)

When the screen turns off and the bot is running (`BotService.isRunning == true`):

1. **Disables gestures** — calls `MyAccessibilityService.disableGestures()` to immediately prevent any further gesture dispatch.
2. **Interrupts the bot thread** — calls `BotService.interruptBotThread()` to stop the automation logic.
3. **Logs the event** — writes "Bot stopped: Device went to sleep." to `MessageLog`.
4. **Updates the notification** — shows "Bot stopped: Device went to sleep." in the status notification.

> The order matters: gestures are disabled **before** the thread is interrupted to ensure no gestures slip through during the interrupt handling.

If the bot is not running, the event is logged but no action is taken.

### Screen On (`ACTION_SCREEN_ON`)

Currently logged for informational purposes only. No automatic action is taken — the user must manually restart the bot.
