# FloatingOverlayButton

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.FloatingOverlayButton`

**Type:** Class (manages overlay `View` instances)
**Source:** [FloatingOverlayButton.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/FloatingOverlayButton.kt)

## Overview

`FloatingOverlayButton` renders and manages the draggable start/stop button that floats on top of all other apps. It handles:

- **Rendering** the play/stop icon with animated pulsing effects.
- **Drag placement** — the user can drag the button anywhere on screen.
- **Guidance overlays** — optional highlighted regions that suggest optimal button placement.
- **Drag-to-dismiss** — long-press and drag to a dismiss target to close the overlay and stop all services.
- **Position persistence** — the button's last position is saved to `SharedPreferences` and restored on next launch.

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

The button distinguishes between taps and drags using Android's `touchSlop` threshold:

- **Tap:** `ACTION_DOWN` → `ACTION_UP` with movement less than `touchSlop`. Triggers the `onClickListener` (start/stop bot).
- **Drag:** `ACTION_DOWN` → `ACTION_MOVE` exceeding `touchSlop`. Shows dismiss target and guidance overlays. On `ACTION_UP`, saves the new position.
- **Long press + drag:** `ACTION_DOWN` held for `ViewConfiguration.getLongPressTimeout()` → shows dismiss target. Subsequent `ACTION_MOVE` drags the button.

## Animations

Three XML animations cycle based on the bot state:

| Animation | File | When Active |
|---|---|---|
| `playButtonAnimation` | `R.anim.play_button_animation` | Bot is idle (alternates with alt) |
| `playButtonAnimationAlt` | `R.anim.play_button_animation_alt` | Bot is idle (alternates with main) |
| `stopButtonAnimation` | `R.anim.stop_button_animation` | Bot is running |

Each animation has a listener that chains to the next animation when it ends, creating a continuous loop. When `setRunningState()` is called, the current animation is cleared and the appropriate one starts.

## Guidance Overlays

When `SharedData.guidanceRegions` is set (an array of `[x, y, width, height]` regions based on the baseline 1080x2340 resolution), the system shows semi-transparent highlighted rectangles and a tooltip when the button is dragged outside these regions.

- Regions are automatically scaled to the current device resolution.
- A brief "flash" animation plays when the overlay first appears to hint that the button can be moved.
- If `guidanceRegions` is empty, the entire screen is valid (no guidance shown).

### Configuring Guidance Regions

In your app, before starting the service:

```kotlin
// Suggest the button be placed in the top-right area (based on 1080x2340)
SharedData.guidanceRegions = arrayOf(
    intArrayOf(800, 100, 250, 250)
)
```

## Drag-to-Dismiss

When the user drags the button (or long-presses then drags), a dismiss target appears at the bottom-center of the screen. Dragging the button over this target and releasing triggers the `onDismissListener`, which in `BotService`:

1. Interrupts the bot thread.
2. Performs cleanup.
3. Stops `MediaProjectionService`.
4. Destroys the `BotService`.

The dismiss target provides visual feedback (hover state) when the button is over it.

## Button Sizing

The button size is configurable via settings:

| SharedData Property | Default | Description |
|---|---|---|
| `overlayButtonSizeDP` | 40dp (DPI ≥ 400) or 50dp | Overlay button size in density-independent pixels |
| `overlayDismissButtonSizeDP` | 50dp (DPI ≥ 400) or 72dp | Dismiss target size in density-independent pixels |

These are read from `SettingsHelper` under the `misc` category (`overlayButtonSizeDP`, `overlayDismissButtonSizeDP`).

## Position Persistence

The button's `(x, y)` position is saved to `SharedPreferences` (key: `"OverlayPrefs"`) every time a drag ends. On the next service start, the saved position is restored so the button appears where the user last placed it.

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
