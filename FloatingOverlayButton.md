# FloatingOverlayButton

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.FloatingOverlayButton`

**Type:** Class (manages overlay `View` instances)
**Source:** [`FloatingOverlayButton.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/FloatingOverlayButton.kt)

---

## Overview

`FloatingOverlayButton` renders and manages the draggable start/stop button that floats on top of all other apps. It handles rendering, drag placement, guidance overlays, drag-to-dismiss, and position persistence.

## User Interaction Flow

```mermaid
stateDiagram-v2
    [*] --> Idle: Service starts
    Idle --> Tapped: Quick tap
    Tapped --> Running: Bot starts
    Running --> Tapped: Quick tap
    Tapped --> Idle: Bot stops

    Idle --> Dragging: Drag or long-press
    Running --> Dragging: Drag or long-press
    Dragging --> Idle: Release (repositioned)
    Dragging --> Dismissed: Release over dismiss target
    Dismissed --> [*]: Service destroyed
```

### Tap vs. Drag Detection

| Interaction | Trigger | Result |
|---|---|---|
| **Tap** | `ACTION_DOWN` → `ACTION_UP` within `touchSlop` | Fires `onClickListener` (start/stop bot) |
| **Drag** | `ACTION_MOVE` exceeding `touchSlop` | Shows dismiss target + guidance; saves position on release |
| **Long press + drag** | Hold for `LongPressTimeout` then move | Same as drag |

## Animations

Three XML animations cycle based on bot state:

| Animation | When Active |
|---|---|
| `play_button_animation` / `play_button_animation_alt` | Bot is idle (alternating loop) |
| `stop_button_animation` | Bot is running |

## Guidance Overlays

> [!TIP]
> Set `SharedData.guidanceRegions` to an array of `[x, y, width, height]` regions (based on baseline 1080x2340) to show semi-transparent highlighted rectangles and a tooltip when the button is dragged outside those regions.

```kotlin
SharedData.guidanceRegions = arrayOf(
    intArrayOf(800, 100, 250, 250)
)
```

If `guidanceRegions` is empty, the entire screen is valid (no guidance shown). Regions are automatically scaled to the current device resolution.

## Drag-to-Dismiss

When the user drags the button to the dismiss target at the bottom-center of the screen:

1. `onDismissListener` fires.
2. [[BotService]] interrupts the thread, performs cleanup, and destroys the service.

The dismiss target provides visual hover feedback when the button is over it.

## Button Sizing

| SharedData Property | Default | Setting Key |
|---|---|---|
| `overlayButtonSizeDP` | 40dp (DPI ≥ 400) / 50dp | `misc.overlayButtonSizeDP` |
| `overlayDismissButtonSizeDP` | 50dp (DPI ≥ 400) / 72dp | `misc.overlayDismissButtonSizeDP` |

## Position Persistence

> [!NOTE]
> The button's `(x, y)` position is saved to `SharedPreferences` (key: `"OverlayPrefs"`) every time a drag ends. On the next service start, the saved position is restored.

## Public API

| Method | Description |
|---|---|
| `setOnClickListener(listener)` | Register a callback for tap events (start/stop) |
| `setOnDismissListener(listener)` | Register a callback for dismiss events |
| `setRunningState(running)` | Update the icon and animation to match bot state |
| `cleanup()` | Remove all views from WindowManager and release resources |

## Configuration Object

The `OverlayConfig` object provides feature toggles:

| Flag | Default | Description |
|---|---|---|
| `ENABLE_GUIDANCE_OVERLAYS` | `true` | Show guidance regions during drag |
| `ENABLE_DISMISS_DRAG` | `true` | Enable the drag-to-dismiss target |
