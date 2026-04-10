# EventBus Events

> Last updated: 2026-04-09

`com.steve1316.automation_library.events.*`

**Source:**
- [`JSEvent.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/events/JSEvent.kt)
- [`StartEvent.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/events/StartEvent.kt)
- [`ExceptionEvent.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/events/ExceptionEvent.kt)

---

## Overview

The framework uses [EventBus](https://github.com/greenrobot/EventBus) (v3.3.1) for decoupled communication between library components and the host app. Three event classes are defined.

## Event Classes

### JSEvent

Sends messages from the library to the host app's JavaScript/React Native frontend.

```kotlin
class JSEvent(
    val eventName: String,
    val message: String,
    val isInternal: Boolean = false
)
```

| eventName | message | Posted by | Purpose |
|---|---|---|---|
| `"MessageLog"` | Log text | [[MessageLog]] | Real-time log display |
| `"BotService"` | `"Running"` | [[BotService]] | Bot started notification |
| `"MediaProjectionService"` | `"Not Running"` | [[MediaProjectionService]] | Service stopped notification |

### StartEvent

Signals the host app to begin automation. Posted as a **sticky event** by [[BotService]].

```kotlin
class StartEvent(val message: String)
```

> [!IMPORTANT]
> `StartEvent` is posted with `postSticky()`, meaning late subscribers will still receive the last posted event. This ensures your module receives the start signal even if it registers slightly after `BotService` posts it.


```kotlin
@Subscribe(sticky = true, threadMode = ThreadMode.BACKGROUND)
fun onStartEvent(event: StartEvent) {
    if (event.message == "Entry Point ON") {
        // Start your automation logic here
        myBot.run()
    }
}
```


### ExceptionEvent

Routes uncaught exceptions from [[GlobalExceptionHandler]] to [[BotService]] for graceful handling.

```kotlin
class ExceptionEvent(val exception: Throwable)
```

> [!NOTE]
> `InterruptedException` is treated specially — `BotService` interprets it as a manual stop and shows a success notification.

> [!TIP]
> You can post this event yourself for graceful error handling:
> ```kotlin
> EventBus.getDefault().post(ExceptionEvent(myException))
> ```

## Event Flow Diagram

```mermaid
graph TD
    subgraph Library Events
        A[BotService] -- "StartEvent (sticky)" --> B[Your Module]
        C[MessageLog] -- "JSEvent" --> D[Your Frontend]
        A -- "JSEvent" --> D
        E[MediaProjectionService] -- "JSEvent" --> D
    end

    subgraph Error Handling
        F[GlobalExceptionHandler] -- "ExceptionEvent" --> A
        B -- "ExceptionEvent (optional)" --> A
    end
```

## EventBus Registration

> [!IMPORTANT]
> Components that use EventBus must register/unregister in their lifecycle:

```kotlin
// In onCreate/onServiceConnected:
EventBus.getDefault().register(this)

// In onDestroy:
EventBus.getDefault().unregister(this)
```
