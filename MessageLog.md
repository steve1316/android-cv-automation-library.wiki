# MessageLog

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.MessageLog`

**Type:** Class with a companion object (static API)
**Source:** [`MessageLog.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/MessageLog.kt)

---

## Overview

`MessageLog` is the run log. Every message is:

1. Printed to Logcat at the matching level.
2. Added, with a timestamp and level, to an in-memory list for the current run.
3. Posted as `JSEvent("MessageLog", line, isInternal = disableOutput)` so the frontend can show it live.

When a run ends, [[BotService]] calls `saveLogToFile()` and the whole list is written to a text file through [[UserStorageManager]].

Use `MessageLog` for anything the **user** should see in their log. Use plain `Log.d()` for developer noise.

## Logging

```kotlin
MessageLog.i(TAG, "Starting daily missions.")
MessageLog.w(TAG, "Reward popup not found, continuing.")
MessageLog.e(TAG, "Unexpected screen: ${e.message}")
MessageLog.d(TAG, "Match score was 0.83.")             // Only kept when debugMode is on
MessageLog.i(TAG, "\n[SECTION] Shop", skipPrintTime = true)
```

| Method | Level | Saved to the run log and sent to the frontend |
|---|---|---|
| `v(tag, message, skipPrintTime?)` | VERBOSE | Always |
| `d(tag, message, skipPrintTime?)` | DEBUG | **Only when `debugMode` is `true`.** Otherwise Logcat only. |
| `i(tag, message, skipPrintTime?)` | INFO | Always |
| `w(tag, message, skipPrintTime?)` | WARN | Always |
| `e(tag, message, skipPrintTime?)` | ERROR | Always |
| `log(tag, message, level, skipPrintTime?)` | any `LogLevel` | Always, including DEBUG |

`tag` defaults to the class's own tag, but pass your own so Logcat filters work.

### Line format

```
HH:MM:SS.mmm [LEVEL] message
```

The timestamp is the time **elapsed since the run started** (`MessageLog.start()`), not the wall-clock time. Before the first run it prints `--:--:--.---`. With `skipPrintTime = true` the timestamp is left out and the line starts with `[LEVEL]`. A message that starts with `\n` keeps the blank line in front of the prefix, which is handy for section breaks.

```
00:00:01.234 [INFO] Starting daily missions.
00:00:05.678 [DEBUG] Match score was 0.83.
00:01:23.456 [WARN] Reward popup not found, continuing.
```

## Run Lifecycle

| Method | Called by | What it does |
|---|---|---|
| `start()` | [[BotService]], when a run starts | `reset()`, re-arms the save, and restarts the elapsed-time clock |
| `reset()` | `start()` | Clears the log and resets `disableOutput`, `logFileNamePrefix` and `logFileNameSuffix`. Keeps the start time. |
| `saveLogToFile(context)` | [[BotService]] cleanup | Writes the log once per run. See below. |

### `saveLogToFile(context)`

1. Returns immediately if this run's log was already saved. An atomic flag makes concurrent calls safe.
2. Deletes the oldest logs so that, with the new file, at most **50** remain. Age is taken from the timestamp in the file name, not the file's modification time.
3. Builds the file name:
   - no prefix or suffix: `log @ yyyy-MM-dd HH_mm_ss.txt`
   - otherwise: `[prefix_]yyyy-MM-dd HH_mm_ss[_suffix].txt`
4. Adds a final "Now saving Message Log to file named ..." line and posts it to the frontend.
5. Writes every line to `logs/` under [[UserStorageManager]]'s root (the picked folder, or `getExternalFilesDir(null)/logs/`).

The once-per-run flag is set before the file is opened. If the file cannot be opened, the error is logged and that run's log is not saved, and later calls in the same run do not retry.

Set the prefix or suffix during the run to make logs easier to find, for example `MessageLog.logFileNamePrefix = "Campaign_Chapter3"`. They are reset at the start of the next run.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `debugMode` | `Boolean` | `false` | Whether `d()` is kept. [[BotService]] sets it from `debug.enableDebugMode` at the start of every run. |
| `disableOutput` | `Boolean` | `false` | Marks posted `JSEvent`s as internal (`isInternal = true`). Lines are still saved to the run log. Subscribers decide whether to skip internal events, which is useful while parallel work would otherwise send lines to the UI out of order. |
| `logFileNamePrefix` | `String` | `""` | Prefix for the saved file name |
| `logFileNameSuffix` | `String` | `""` | Suffix for the saved file name |

## Thread Safety

All access to the in-memory list goes through one lock, and the EventBus post for a line happens inside the same lock. Lines therefore reach the file and the frontend in the same order. `addMessage()`, `clearLog()` and `getMessageLogCopy()` give direct, synchronized access to the list.

## Time Helpers

| Method | Returns |
|---|---|
| `getElapsedTimeString()` | Elapsed time since `start()` as `HH:MM:SS.mmm` |
| `formatElapsedTime(startMs, endMs)` | The span between two millisecond timestamps as `HH:MM:SS.mmm` |
| `getSystemTimeString()` | Current wall-clock time as `HH:mm:ss.SSS` |

## Deprecated

`printToLog(message, tag, isWarning?, isError?, skipPrintTime?)` is a legacy wrapper that forwards to `w()`, `e()` or `d()` and logs a deprecation warning. Note that it ignores `skipPrintTime`. Replace calls with the level methods.
