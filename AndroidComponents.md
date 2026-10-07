# AndroidComponents

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.AndroidComponents`

**Type:** Kotlin `object` (singleton)
**Source:** [`AndroidComponents.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/AndroidComponents.kt)

---

## Overview

`AndroidComponents` holds small custom versions of standard Android UI elements. It currently has one method.

## `showCustomToast(context, text, durationMs)`

Shows a `Toast` and cancels it after `durationMs` milliseconds.

| Parameter | Type | Description |
|---|---|---|
| `context` | `Context` | Any context |
| `text` | `CharSequence` | Text to show |
| `durationMs` | `Long` | Time until the toast is cancelled |

How it works: the toast is created with `Toast.LENGTH_SHORT` and shown, and a main-looper `Handler` calls `cancel()` after `durationMs`.

> [!NOTE]
> This can only make a toast **shorter**. `LENGTH_SHORT` lasts about 2 seconds, and cancelling later than that has no visible effect. Use it for quick confirmations like the library's own 1 second toasts.

Call it from the main thread. `Toast.makeText()` needs a `Looper` on the calling thread.

```kotlin
AndroidComponents.showCustomToast(context, "Saved.", 1000)
```

## Where the Library Uses It

All with a 1000 ms duration:

| Component | Message |
|---|---|
| [[BotService]] | "BotService for `<app>` is now running." |
| [[MyAccessibilityService]] | "Accessibility Service for `<app>` is now running." / "... is now stopped." |
| [[MediaProjectionService]] | "MediaProjection Service is now running." / "MediaProjection Service has stopped." |
| [[MediaProjectionService]] | "Failed to perform cleanup and recreating the VirtualDisplay after device rotation." |

`<app>` is the `app_name` string resource, so override it in your app to show your app's name.
