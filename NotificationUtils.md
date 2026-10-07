# NotificationUtils

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.NotificationUtils`

**Type:** Class with a companion object (static helpers)
**Source:** [`NotificationUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/NotificationUtils.kt)

---

## Overview

`NotificationUtils` builds and updates the single status notification shown while [[MediaProjectionService]] runs. The notification is the foreground service notification, a status line for the current run, a shortcut back into the app, and (on Android 8.0+) a **Stop** button.

## The Notification

| Property | Value |
|---|---|
| Notification ID | `1` (every update replaces the same notification) |
| Channel ID | `"STATUS"` while the banner shows, then `"STATUS_QUIET"` (since v2.8.2, see [Banner Duration](#banner-duration)) |
| Channel name | `R.string.app_name`, and `<app name> (quiet)` for `STATUS_QUIET` |
| Channel description | "Displays status of `<app name>`, whether it is running or not." |
| Importance / priority | `IMPORTANCE_HIGH` on `STATUS`, `IMPORTANCE_LOW` on `STATUS_QUIET` |
| Category | `CATEGORY_SERVICE` |
| Ongoing | `true` (cannot be swiped away) |
| Small icon | `R.drawable.ic_baseline_control_camera_24` |
| Tap action | Opens the activity class passed in as `contentClass` |
| Action button (API 26+) | Label `R.string.accessibility_service_action` ("Stop"), broadcasts to [[StopServiceReceiver]] |

The icon, channel name and button label are resources, so your app can override them by defining resources with the same names.

## Banner Duration

Every post and update goes through `postWithShortBanner()` (since v2.8.2):

1. The notification is posted on the high-importance `STATUS` channel, so it alerts and shows a heads-up banner.
2. After `BANNER_DURATION_MS` (1 second) the same notification is re-posted on the low-importance `STATUS_QUIET` channel. A notification that no longer qualifies for a banner is taken out of the banner, but it stays in the shade with its Stop action and its foreground-service flags.
3. A newer post cancels the pending re-post, and nothing is re-posted if the notification was cancelled in the meantime, so a stopped service cannot bring it back.

Apps cannot set the banner duration directly. Android also keeps a banner on screen for a minimum time (2 seconds in stock Android), so in practice the banner closes after about 2 seconds instead of the system default. On the emulator it went from about 6 seconds to about 2.

| Side effect | Details |
|---|---|
| Two channels | Users see `<app name>` and `<app name> (quiet)` in the app's notification settings. |
| Silent section | Once on `STATUS_QUIET`, Android 12 lists the notification in the shade's "Silent" section. |
| Android 7.x | There are no channels, so the system's normal banner is kept. |

## Methods

### `getNewNotification(context, contentClass)`

Creates the channel (API 26+), builds the initial notification ("Status" / "Automation is ready to go"), posts it, and returns it with its ID for `startForeground()`.

**Returns:** `Pair<Notification, Int>`

[[MediaProjectionService]] calls this when it starts. It is also what initializes the internal `NotificationManager`.

### `updateNotification(context, contentClass, isRunning, message, title?, displayBigText?)`

Replaces the notification's content.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `context` | `Context` | - | Any context |
| `contentClass` | `Class<*>` | - | Activity opened when the notification is tapped |
| `isRunning` | `Boolean` | - | Only used when `message` is empty: "Bot process is running" or "Bot process is stopped" |
| `message` | `String` | - | Body text. Takes priority over `isRunning`. |
| `title` | `String` | `"Status"` | Title |
| `displayBigText` | `Boolean` | `false` | Use `BigTextStyle` for `message` and show "Swipe down to see more..." when collapsed |

> [!WARNING]
> `updateNotification()` uses the `NotificationManager` that `getNewNotification()` created. Calling it before [[MediaProjectionService]] has started throws `UninitializedPropertyAccessException`.

To get the activity class the same way the library does:

```kotlin
val launch = context.packageManager.getLaunchIntentForPackage(context.packageName)!!
val activityClass = Class.forName(launch.component!!.className)
NotificationUtils.updateNotification(context, activityClass, true, "Collecting daily rewards...")
```

### `cancelAllNotifications(context)`

Cancels **all** of the app's notifications, not just the status one, and logs what remains. It also drops a pending banner re-post, so the notification cannot come back. Used when [[MediaProjectionService]]'s projection stops. ([[BotService]]'s dismissal check calls `NotificationManager.cancelAll()` directly.)

## Messages Posted by the Library

| When | Message | Posted by |
|---|---|---|
| Service started | "Automation is ready to go" | [[MediaProjectionService]] |
| Run started | "Automation is now running" | [[BotService]] |
| User tapped the button to stop | "Bot was manually stopped." | [[BotService]] |
| Screen turned off during a run | "Bot stopped: Device went to sleep." | [[ScreenStateReceiver]] |
| Exception reported through `ExceptionEvent` | Title "Encountered Exception", big text with the exception class and "Tap me to see more details." | [[BotService]] |
| Exception caught by the bot thread itself | "Encountered an Exception: `<e>`. Tap me to see more details.", or "Bot stopped: `<message>`" for interrupts whose message mentions "crashed" or "stopped unexpectedly" | [[BotService]] |
| Run cleaned up without an exception | "Completed successfully with no errors." | [[BotService]] |

> [!NOTE]
> `performCleanUp()` writes "Completed successfully with no errors." at the end of every run that did not report an exception. A "manually stopped" or "device went to sleep" message is usually replaced by it moments later, once cleanup runs. Only the notification from an `ExceptionEvent` is protected from being overwritten. The messages from the bot thread's own `catch` block are replaced too.
