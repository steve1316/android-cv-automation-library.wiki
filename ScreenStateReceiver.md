# ScreenStateReceiver

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.ScreenStateReceiver`

**Type:** `BroadcastReceiver` with static `register()` / `unregister()` helpers
**Source:** [`ScreenStateReceiver.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/ScreenStateReceiver.kt)

---

## Overview

`ScreenStateReceiver` stops a run when the device screen turns off. Without it, the bot keeps "tapping" a locked screen, which wastes battery and can do unexpected things once the screen comes back on.

## Registering

> [!IMPORTANT]
> `ACTION_SCREEN_OFF` and `ACTION_SCREEN_ON` are only delivered to receivers registered at runtime. Declaring this receiver in the manifest does nothing.

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        ScreenStateReceiver.register(applicationContext)
    }

    override fun onDestroy() {
        ScreenStateReceiver.unregister(applicationContext)
        super.onDestroy()
    }
}
```

Use the **application context** for both calls. A receiver registered on an activity context is tied to that activity and leaks or throws when the activity is recreated.

| Method | Description |
|---|---|
| `register(context)` | Registers one shared instance for screen on and off. Does nothing if already registered. Errors are logged, not thrown. |
| `unregister(context)` | Unregisters it. Does nothing if not registered. |

> [!NOTE]
> The receiver lives as long as whatever registered it. If your activity unregisters in `onDestroy()` while the services keep running in the background, the screen-off protection goes away with the activity. Register from your `Application` class instead if you need it for the whole process lifetime.

## Behavior

### Screen off

If `BotService.isRunning` is `true`:

1. `MyAccessibilityService.disableGestures()` - from now on every gesture returns `false` without touching the screen.
2. `BotService.interruptBotThread()` - your code gets an `InterruptedException` at its next sleep or `checkInterruption()` call. Gestures do **not** throw here: because step 1 already closed the gate, `tap()`, `swipe()` and `scroll()` return `false` before they check the interrupt. Check their return value, or call `checkInterruption()` in your loops.
3. Logs "Bot stopped: Device went to sleep." to [[MessageLog]].
4. Updates the notification with the same text.

> [!CAUTION]
> Gestures are disabled **before** the interrupt so that a gesture already being prepared cannot slip through while the interrupt is handled. Keep this order if you stop runs from your own code.

The services stay up and the floating button stays visible. The run ends through the normal cleanup path once your entry point returns.

### Screen on

Only logged. Nothing restarts automatically. Gestures are re-enabled when the user starts the next run.
