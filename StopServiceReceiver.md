# StopServiceReceiver

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.StopServiceReceiver`

**Type:** `BroadcastReceiver`
**Source:** [`StopServiceReceiver.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/StopServiceReceiver.kt)

---

## Overview

`StopServiceReceiver` handles the **Stop** button in the status notification (Android 8.0+). [[NotificationUtils]] attaches a broadcast `PendingIntent` targeting this receiver, and the receiver stops [[MediaProjectionService]].

```kotlin
class StopServiceReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent?) {
        val service = Intent(context, MediaProjectionService::class.java)
        context.stopService(service)
    }
}
```

## Manifest Declaration

> [!IMPORTANT]
> The library does not declare this receiver. Add it to your app's manifest, or the Stop button does nothing.

```xml
<receiver
    android:name="com.steve1316.automation_library.utils.StopServiceReceiver"
    android:exported="false" />
```

The broadcast is explicit (it names the class), so the receiver does not need an intent filter or to be exported.

## What Stopping Does

```mermaid
sequenceDiagram
    participant User
    participant N as Notification
    participant R as StopServiceReceiver
    participant MPS as MediaProjectionService

    User->>N: tap Stop
    N->>R: broadcast
    R->>MPS: context.stopService()
    MPS->>MPS: destroyed, foreground notification removed
```

> [!NOTE]
> This path uses `stopService()`, not the STOP intent from `MediaProjectionService.getStopIntent()`. It does not call `MediaProjection.stop()` itself, so the cleanup in `MediaProjectionStopCallback.onStop()` (releasing the display, stopping [[BotService]], posting `JSEvent("MediaProjectionService", "Not Running")`) only runs if Android ends the projection as a result. See [how a run stops](Architecture#how-a-run-stops) for every stop path.
