# StopServiceReceiver

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.StopServiceReceiver`

**Type:** `BroadcastReceiver`
**Source:** [`StopServiceReceiver.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/StopServiceReceiver.kt)

---

## Overview

`StopServiceReceiver` handles the "Stop" action button in the status notification. When the user taps Stop in the notification shade, this receiver stops [[MediaProjectionService]], which triggers the full shutdown chain.

## How It Works

```mermaid
sequenceDiagram
    participant User
    participant Notification
    participant StopServiceReceiver
    participant MediaProjectionService

    User->>Notification: Tap "Stop" action
    Notification->>StopServiceReceiver: Broadcast intent
    StopServiceReceiver->>MediaProjectionService: context.stopService()
    MediaProjectionService->>MediaProjectionService: Full cleanup chain
```

The implementation is minimal:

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
> This receiver must be declared in your app's `AndroidManifest.xml`:

```xml
<receiver android:name="com.steve1316.automation_library.utils.StopServiceReceiver"
    android:exported="false" />
```
