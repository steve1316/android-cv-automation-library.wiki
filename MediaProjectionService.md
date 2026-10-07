# MediaProjectionService

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.MediaProjectionService`

**Type:** Android foreground `Service` (`foregroundServiceType="mediaProjection"`)
**Source:** [`MediaProjectionService.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/MediaProjectionService.kt)

---

## Overview

`MediaProjectionService` is the library's eyes. It turns the user's screen capture consent into a `MediaProjection`, mirrors the screen into a `VirtualDisplay` backed by an `ImageReader`, and converts frames into `Bitmap`s on demand for [[ImageUtils]]. It is also the entry point of the whole service chain: once capture works it starts [[BotService]], and when the projection stops it stops [[BotService]] again.

It runs as a foreground service, so the status notification from [[NotificationUtils]] is visible for as long as it is alive.

## Manifest Declaration

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<!-- Only needed when your targetSdk is 34 or higher -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION" />

<service
    android:name="com.steve1316.automation_library.utils.MediaProjectionService"
    android:foregroundServiceType="mediaProjection" />
```

## Starting

```kotlin
// 1. Ask for consent. On Android 14+ this prefers full-screen capture over single-app capture.
startActivityForResult(MediaProjectionService.getScreenCaptureIntent(this), REQUEST_SCREEN_CAPTURE)

// 2. Hand the result to the service.
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    if (requestCode == REQUEST_SCREEN_CAPTURE && resultCode == Activity.RESULT_OK && data != null) {
        startService(MediaProjectionService.getStartIntent(this, resultCode, data))
    }
}
```

`startService()` is fine here because your activity is in the foreground when the result arrives. `ContextCompat.startForegroundService()` also works, since the service calls `startForeground()` as soon as it handles the START intent.

### What happens on START

```mermaid
sequenceDiagram
    participant App as Your Activity
    participant MPS as MediaProjectionService
    participant VD as VirtualDisplay
    participant BS as BotService

    App->>MPS: getStartIntent(resultCode, data)
    MPS->>MPS: SharedData.mainPackagePath = packageName
    MPS->>MPS: create filesDir/temp/
    MPS->>MPS: log a warning if battery optimization is on
    MPS->>MPS: startForeground(status notification)
    MPS->>MPS: getMediaProjection(resultCode, data)
    MPS->>MPS: read real display metrics into SharedData
    MPS->>VD: ImageReader(width, height, RGBA_8888, maxImages = 5) + createVirtualDisplay()
    MPS->>MPS: enable orientation listener, register stop callback
    MPS->>BS: startService(BotService)
```

The virtual display uses the device's **real** metrics (`getRealMetrics()`), including system bars and cutouts, so screenshot coordinates match touch coordinates one to one.

Any intent that is neither START nor STOP is logged as unexpected and stops the service.

## Screenshots

Both capture methods read from the same `ImageReader`. `acquireLatestImage()` returns `null` when no new frame has arrived since the last read, which happens whenever the screen is static or [[ScreenRecorder]] just took the frame. Each method retries 5 times, 10 ms apart, and then falls back to a cached bitmap.

### `takeScreenshotNow(saveImage?, isException?)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `saveImage` | `Boolean` | `false` | Write the result to `filesDir/temp/source.png` |
| `isException` | `Boolean` | `false` | Write to `filesDir/temp/exception.png` instead |

**Returns:** `Bitmap?` - the latest full-screen frame, or the cached one if no new frame arrived. `null` once the projection has stopped (since v2.8.2), or if there is no new frame and no full screenshot is cached.

> [!WARNING]
> - The returned `Bitmap` **is the cache**. Do not `recycle()` it or draw on it, or later calls will return a broken image.
> - The bitmap's width is `displayWidth + rowPadding / pixelStride`. On devices whose `ImageReader` pads its rows, it is a few pixels wider than the screen. The extra columns are on the right edge and contain no screen content.

### `captureArea(cropX, cropY, cropW, cropH, saveImage?, isException?)`

Crops the raw buffer **before** creating the `Bitmap`, which is much faster than taking a full screenshot and cropping it when you only need a small region (for example OCR on a single number).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `cropX`, `cropY` | `Int` | - | Top-left corner of the region |
| `cropW`, `cropH` | `Int` | - | Size of the region |
| `saveImage` | `Boolean` | `false` | Write the result to `filesDir/temp/source.png` |
| `isException` | `Boolean` | `false` | Write to `filesDir/temp/exception.png` instead |

**Returns:** `Bitmap?` - a new bitmap of the region. The size is clamped to at least 1x1 and at most the screen, and the corner is clamped so the region stays on screen. When no new frame arrives, the region is cropped from the cached full screenshot. That cache is only filled by `takeScreenshotNow()`, so `captureArea()` returns `null` if no full screenshot has been taken yet and no new frame is available. Since v2.8.2 it returns `null` once the projection has stopped.

The two methods share frames, so a `captureArea()` call can consume the frame a following `takeScreenshotNow()` would have used. In that case `takeScreenshotNow()` returns the previous cached full screenshot.

## Screen Recording

| Method | Returns | Description |
|---|---|---|
| `startRecording(context)` | `Boolean` | Creates a [[ScreenRecorder]] on the shared `ImageReader`, scaled by `SharedData.recordingResolutionScale`. Returns `false` if the projection is not running, a recording is already active, or the recorder failed to start. |
| `stopRecording()` | `String?` | Stops and finalizes the recording. Returns a display path such as `MyFolder/recordings/recording_20261004_101500.mp4`, or `null` if nothing was recording. |

[[BotService]] calls both automatically when `debug.enableScreenRecording` is on. You only need them for recordings outside that flow.

## Orientation Changes

An `OrientationEventListener` watches the display rotation. When it changes, the service releases the virtual display and creates a new one (with a new `ImageReader`) using the rotated size, which also updates the display metrics in [[SharedData]].

If the display ever gets stuck in the wrong orientation, call `MediaProjectionService.forceGenerateVirtualDisplay(context)` to recreate it by hand.

> [!NOTE]
> - [[ImageUtils]] copies `SharedData.displayWidth` / `displayHeight` when it is constructed. Create a new `ImageUtils` after a rotation, or its regions and scaling use the old size.
> - A running [[ScreenRecorder]] keeps reading from the `ImageReader` it was created with. After a rotation that reader receives no more frames, so the rest of the video repeats the last frame captured before the rotation.

## Stopping

```kotlin
context.startService(MediaProjectionService.getStopIntent(context))
```

The STOP intent posts `MediaProjection.stop()` to the main thread and calls `stopSelf()`. Android then invokes the service's `MediaProjection.Callback.onStop()`, which:

1. Sets `isRunning = false`.
2. Stops any active recording.
3. Releases the virtual display and disables the orientation listener.
4. Unregisters the callback and stops [[BotService]].
5. Clears the cached bitmap and drops the `MediaProjection` reference.
6. Shows a "MediaProjection Service has stopped." toast and cancels all of the app's notifications.
7. Posts `JSEvent("MediaProjectionService", "Not Running")`.

The same callback runs when Android ends the projection itself, for example when the user stops sharing from the system UI.

The notification's Stop action and the overlay dismiss target stop this service with `stopService()` instead of the STOP intent. Since v2.8.2 the service's `onDestroy()` stops the projection too, so those paths run the same `onStop()` cleanup.

> [!NOTE]
> Before v2.8.2, `stopService()` skipped that cleanup. The static `mediaProjection` was never released and `isRunning` stayed `true`, so the next START reused the old projection and ignored the new consent result.

Stopping [[BotService]] during a run ends the run: its `onDestroy()` disables gestures, interrupts the bot thread and runs its cleanup (since v2.8.2). See [how a run stops](Architecture#how-a-run-stops).

## Companion Members

| Member | Type | Description |
|---|---|---|
| `isRunning` | `@Volatile Boolean` | Set `true` by a START intent and `false` by any other intent or by `onStop()`, which every stop path reaches since v2.8.2. |
| `getStartIntent(context, resultCode, data)` | `Intent` | START intent carrying the consent result |
| `getStopIntent(context)` | `Intent` | STOP intent |
| `getScreenCaptureIntent(context)` | `Intent` | The system consent dialog intent. Uses `MediaProjectionConfig.createConfigForDefaultDisplay()` on API 34+. |
| `takeScreenshotNow(saveImage, isException)` | `Bitmap?` | See [Screenshots](#screenshots) |
| `captureArea(x, y, w, h, saveImage, isException)` | `Bitmap?` | See [Screenshots](#screenshots) |
| `startRecording(context)` / `stopRecording()` | `Boolean` / `String?` | See [Screen Recording](#screen-recording) |
| `forceGenerateVirtualDisplay(context)` | - | Recreates the virtual display |
| `getImageReader()` | `ImageReader` | The current reader. Throws if the projection was never started. |

## Notes

- `onCreate()` registers [[GlobalExceptionHandler]].
- The service returns `START_NOT_STICKY` and is not restarted by Android after being killed.
- Ask for consent again every time you start the service after a stop. Android 14+ only accepts each consent result once.
