# MessageLog

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.MessageLog`

**Type:** Class with companion object (static utility)
**Source:** [`MessageLog.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/MessageLog.kt)

---

## Overview

`MessageLog` is a thread-safe, in-memory logging system that captures all bot activity during a session and persists it to a text file when the session ends. It also forwards messages to the host app's frontend via EventBus ([[EventBus Events|JSEvent]]).

## Log Levels

| Level | Method | Behavior |
|---|---|---|
| VERBOSE | `v(tag, message)` | Always logged internally + frontend |
| DEBUG | `d(tag, message)` | Internal log **only if `debugMode` is true**; always to Logcat |
| INFO | `i(tag, message)` | Always logged internally + frontend |
| WARN | `w(tag, message)` | Always logged internally + frontend |
| ERROR | `e(tag, message)` | Always logged internally + frontend |

> [!IMPORTANT]
> **DEBUG level** behaves differently: if `debugMode` is `false`, `d()` only logs to Logcat — it is **not** saved to the internal log or sent to the frontend. This keeps the user-facing log clean.

## Message Format

```
HH:MM:SS.mmm [LEVEL] Your message here
```

Where `HH:MM:SS.mmm` is the elapsed time since `start()` was called:

```
00:00:01.234 [INFO] Bot started successfully.
00:00:05.678 [DEBUG] Found template "confirm_button" at Point(540, 1200).
00:01:23.456 [WARN] Template "cancel_button" not found after 5 tries.
```

## Session Lifecycle

### `start()`

Resets the log and starts the elapsed time timer. Called by [[BotService]] when the bot starts.

### `saveLogToFile(context)`

Saves the current session's log to a `.txt` file. Called by `BotService.performCleanUp()`.

- **Atomic save guard** — `compareAndSet` ensures only one thread saves at a time.
- **Auto-cleanup** — trims the `/logs/` folder to 50 files max (deletes oldest first).
- **File naming** — `[prefix_]yyyy-MM-dd HH_mm_ss[_suffix].txt`
- **Location** — `<external-files-dir>/logs/`

### `reset()`

Clears the log and resets output/prefix/suffix flags. Called by `start()`.

## Configuration Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `debugMode` | `Boolean` | `false` | Controls whether `d()` saves to internal log |
| `disableOutput` | `Boolean` | `false` | Suppresses sending to frontend (useful during parallel processing) |
| `logFileNamePrefix` | `String` | `""` | Optional prefix for log file name |
| `logFileNameSuffix` | `String` | `""` | Optional suffix for log file name |

## Thread Safety

> [!NOTE]
> All access to the internal `messageLog` ArrayList is synchronized via `messageLogLock`. Methods `addMessage()`, `clearLog()`, `getMessageLogCopy()`, `log()`, and `saveLogToFile()` are all thread-safe.

## Utility Methods

| Method | Description |
|---|---|
| `getElapsedTimeString()` | Elapsed time since `start()` as `HH:MM:SS.mmm` |
| `formatElapsedTime(startMs, endMs)` | Format duration between two timestamps |
| `getSystemTimeString()` | Current system time as `HH:mm:ss.SSS` |

## Deprecated Method

`printToLog(message, tag, isWarning?, isError?, skipPrintTime?)` — Legacy method. Use `log()` or the level-specific wrappers instead.
