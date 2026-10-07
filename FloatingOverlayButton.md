# FloatingOverlayButton

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.FloatingOverlayButton`

**Type:** `class FloatingOverlayButton(context: Context, windowManager: WindowManager)`
**Source:** [`FloatingOverlayButton.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/FloatingOverlayButton.kt)

---

## Overview

`FloatingOverlayButton` is the round play/stop button that floats above every app while the services are running. It handles:

- Drawing the button and its idle and running animations.
- Telling taps apart from drags and long presses.
- **Guidance overlays** that highlight where the button should be placed so it does not cover what the bot needs to see.
- **Drag to dismiss**, an X target at the bottom of the screen that shuts the services down.
- Remembering where the user left the button.

[[BotService]] creates it in `onCreate()` and is the only owner. You configure it through [[SharedData]] and settings, not by calling it directly.

> [!IMPORTANT]
> The button is a `TYPE_APPLICATION_OVERLAY` window (`TYPE_SYSTEM_ALERT` before Android 8.0), so the app needs the `SYSTEM_ALERT_WINDOW` permission and the user must grant "Display over other apps". Without it, creating the button fails when [[BotService]] starts.

## Interaction

```mermaid
stateDiagram-v2
    [*] --> Idle: BotService created
    Idle --> Running: tap
    Running --> Idle: tap, or run ends
    Idle --> Moving: drag past touch slop, or long press
    Running --> Moving: drag past touch slop, or long press
    Moving --> Idle: release while idle (position saved)
    Moving --> Running: release while a run is active (position saved)
    Moving --> Dismissed: release over the X target
    Dismissed --> [*]: services stopped
```

| Gesture | Detected when | Result |
|---|---|---|
| Tap | Finger lifts without moving past the system touch slop and before the long-press timeout | Click listener: [[BotService]] starts or stops the run |
| Drag | Finger moves past the touch slop | Shows the dismiss target and guidance, moves the button |
| Long press | Finger held for `ViewConfiguration.getLongPressTimeout()` | Same as a drag, without needing to move first |
| Release over the X | Button center is inside the dismiss circle on release | Dismiss listener: [[BotService]] stops everything |

Moving the button never starts or stops a run.

## Guidance Regions

Some games or apps put important UI in the same corner every time. Guidance regions let you tell users where the button is safe to park.

```kotlin
// Set before starting MediaProjectionService. Coordinates are for the 1080x2340 baseline.
SharedData.guidanceRegions = arrayOf(
    intArrayOf(520, 0, 280, 110),     // x, y, width, height
    intArrayOf(200, 2215, 300, 120),
)
```

| Rule | Behavior |
|---|---|
| Empty array (default) | The whole screen is allowed and no guidance is ever shown. |
| Scaling | `x` and `width` scale by `screenWidth / 1080`. `y` and `height` scale by `screenHeight / 2340`. |
| Display cutout | The top cutout (notch) height is added to every region's `y` on Android 10+. |
| `width <= 0` or `height <= 0` | Means "to the right edge" or "to the bottom edge". |
| Regions past the bottom edge | Moved up until they fit. |
| Entries with fewer than 4 values | Ignored. |

When the button is created, the regions flash three times (one second each) to show users the button can be moved. While dragging, the regions and a tooltip ("Recommended to place the button inside the highlighted area(s).") are shown whenever the button's center is **outside** every region, and hidden when it is inside one. The button is never forced into a region. The regions are only advice.

> [!NOTE]
> The regions are read once, when the button is created. Changing `SharedData.guidanceRegions` later has no effect until [[BotService]] is created again.

### Why each region is its own window

Each highlight is added to `WindowManager` as a separate window sized to its region, with `FLAG_NOT_TOUCHABLE`. On Android 12+, the system drops touches that pass through an overlay window owned by another app ("untrusted touches"). A single full-screen highlight window would make taps anywhere on the screen fail while guidance is visible. With one window per region, only the highlighted areas are covered.

## Drag to Dismiss

While the button is being moved, a dark circle with an X appears near the bottom center of the screen. It grows to 1.2x while the button's center is over it. Releasing there calls the dismiss listener, and [[BotService]] interrupts any run, stops [[MediaProjectionService]] and stops itself.

The target sits `32dp` plus 150 px (displays at 400 DPI or more) or 50 px (otherwise) above the bottom edge.

## Overlay Windows

The button, each guidance region, the tooltip and the dismiss target are separate `WindowManager` windows. Since v2.8.0:

- **They are added one per frame.** Each new window allocates and draws its first surface while the main thread waits. Adding every window in the same frame froze the screen for over 300 ms on emulators. The guidance and dismiss windows are added first and the button last, so the button stays on top. The windows therefore appear over the first few frames after [[BotService]] starts. `cleanup()` cancels any that have not been added yet.
- **Hidden windows keep their surface.** The guidance, tooltip and dismiss windows are shown and hidden by setting the window's alpha to 1 or 0, not by hiding the view. Hiding the view made `WindowManager` destroy the surface, so every show had to allocate and draw a new one on the main thread. A window at zero alpha keeps its surface and is skipped by the compositor. Because these windows are not touchable, the untrusted-touch filter ignores them too.

## Sizing

| Setting | SharedData property | Default |
|---|---|---|
| `misc.overlayButtonSizeDP` | `overlayButtonSizeDP` | 40 dp on displays of 400 DPI or more, else 50 dp |
| `misc.overlayDismissButtonSizeDP` | `overlayDismissButtonSizeDP` | 50 dp on displays of 400 DPI or more, else 72 dp |

dp values are converted with `SharedData.displayDensity`, falling back to the system density before the virtual display exists.

## Position Persistence

On every drag release the button's window position is written to `SharedPreferences` file `OverlayPrefs` (keys `lastX`, `lastY`). A new button starts at the saved position, or at the screen center the first time.

## Animations

| Resource | Plays while |
|---|---|
| `anim/play_button_animation_alt` (repeats) | Idle |
| `anim/stop_button_animation` (repeats) | A run is active |

`play_button_animation` is also loaded and loops itself once started, but the button only starts the `_alt` variant. Icons are `drawable/play_circle_filled` and `drawable/stop_circle_filled`. Your app can replace any of these by defining a resource with the same name.

## Public API

| Method | Description |
|---|---|
| `setOnClickListener(listener: () -> Unit)` | Called on a tap |
| `setOnDismissListener(listener: () -> Unit)` | Called on release over the X target |
| `setRunningState(running: Boolean)` | Switches icon and animation. Must be called on the main thread. |
| `cleanup()` | Removes the button, guidance and dismiss windows. Safe to call more than once. |

## Feature Flags

`OverlayConfig` is a top-level object in the same file:

| Constant | Value | Effect when `false` |
|---|---|---|
| `ENABLE_GUIDANCE_OVERLAYS` | `true` | No guidance regions, no flashing, and the whole screen counts as allowed |
| `ENABLE_DISMISS_DRAG` | `true` | No X target and no way to dismiss by dragging |

They are `const val`, so changing them requires rebuilding the library.
