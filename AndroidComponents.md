# AndroidComponents

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.AndroidComponents`

**Type:** Kotlin `object` (singleton)
**Source:** [`AndroidComponents.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/AndroidComponents.kt)

---

## Overview

`AndroidComponents` holds custom implementations of standard Android UI elements. Currently provides a single method for showing a Toast with a custom duration.

## Methods

### `showCustomToast(context, text, durationMs)`

Displays a Toast message for a precise custom duration in milliseconds.

| Parameter | Type | Description |
|---|---|---|
| `context` | `Context` | The Context to use |
| `text` | `CharSequence` | The text to display |
| `durationMs` | `Long` | Duration in milliseconds before dismissal |

> [!TIP]
> Android's built-in Toast only supports `LENGTH_SHORT` (~2s) and `LENGTH_LONG` (~3.5s). This method gives you precise control — e.g., a brief 1-second (1000ms) notification.

**How it works:**
1. Creates a standard `Toast` with `LENGTH_SHORT`.
2. Calls `toast.show()` immediately.
3. Schedules `toast.cancel()` via `Handler.postDelayed()` after `durationMs`.

## Where It's Used

| Component | Message | Duration |
|---|---|---|
| [[BotService]] | "BotService for [app] is now running." | 1000ms |
| [[MyAccessibilityService]] | "Accessibility Service for [app] is now running/stopped." | 1000ms |
| [[MediaProjectionService]] | "MediaProjection Service is now running/stopped." | 1000ms |
| [[MediaProjectionService]] | "Failed to perform cleanup after device rotation." | 1000ms |
