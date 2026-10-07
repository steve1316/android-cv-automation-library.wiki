# DiscordUtils

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.DiscordUtils`

**Type:** `open class DiscordUtils(myContext: Context)` with static state in its companion object
**Source:** [`DiscordUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/DiscordUtils.kt)

---

## Overview

`DiscordUtils` sends messages to one Discord user by direct message while a run is active, using a Discord **bot** account through [Kord](https://github.com/kordlib/kord) 0.17.0. Users typically get "run started", progress updates, and the stack trace when something goes wrong, without looking at the phone.

Messages are put on a queue from anywhere and a background loop sends them one by one.

```mermaid
graph LR
    A[Your bot code] -- "queue.add(msg)" --> Q[DiscordUtils.queue]
    BS[BotService exception handler] -- "queue.add(trace)" --> Q
    Q -- "one message every ~100 ms" --> K[Kord client]
    K --> D[Discord DM channel]
```

## Setup

1. Create a bot in the [Discord Developer Portal](https://discord.com/developers/applications) and copy its token.
2. Get the user's ID (Discord settings > Advanced > Developer Mode, then right-click the user > Copy User ID).
3. Make sure the bot can DM the user. Discord only allows this when they share a server and the user accepts DMs from server members.
4. Store the settings (see [[SettingsHelper]]):

| Category | Key | Description |
|---|---|---|
| `discord` | `enableDiscordNotifications` | Master switch, read by [[BotService]] at the start of each run |
| `discord` | `discordToken` | Bot token |
| `discord` | `discordUserID` | Numeric user ID (snowflake) |

You can also assign `DiscordUtils.discordToken` and `DiscordUtils.discordUserID` from code. The settings are only read when these fields are empty.

## Lifecycle

When a run starts with notifications enabled, [[BotService]] clears the queue, sets `isRunning = true`, and runs `DiscordUtils(context).main()` on its own thread inside `runBlocking`. `main()`:

1. Loads the token and user ID from settings if the static fields are empty.
2. Logs in with `Kord(token)`.
3. Looks up the user and opens their DM channel.
4. Loops while `isRunning`, sending one queued message per iteration with a 100 ms pause.
5. Shuts the Kord client down when the loop ends.

If any setup step fails (empty or invalid token, unknown user, DMs closed), it logs the reason to Logcat and returns. The run is never affected.

> [!WARNING]
> The send loop has a single `try`/`catch` around it. If one `sendMessage()` fails, for example because a message is over Discord's 2,000-character limit, the loop ends and **no more messages are sent for the rest of the run**. Stack-trace halves from [[BotService]] can exceed that limit, so a long trace can silence Discord exactly when an error is reported.

`performCleanUp()` sets `isRunning = false`, which ends the loop. Messages still in the queue at that point are not sent, and the queue is cleared at the start of the next run.

## Sending Messages

```kotlin
DiscordUtils.queue.add("> ${MessageLog.getSystemTimeString()} Daily missions finished.")
```

Messages are sent as-is. Discord limits a message to 2,000 characters, so split long text yourself. [[BotService]] queues the stack trace of every `ExceptionEvent` (uncaught, or posted by your code), split in two when the trace is 2,500 characters or longer, and waits 2 seconds before cleanup so it goes out.

> [!WARNING]
> `queue` is a plain `java.util.LinkedList`, which is **not thread-safe**. The Discord thread removes from it while your code adds to it. Add from one thread at a time (normally the bot thread) to avoid rare corruption, or wrap your adds in `synchronized(DiscordUtils.queue) { ... }`.

## Companion Members

| Member | Type | Description |
|---|---|---|
| `queue` | `Queue<String>` | Pending messages |
| `enableDiscordNotifications` | `Boolean` | Set from settings by [[BotService]] at run start |
| `isRunning` | `Boolean` | Keeps the send loop alive |
| `discordToken`, `discordUserID` | `String` | Credentials. **Cached for the life of the process** once loaded. |
| `client` | `Kord` | `lateinit`. Only valid after a successful login. |
| `dmChannel` | `DmChannel?` | The user's DM channel after setup |

> [!NOTE]
> Because the credentials are cached, a token or user ID changed in settings is ignored until the app restarts. Clear the fields (`DiscordUtils.discordToken = ""`) when the user saves new credentials to pick them up on the next run.

## Customizing

The class is `open`:

| Override | Use it to |
|---|---|
| `open suspend fun sendMessage(message: String)` | Format messages, send embeds, or post to a channel instead of a DM |
| `open suspend fun main()` | Change the whole connection and loop |

[[BotService]] always constructs the base `DiscordUtils`, so a subclass only runs if you start it yourself.
