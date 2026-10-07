# MyAccessibilityService

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.MyAccessibilityService`

**Type:** Android `AccessibilityService`
**Source:** [`MyAccessibilityService.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/MyAccessibilityService.kt)

---

## Overview

`MyAccessibilityService` is the library's gesture engine. It uses `AccessibilityService.dispatchGesture()` to tap, long press, swipe and scroll anywhere on screen, and it can paste text into `EditText` fields through accessibility actions.

> [!IMPORTANT]
> The user must enable this service in **Settings > Accessibility** before any gesture can be dispatched. Apps cannot turn it on for the user. Check with `MyAccessibilityService.checkStatus(context)` and send the user to `Settings.ACTION_ACCESSIBILITY_SETTINGS` if it is off.

## Manifest Declaration

Declare it in your app's manifest. The `accessibility_service_config` XML is provided by the library.

```xml
<service
    android:name="com.steve1316.automation_library.utils.MyAccessibilityService"
    android:exported="false"
    android:label="@string/accessibility_service_label"
    android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
    <intent-filter>
        <action android:name="android.accessibilityservice.AccessibilityService" />
    </intent-filter>
    <meta-data
        android:name="android.accessibilityservice"
        android:resource="@xml/accessibility_service_config" />
</service>
```

The bundled config listens to all event types (`typeAllMask`) with a `notificationTimeout` of 1000 ms, and sets `canPerformGestures` and `canRetrieveWindowContent`. Both flags are required. The description shown in Settings comes from the `accessibility_service_description` string, which you can override. The library does **not** define `accessibility_service_label`, so your app must.

## Getting the Instance

```kotlin
val gestures = MyAccessibilityService.getInstance()
gestures.tap(540.0, 1200.0)
```

`getInstance()` throws `IllegalStateException` when:

- the service has never connected in this process ("Accessibility Service not initialized. Disable and re-enable the Accessibility Service."), or
- no run is in progress, i.e. `BotService.isRunning` is `false` ("Accessibility Service is not running.").

Call it from inside your `StartEvent` handler, not when your app starts.

## Gesture Safety

Every gesture method checks two things before dispatching anything:

```mermaid
flowchart TD
    A[tap / swipe / scroll] --> B{isGestureAllowed?}
    B -- No --> C[Log a warning, return false]
    B -- Yes --> D{Current thread interrupted?}
    D -- Yes --> E[Throw InterruptedException]
    D -- No --> F[Build GestureDescription and dispatch]
    F --> G[Sleep for the gesture's duration]
    G --> H[Return dispatch result]
```

| Flag / call | Description |
|---|---|
| `isGestureAllowed` (`@Volatile`) | Global gate. `false` makes every gesture a no-op that returns `false`. |
| `disableGestures()` | Sets the gate to `false`. Called by [[ScreenStateReceiver]] when the screen turns off. |
| `enableGestures()` | Sets the gate to `true`. Called by [[BotService]] at the start of every run. |
| `checkInterruption()` | Throws `InterruptedException` if the current thread is interrupted. Call it in your own loops so a stop request is noticed quickly. |

Because the waits use `Thread.sleep()`, an interrupt that arrives while a gesture is in progress also surfaces as an `InterruptedException`.

## Gesture Methods

All coordinates are **device pixels**, the same space as the `Point`s returned by [[ImageUtils]]. Each method blocks the calling thread until the gesture has had time to finish, so call them from the bot thread.

### `tap(x, y, imageName?, longPress?, pressDuration?, taps?)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `x`, `y` | `Double` | - | Target point on screen |
| `imageName` | `String?` | `null` | Template name used to randomize the tap point. See below. |
| `longPress` | `Boolean` | `false` | Hold instead of tapping |
| `pressDuration` | `Double` | `1.0` | Hold time in seconds. Only used when `longPress` is `true`. |
| `taps` | `Int` | `1` | How many times to repeat the gesture |

**Returns:** `Boolean` - whether the **first** gesture was accepted by `dispatchGesture()`. This tells you the system queued the gesture, not that the app reacted to it.

Timing: `dispatchGesture()` is asynchronous, and the method sleeps while the gesture plays. A tap (a 1 ms stroke) blocks for about 100 ms, and a long press for about `pressDuration`. Repeated taps reuse the same point and check for interruption and the gesture gate before each repeat.

**Tap randomization.** When `imageName` is given, the library opens `assets/<SharedData.templateSubfolderPathName>/<imageName>.<SharedData.templateImageExt>` to get the template's size, then picks a random point in the middle half of that box (25% to 75% of the width and height) around `(x, y)`. If the asset is missing it logs an error and uses a 25x25 box. With `imageName = null` the exact point is used.

> [!NOTE]
> The template size used for randomization is the unscaled asset size. On devices where templates are matched at a scale other than 1.0, the random box is the asset's original size, not the matched size.

### `swipe(oldX, oldY, newX, newY, duration?)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `oldX`, `oldY` | `Float` | - | Start point |
| `newX`, `newY` | `Float` | - | End point |
| `duration` | `Long` | `500L` | Stroke duration in milliseconds |

**Returns:** `Boolean` - the dispatch result. Blocks for `duration`.

### `scroll(scrollDown?, duration?)`

A vertical swipe derived from `Resources.getSystem().displayMetrics`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `scrollDown` | `Boolean` | `true` | `true` swipes upward (reveals content below). `false` swipes downward. |
| `duration` | `Long` | `500L` | Stroke duration in milliseconds |

| Screen width | X position | Swipe span |
|---|---|---|
| 1600 px or 2650 px (tablets) | 20% of width | 60% to 40% of height |
| Anything else | Center | 75% to 25% of height |

**Returns:** `Boolean` - the dispatch result. Blocks for `duration`.

## Pasting Text

The service can fill an `EditText` in another app:

```kotlin
MyAccessibilityService.enableTextToPaste = true
MyAccessibilityService.textToPaste = "hello world"

// Tap the field so it emits an accessibility event.
gestures.tap(fieldX, fieldY)
```

On the next accessibility event whose source is an `EditText`:

1. **Android 8.0+** - `ACTION_SET_TEXT` replaces the field's text with `textToPaste`.
2. **Older versions** - the field is long-pressed, the text is put on the clipboard, and `ACTION_PASTE` is performed.
3. `textToPaste` is cleared afterwards, whether or not it worked, so the paste happens once.

`enableTextToPaste` is **not** cleared. Set it back to `false` when you are done. Because of the 1000 ms `notificationTimeout`, the paste can lag the tap by up to a second.

## Other Companion Members

| Member | Description |
|---|---|
| `checkStatus(context)` | Returns `true` if a service whose class name contains `MyAccessibilityService` is running for this app. |
| `enableTextToPaste`, `textToPaste` | Paste configuration, see above. |

## Known Issues

> [!CAUTION]
> Android has a [long-standing bug](https://stackoverflow.com/questions/67410929/accessibility-service-does-not-restart-when-manually-re-enabled-after-app-force) where an accessibility service does not reconnect after the app is force-stopped, even though Settings shows it as enabled. If `getInstance()` reports "not initialized", ask the user to turn the service off and on again. The "Accessibility Service ... is now running." toast confirms it reconnected.
