# ScreenStateReceiver

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.ScreenStateReceiver`

**Type:** `BroadcastReceiver`
**Source:** [`ScreenStateReceiver.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/ScreenStateReceiver.kt)

---

## Overview

`ScreenStateReceiver` detects when the device screen turns on or off. Its primary purpose is to **gracefully stop the bot when the device goes to sleep**, preventing gestures from being dispatched on a sleeping device.

> [!WARNING]
> Without this receiver, the bot would continue tapping and swiping on a locked/sleeping screen — wasting battery, causing unintended actions, and potentially destabilizing the system.

## Registration

> [!IMPORTANT]
> This receiver **must be registered dynamically** at runtime — it cannot be declared in `AndroidManifest.xml` because `ACTION_SCREEN_OFF` and `ACTION_SCREEN_ON` are only delivered to dynamically registered receivers.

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

| Method | Description |
|---|---|
| `register(context)` | Registers for `ACTION_SCREEN_OFF` and `ACTION_SCREEN_ON`. No-op if already registered. |
| `unregister(context)` | Unregisters the receiver. No-op if not registered. |

## Behavior

### Screen Off (`ACTION_SCREEN_OFF`)

When the screen turns off and `BotService.isRunning == true`:

1. **Disables gestures** — `MyAccessibilityService.disableGestures()`
2. **Interrupts the bot thread** — `BotService.interruptBotThread()`
3. **Logs the event** — writes to [[MessageLog]]
4. **Updates the notification** — "Bot stopped: Device went to sleep."

> [!CAUTION]
> The order matters: gestures are disabled **before** the thread is interrupted to ensure no gestures slip through during the interrupt handling.

### Screen On (`ACTION_SCREEN_ON`)

Currently logged for informational purposes only. No automatic action is taken — the user must manually restart the bot.
