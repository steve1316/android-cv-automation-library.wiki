# NotificationUtils

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.NotificationUtils`

**Type:** Utility class (companion object)
**Source:** [NotificationUtils.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/NotificationUtils.kt)

## Overview

`NotificationUtils` manages the persistent status notification that appears while the automation framework is running. This notification serves three purposes:

1. **Foreground service requirement** — Android requires foreground services to display a notification. `MediaProjectionService` uses this to stay alive.
2. **Status indicator** — Shows the current bot state (ready, running, stopped, error).
3. **Quick actions** — Provides a "Stop" action button to halt the service from the notification shade.

## Notification Channel

| Property | Value |
|---|---|
| Channel ID | `"STATUS"` |
| Channel Name | App name from `R.string.app_name` |
| Importance | `IMPORTANCE_HIGH` |
| Description | "Displays status of [app name], whether it is running or not." |

The channel is created on Android O+ (API 26). On older versions, the channel is not needed.

## Notification Properties

| Property | Value |
|---|---|
| ID | `1` (constant) |
| Icon | `R.drawable.ic_baseline_control_camera_24` |
| Category | `CATEGORY_SERVICE` |
| Ongoing | `true` (cannot be swiped away) |
| Show When | `true` (displays timestamp) |
| Content Intent | Opens the host app's main Activity when tapped |

On Android O+, the notification includes a **Stop** action button that sends a broadcast to `StopServiceReceiver`, which stops `MediaProjectionService`.

## Public Methods

### `getNewNotification(context, contentClass)`

Creates the notification channel (if needed) and a new notification. Used by `MediaProjectionService` when starting the foreground service.

| Parameter | Type | Description |
|---|---|---|
| `context` | `Context` | Application context |
| `contentClass` | `Class<*>` | The Activity class to launch when the notification is tapped |

**Returns:** `Pair<Notification, Int>` — the notification and its ID.

### `updateNotification(context, contentClass, isRunning, message, title?, displayBigText?)`

Updates the existing notification with new content.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `context` | `Context` | — | Application context |
| `contentClass` | `Class<*>` | — | Activity to launch on tap |
| `isRunning` | `Boolean` | — | Whether the bot is currently running |
| `message` | `String` | — | Custom message to display. If empty, defaults to "Bot process is running/stopped" |
| `title` | `String` | `"Status"` | Notification title |
| `displayBigText` | `Boolean` | `false` | If `true`, uses `BigTextStyle` for expandable text (useful for exception messages) |

**Common update scenarios:**
- Bot started: `updateNotification(ctx, cls, true, "Automation is now running")`
- Bot stopped normally: `updateNotification(ctx, cls, false, "Completed successfully with no errors.")`
- Bot stopped by user: `updateNotification(ctx, cls, false, "Bot was manually stopped.")`
- Exception occurred: `updateNotification(ctx, cls, false, "ExceptionName\nTap me to see more details.", title = "Encountered Exception", displayBigText = true)`
- Device went to sleep: `updateNotification(ctx, cls, false, "Bot stopped: Device went to sleep.")`

### `cancelAllNotifications(context)`

Cancels all active notifications. Called during service shutdown to ensure the notification is removed from the shade. Logs the count of active notifications before and after cancellation for debugging.
