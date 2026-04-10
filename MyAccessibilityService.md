# MyAccessibilityService

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.MyAccessibilityService`

**Type:** Android `AccessibilityService`
**Source:** [`MyAccessibilityService.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/MyAccessibilityService.kt)

---

## Overview

`MyAccessibilityService` is the gesture engine of the automation framework. It extends Android's `AccessibilityService` to programmatically dispatch tap, long press, swipe, and scroll gestures on the device screen. It also handles pasting text into `EditText` fields via accessibility actions.

> [!IMPORTANT]
> The user must manually enable this service in **Settings > Accessibility** on their device before the framework can dispatch any gestures.

## Gesture Safety System

A critical safety mechanism prevents gestures from being dispatched after the bot has been stopped or the device goes to sleep:

```mermaid
flowchart TD
    A[Gesture method called] --> B{isGestureAllowed?}
    B -- No --> C[Return false / no-op]
    B -- Yes --> D{Thread interrupted?}
    D -- Yes --> E[Throw InterruptedException]
    D -- No --> F[Build GestureDescription]
    F --> G[dispatchGesture]
    G --> H[Wait for completion]
    H --> I[Return result]
```

| Flag | Type | Description |
|---|---|---|
| `isGestureAllowed` | `@Volatile Boolean` | Global gate for all gesture dispatch. Set to `false` by `disableGestures()`, `true` by `enableGestures()`. |

> [!NOTE]
> Every gesture method (`tap`, `swipe`, `scroll`) checks **both** `isGestureAllowed` and `Thread.currentThread().isInterrupted` before dispatching. This two-layer check ensures gestures stop immediately when the bot is stopped or the device sleeps.

## Public Methods

### `tap(x, y, imageName?, longPress?, pressDuration?, taps?)`

Creates a tap gesture at the specified screen coordinates.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `x` | `Double` | — | X coordinate on screen |
| `y` | `Double` | — | Y coordinate on screen |
| `imageName` | `String?` | `null` | Template image name for tap randomization[^1] |
| `longPress` | `Boolean` | `false` | Whether to perform a long press |
| `pressDuration` | `Double` | `1.0` | Duration of the long press in seconds |
| `taps` | `Int` | `1` | Number of consecutive taps to perform |

**Returns:** `Boolean` — `true` if the gesture was dispatched successfully.

[^1]: When `imageName` is provided, the tap location is randomized within the center 50% of the template image's bounding box (25-75% of width/height), making taps appear more human-like. If `null`, taps at the exact coordinates.

### `scroll(scrollDown?, duration?)`

Creates a vertical scroll gesture.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `scrollDown` | `Boolean` | `true` | `true` to scroll down, `false` to scroll up |
| `duration` | `Long` | `500L` | Duration of the scroll gesture in milliseconds |

**Returns:** `Boolean` — `true` if dispatched successfully.

> [!TIP]
> The scroll path is calculated dynamically based on screen dimensions. Special handling exists for screens with widths of 1600px and 2650px (tablets).

### `swipe(oldX, oldY, newX, newY, duration?)`

Creates a swipe gesture from one point to another.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `oldX` | `Float` | — | Starting X coordinate |
| `oldY` | `Float` | — | Starting Y coordinate |
| `newX` | `Float` | — | Ending X coordinate |
| `newY` | `Float` | — | Ending Y coordinate |
| `duration` | `Long` | `500L` | Duration of the swipe in milliseconds |

**Returns:** `Boolean` — `true` if dispatched successfully.

## Static Utility Methods

| Method | Description |
|---|---|
| `getInstance()` | Returns the singleton instance. Throws `IllegalStateException` if the service isn't initialized or [[BotService]] isn't running. |
| `enableGestures()` | Enables the gesture dispatch gate. Called by [[BotService]] on start. |
| `disableGestures()` | Disables the gesture dispatch gate. Called by [[ScreenStateReceiver]] on screen off. |
| `checkInterruption()` | Throws `InterruptedException` if the current thread is interrupted. Call between operations for responsive stopping. |
| `checkStatus(context)` | Returns `true` if the service is alive (queries `ActivityManager`). |

## Text Input (Paste)


The service intercepts `AccessibilityEvent` to paste text into focused `EditText` fields:

1. Set `MyAccessibilityService.enableTextToPaste = true` and `MyAccessibilityService.textToPaste = "your text"`.
2. When an `AccessibilityEvent` fires on an `EditText`, the service pastes the text.
3. On **Android O+**, it uses `ACTION_SET_TEXT` directly.
4. On **older versions**, it uses the clipboard (`ACTION_PASTE` via `ClipboardManager`).
5. After pasting, `textToPaste` is reset to `""` to prevent re-triggering.


## Known Issues

> [!CAUTION]
> Android's AccessibilityService has a [known native bug](https://stackoverflow.com/questions/67410929/accessibility-service-does-not-restart-when-manually-re-enabled-after-app-force) where it does not restart properly when manually re-enabled after the app is force-stopped. Users may need to toggle the service off and on again.
