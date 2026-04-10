# MyAccessibilityService

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.MyAccessibilityService`

**Type:** Android `AccessibilityService`
**Source:** [MyAccessibilityService.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/MyAccessibilityService.kt)

## Overview

`MyAccessibilityService` is the gesture engine of the automation framework. It extends Android's `AccessibilityService` to programmatically dispatch tap, long press, swipe, and scroll gestures on the device screen. It also handles pasting text into `EditText` fields via accessibility actions.

Because `AccessibilityService` requires a static reference for `dispatchGesture()` to work from other classes, this service maintains a singleton `instance` that other components retrieve via `getInstance()`.

## Setup

The user must manually enable this service in **Settings > Accessibility** on their device. The service is declared in `AndroidManifest.xml` and configured via `xml/accessibility_service_config.xml`.

Once enabled, the service calls `onServiceConnected()` which stores the static instance reference and displays a Toast confirmation.

## Gesture Safety System

A critical safety mechanism prevents gestures from being dispatched after the bot has been stopped or the device goes to sleep:

| Flag | Type | Description |
|---|---|---|
| `isGestureAllowed` | `@Volatile Boolean` | Global gate for all gesture dispatch. Set to `false` by `disableGestures()`, `true` by `enableGestures()`. |

Every gesture method (`tap`, `swipe`, `scroll`) checks both `isGestureAllowed` and `Thread.currentThread().isInterrupted` before dispatching. If either condition fails:

- **`isGestureAllowed` is false** — the method returns `false` immediately (no-op).
- **Thread is interrupted** — throws `InterruptedException` to unwind the bot thread.

This two-layer check ensures that gestures stop immediately when:
- The user taps the stop button (`BotService` interrupts the thread).
- The device screen turns off (`ScreenStateReceiver` disables gestures then interrupts).

### Gesture Flow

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

## Public Methods

### `tap(x, y, imageName?, longPress?, pressDuration?, taps?)`

Creates a tap gesture at the specified screen coordinates.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `x` | `Double` | — | X coordinate on screen |
| `y` | `Double` | — | Y coordinate on screen |
| `imageName` | `String?` | `null` | Template image name for tap randomization. If provided, the tap location is randomized within the image's bounding box (25-75% of width/height). If `null`, taps at the exact coordinates. |
| `longPress` | `Boolean` | `false` | Whether to perform a long press instead of a tap |
| `pressDuration` | `Double` | `1.0` | Duration of the long press in seconds (only used when `longPress = true`) |
| `taps` | `Int` | `1` | Number of consecutive taps to perform |

**Returns:** `Boolean` — `true` if the gesture was dispatched successfully.

**Tap Randomization:** When `imageName` is provided, the method loads the template image from assets to get its dimensions, then randomizes the tap location within the center 50% of the image bounds. This makes taps appear more human-like and avoids always hitting the exact center pixel.

### `scroll(scrollDown?, duration?)`

Creates a vertical scroll gesture.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `scrollDown` | `Boolean` | `true` | `true` to scroll down, `false` to scroll up |
| `duration` | `Long` | `500L` | Duration of the scroll gesture in milliseconds |

**Returns:** `Boolean` — `true` if the gesture was dispatched successfully.

The scroll path is calculated dynamically based on the device's screen dimensions. Special handling exists for screens with widths of 1600px and 2650px (tablets).

### `swipe(oldX, oldY, newX, newY, duration?)`

Creates a swipe gesture from one point to another.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `oldX` | `Float` | — | Starting X coordinate |
| `oldY` | `Float` | — | Starting Y coordinate |
| `newX` | `Float` | — | Ending X coordinate |
| `newY` | `Float` | — | Ending Y coordinate |
| `duration` | `Long` | `500L` | Duration of the swipe in milliseconds |

**Returns:** `Boolean` — `true` if the gesture was dispatched successfully.

## Static Utility Methods

### `getInstance()`

Returns the singleton instance. Throws `IllegalStateException` if:
- The service hasn't been initialized (not enabled in Accessibility settings).
- `BotService.isRunning` is `false`.

### `enableGestures()` / `disableGestures()`

Enable or disable the gesture dispatch gate. Called by `BotService` (enable on start) and `ScreenStateReceiver` (disable on screen off).

### `checkInterruption()`

Checks if the current thread has been interrupted and throws `InterruptedException` if so. Can be called from your automation code between operations to ensure responsive stopping.

### `checkStatus(context)`

Checks if the AccessibilityService is currently running by querying `ActivityManager`.

**Returns:** `Boolean` — `true` if the service is alive.

## Text Input (Paste)

The service intercepts `AccessibilityEvent` to paste text into focused `EditText` fields:

1. Set `MyAccessibilityService.enableTextToPaste = true` and `MyAccessibilityService.textToPaste = "your text"`.
2. When an `AccessibilityEvent` fires on an `EditText`, the service pastes the text.
3. On Android O+, it uses `ACTION_SET_TEXT` directly.
4. On older versions, it uses the clipboard (`ACTION_PASTE` via `ClipboardManager`).
5. After pasting, `textToPaste` is reset to `""` to prevent re-triggering.

## Known Issues

- **Force-stop bug:** Android's AccessibilityService has a [known native bug](https://stackoverflow.com/questions/67410929/accessibility-service-does-not-restart-when-manually-re-enabled-after-app-force) where it does not restart properly when manually re-enabled after the app is force-stopped. Users may need to toggle the service off and on again.
