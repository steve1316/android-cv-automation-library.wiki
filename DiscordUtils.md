# DiscordUtils

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.DiscordUtils`

**Type:** Open class (designed to be subclassed)
**Source:** [`DiscordUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/DiscordUtils.kt)

---

## Overview

`DiscordUtils` provides integration with the Discord API, allowing your bot to send real-time status notifications and error reports via Discord DMs. It uses the [Kord](https://github.com/kordlib/kord) library (v0.17.0).

## How It Works

```mermaid
graph LR
    A[Your Bot Logic] -- "queue.add(msg)" --> B[Message Queue]
    B -- "poll every 100ms" --> C[Kord Client]
    C -- "sendMessage()" --> D[Discord API]
    D -- "DM delivered" --> E[User]
```

## Configuration

Discord credentials are read from [[SettingsHelper]] on startup:

| Category | Key | Description |
|---|---|---|
| `discord` | `discordToken` | Bot token for Discord API authentication |
| `discord` | `discordUserID` | Snowflake ID of the user to DM |
| `discord` | `enableDiscordNotifications` | Master toggle (read by [[BotService]]) |

> [!TIP]
> You can also set credentials directly: `DiscordUtils.discordToken = "..."` and `DiscordUtils.discordUserID = "..."`.

## Static Members

| Member | Type | Description |
|---|---|---|
| `queue` | `Queue<String>` | Thread-safe message queue — add messages from any thread |
| `client` | `Kord` | The Kord client instance (after connection) |
| `dmChannel` | `DmChannel?` | The user's DM channel (after connection) |
| `enableDiscordNotifications` | `Boolean` | Master toggle |
| `isRunning` | `Boolean` | Controls the message loop — `false` to stop |

## Sending Messages

From anywhere in your automation code:

```kotlin
DiscordUtils.queue.add("Found the target! Starting process...")
DiscordUtils.queue.add("> ${MessageLog.getSystemTimeString()} Completed step 1.")
```

> [!NOTE]
> [[BotService]] automatically sends exception stack traces to the queue. If the trace exceeds 2,500 characters, it is split into two messages.

## Error Handling

> [!NOTE]
> The bot will **not crash** if Discord integration fails. Invalid tokens, user IDs, or failed DM channels are logged and silently ignored.

## Subclassing

The class is `open`, allowing you to override `main()` and `sendMessage()` for custom behavior (e.g., sending to a channel instead of DMs, adding embeds, etc.).
