# GlobalExceptionHandler

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.GlobalExceptionHandler`

**Type:** Class implementing `Thread.UncaughtExceptionHandler`
**Source:** [`GlobalExceptionHandler.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/GlobalExceptionHandler.kt)

---

## Overview

`GlobalExceptionHandler` ensures all crashes are logged and gracefully handled. When an uncaught exception occurs on any thread, instead of silently crashing, it logs the stack trace and triggers cleanup via EventBus.

## How It Works

```mermaid
sequenceDiagram
    participant Thread
    participant GEH as GlobalExceptionHandler
    participant ML as MessageLog
    participant EB as EventBus
    participant BS as BotService

    Thread->>Thread: Uncaught exception thrown
    Thread->>GEH: uncaughtException(thread, throwable)
    GEH->>ML: e(tag, stackTrace)
    GEH->>EB: post(ExceptionEvent(throwable))
    EB->>BS: onExceptionEvent(event)
    BS->>BS: Update notification + cleanup
```

## Registration

Registered automatically by [[BotService]] and [[MediaProjectionService]] in `onCreate()`:

```kotlin
GlobalExceptionHandler.register()
```

This replaces the default handler while preserving a reference to it as a fallback.

## Fallback Behavior

> [!NOTE]
> If an exception occurs during the handler itself (e.g., `MessageLog` or `EventBus` throws), it logs to Logcat and delegates to the original default handler. This prevents infinite exception loops.

## What It Does NOT Do

- **Does not prevent the crash** — it catches the exception for logging and cleanup, but the thread is still terminated.
- **Does not call `exitProcess()`** — relies on the EventBus → [[BotService]] cleanup chain.
- **Does not handle `InterruptedException`** — those are treated as manual stops by `BotService.onExceptionEvent()`.
