# GlobalExceptionHandler

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.GlobalExceptionHandler`

**Type:** `class GlobalExceptionHandler(defaultHandler) : Thread.UncaughtExceptionHandler`
**Source:** [`GlobalExceptionHandler.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/GlobalExceptionHandler.kt)

---

## Overview

`GlobalExceptionHandler` makes sure an uncaught exception on **any** thread ends up in the user's run log and in the status notification, instead of disappearing with a crash.

## Registration

```kotlin
GlobalExceptionHandler.register()
```

[[BotService]] and [[MediaProjectionService]] both call this in `onCreate()`. You do not need to call it yourself. Each call wraps the current default handler, which is kept as the fallback.

## What Happens on an Uncaught Exception

```mermaid
sequenceDiagram
    participant T as Crashing thread
    participant GEH as GlobalExceptionHandler
    participant ML as MessageLog
    participant BS as BotService

    T->>GEH: uncaughtException(thread, throwable)
    GEH->>ML: e(tag, "Uncaught exception in thread <name>: <stack trace>")
    GEH->>BS: EventBus post(ExceptionEvent(throwable))
    Note over BS: Runs on the crashing thread
    BS->>BS: exception notification, Discord, performCleanUp()
```

If logging or posting itself throws, the handler logs that to Logcat and hands the original exception to the previous default handler.

## What It Does Not Do

- **It does not hand successful cases to the default handler.** When logging and posting work, Android's own handler is not called, so there is no crash dialog and the process is not killed. The thread that threw is still finished. If that was the main thread, the app's UI stops responding until the process is restarted.
- **It does not see exceptions inside EventBus subscribers.** EventBus catches those itself, including anything thrown by your `StartEvent` handler. Catch them in your entry point and post `ExceptionEvent` yourself. See [[EventBus Events]].
- **It does not see caught exceptions.** Only exceptions that escape a thread entirely reach it.

> [!TIP]
> Treat it as a safety net, not as your error handling. Catch expected failures in your bot and decide what to do with them.
