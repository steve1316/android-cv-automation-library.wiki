# EventBus Events

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.events.*`

**Source:**
- [`StartEvent.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/events/StartEvent.kt)
- [`JSEvent.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/events/JSEvent.kt)
- [`ExceptionEvent.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/events/ExceptionEvent.kt)

---

## Overview

The library and the host app talk through [greenrobot EventBus](https://github.com/greenrobot/EventBus) 3.3.1 on the default bus (`EventBus.getDefault()`). There are three event classes:

| Event | Direction | Purpose |
|---|---|---|
| `StartEvent` | Library -> host | "The user tapped start. Run your bot now." |
| `JSEvent` | Library -> host | Log lines and service status for your UI |
| `ExceptionEvent` | Host or library -> [[BotService]] | Report an error so the run ends with an error notification |

```mermaid
graph LR
    BS[BotService] -- "StartEvent (sticky)" --> ENTRY[Your entry point]
    ML[MessageLog] -- JSEvent --> UI[Your UI / JS bridge]
    BS -- JSEvent --> UI
    MPS[MediaProjectionService] -- JSEvent --> UI
    GEH[GlobalExceptionHandler] -- ExceptionEvent --> BS
    ENTRY -- "ExceptionEvent" --> BS
```

## StartEvent

```kotlin
class StartEvent(val message: String)
```

Posted by [[BotService]] with `postSticky(StartEvent("Entry Point ON"))` from the bot thread when the user taps start. Your subscriber **is** the run.

```kotlin
@Subscribe
fun onStartEvent(event: StartEvent) {
    if (event.message != "Entry Point ON") return
    try {
        MyBot(context).run()
    } catch (e: InterruptedException) {
        // Stopped by the user or by the screen turning off.
    } catch (e: Exception) {
        EventBus.getDefault().post(ExceptionEvent(e))
    }
}
```

> [!WARNING]
> **Rules for the `StartEvent` subscriber**
>
> 1. **Keep the default `ThreadMode.POSTING`** (`ThreadMode.BACKGROUND` behaves the same here, because the poster is already a background thread). The handler must run on the bot thread and must not return until the run is over. As soon as it returns, [[BotService]] runs its cleanup and sets `isRunning = false`, which makes template matching and `getInstance()` fail. `ThreadMode.ASYNC` and `ThreadMode.MAIN` break this.
> 2. **If you start your own thread, `join()` it** and forward an interrupt to it, as in the example below. Otherwise the run ends the moment you start the thread.
> 3. **Do not use `sticky = true`.** The event is posted sticky and is never removed. A sticky subscriber receives the last `StartEvent` again every time it registers, which starts a run the user did not ask for. If you really need a sticky subscriber, call `EventBus.getDefault().removeStickyEvent(StartEvent::class.java)` at the start of your handler.
> 4. **Catch everything.** EventBus catches exceptions thrown by subscribers, logs them, and posts a `SubscriberExceptionEvent`. They never reach [[BotService]] or [[GlobalExceptionHandler]]. Post an `ExceptionEvent` to get the error notification, the Discord report and the error in the run log.

Running the bot on its own thread, for example to give it a bigger stack, while keeping the rules:

```kotlin
@Subscribe
fun onStartEvent(event: StartEvent) {
    if (event.message != "Entry Point ON") return

    val worker = Thread {
        try {
            MyBot(context).run()
        } catch (_: InterruptedException) {
        } catch (e: Exception) {
            EventBus.getDefault().post(ExceptionEvent(e))
        }
    }
    worker.start()

    try {
        worker.join()
    } catch (e: InterruptedException) {
        // BotService interrupted the bot thread. Pass it on and wait for the worker to finish.
        worker.interrupt()
        try { worker.join() } catch (_: InterruptedException) {}
    }
}
```

## JSEvent

```kotlin
class JSEvent(val eventName: String, val message: String, val isInternal: Boolean = false)
```

Named for its original use, forwarding messages to a React Native frontend, but any UI can subscribe.

| `eventName` | `message` | Posted by | When |
|---|---|---|---|
| `"MessageLog"` | One formatted log line | [[MessageLog]] | Every saved log line, including the final "Now saving Message Log..." line |
| `"BotService"` | `"Running"` | [[BotService]] | Start of every run, before `StartEvent`. Use it to clear the log view. |
| `"MediaProjectionService"` | `"Not Running"` | [[MediaProjectionService]] | When the projection has stopped and cleanup finished |

`isInternal` is `true` for `MessageLog` lines posted while `MessageLog.disableOutput` is on. Skip those in your UI if you only want the user-facing stream:

```kotlin
@Subscribe
fun onJSEvent(event: JSEvent) {
    if (!event.isInternal) sendToFrontend(event.eventName, event.message)
}
```

The default `ThreadMode.POSTING` delivers `JSEvent`s on whichever thread logged the line, usually the bot thread. Use `ThreadMode.MAIN` if your handler touches views.

## ExceptionEvent

```kotlin
class ExceptionEvent(val exception: Throwable)
```

Handled by `BotService.onExceptionEvent()`, on the posting thread:

| `exception` | Result |
|---|---|
| `InterruptedException` | Notification set to "Completed successfully with no errors.". Nothing else. |
| Anything else | Exception notification, stack trace to [[MessageLog]] and [[DiscordUtils]], then cleanup. See [BotService exception handling](BotService#exception-handling). |

Posted automatically by [[GlobalExceptionHandler]] for uncaught exceptions. Post it yourself for exceptions caught in your entry point:

```kotlin
EventBus.getDefault().post(ExceptionEvent(e))
```

## Registering Subscribers

```kotlin
// When starting the services (before the user can tap start).
if (!EventBus.getDefault().isRegistered(this)) EventBus.getDefault().register(this)

// When stopping them, or in onDestroy().
EventBus.getDefault().unregister(this)
```

A class must have at least one `@Subscribe` method to be registered. Registering an already registered object throws, so check `isRegistered()` first or unregister before registering again.

## R8 / ProGuard

The library ships no consumer ProGuard rules. EventBus finds `@Subscribe` methods by reflection, so if you minify your app, make sure your subscriber methods are kept. EventBus 3.3 bundles its own rules for this. If subscribers stop firing only in release builds, check that your shrinker kept them.
