# NotificationUtils

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.NotificationUtils`

**Type:** Utility class (companion object)
**Source:** [`NotificationUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/NotificationUtils.kt)

---

## Overview

`NotificationUtils` manages the persistent status notification that appears while the automation framework is running. The notification serves as a foreground service requirement, status indicator, and provides a quick-action Stop button.

## Notification Channel

| Property | Value |
|---|---|
| Channel ID | `"STATUS"` |
| Channel Name | App name from `R.string.app_name` |
| Importance | `IMPORTANCE_HIGH` |

> [!NOTE]
> On **Android O+** (API 26), the notification includes a **Stop** action button that sends a broadcast to [[StopServiceReceiver]], which stops [[MediaProjectionService]].

## Notification Properties

| Property | Value |
|---|---|
| ID | `1` (constant) |
| Icon | `R.drawable.ic_baseline_control_camera_24` |
| Category | `CATEGORY_SERVICE` |
| Ongoing | `true` (cannot be swiped away) |
| Content Intent | Opens the host app's main Activity when tapped |

## Public Methods

### `getNewNotification(context, contentClass)`

Creates the notification channel (if needed) and a new notification. Used by [[MediaProjectionService]] when starting the foreground service.

**Returns:** `Pair<Notification, Int>` — the notification and its ID.

### `updateNotification(context, contentClass, isRunning, message, title?, displayBigText?)`

Updates the existing notification with new content.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `context` | `Context` | — | Application context |
| `contentClass` | `Class<*>` | — | Activity to launch on tap |
| `isRunning` | `Boolean` | — | Whether the bot is currently running |
| `message` | `String` | — | Custom message to display |
| `title` | `String` | `"Status"` | Notification title |
| `displayBigText` | `Boolean` | `false` | Uses `BigTextStyle` for expandable text |


| Scenario | Call |
|---|---|
| Bot started | `updateNotification(ctx, cls, true, "Automation is now running")` |
| Bot stopped normally | `updateNotification(ctx, cls, false, "Completed successfully with no errors.")` |
| Bot stopped by user | `updateNotification(ctx, cls, false, "Bot was manually stopped.")` |
| Exception | `updateNotification(ctx, cls, false, "ExceptionName\nTap me...", title = "Encountered Exception", displayBigText = true)` |
| Device slept | `updateNotification(ctx, cls, false, "Bot stopped: Device went to sleep.")` |


### `cancelAllNotifications(context)`

Cancels all active notifications. Called during service shutdown to ensure the notification is removed from the shade.
