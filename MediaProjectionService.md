# MediaProjectionService

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.MediaProjectionService`

**Type:** Android foreground `Service`
**Source:** [MediaProjectionService.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/MediaProjectionService.kt)

## Overview

`MediaProjectionService` manages Android's MediaProjection API to capture screenshots from the device screen. It creates a `VirtualDisplay` backed by an `ImageReader`, which provides the raw image buffers that `ImageUtils` uses for template matching and OCR. It also serves as the entry point for starting `BotService`, and optionally manages screen recording via `ScreenRecorder`.

This is a **foreground service** — it displays a persistent notification while active to comply with Android's foreground service requirements.

## Startup Flow

```mermaid
sequenceDiagram
    participant Activity as Your Activity
    participant MPS as MediaProjectionService
    participant VD as VirtualDisplay
    participant IR as ImageReader
    participant BS as BotService

    Activity->>Activity: Request screen capture permission
    Activity->>MPS: startService(getStartIntent(context, resultCode, data))
    MPS->>MPS: Create foreground notification
    MPS->>MPS: startMediaProjection(resultCode, data)
    MPS->>VD: createVirtualDisplay()
    VD->>IR: ImageReader.newInstance(width, height, RGBA_8888, 5)
    MPS->>MPS: Register OrientationChangeCallback
    MPS->>MPS: Register MediaProjectionStopCallback
    MPS->>BS: startService(BotService)
```

### In Your Activity

```kotlin
// 1. Get the screen capture intent
val intent = MediaProjectionService.getScreenCaptureIntent(this)
startActivityForResult(intent, REQUEST_CODE_MEDIA_PROJECTION)

// 2. In onActivityResult, start the service
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    if (requestCode == REQUEST_CODE_MEDIA_PROJECTION && resultCode == RESULT_OK) {
        val serviceIntent = MediaProjectionService.getStartIntent(this, resultCode, data!!)
        startForegroundService(serviceIntent)
    }
}
```

On Android 14+ (API 34), `getScreenCaptureIntent()` uses `MediaProjectionConfig.createConfigForDefaultDisplay()` to prefer full-screen capture over single-app capture.

## Screenshot Capture

### `takeScreenshotNow(saveImage?, isException?)`

Acquires the latest image from the `ImageReader` and converts it to a `Bitmap`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `saveImage` | `Boolean` | `false` | If `true`, saves the bitmap to `/files/temp/source.png` (or `exception.png` if `isException` is true) |
| `isException` | `Boolean` | `false` | Flags the save as part of exception logging |

**Returns:** `Bitmap?` — the screenshot, or `null` if no image could be acquired.

**Caching behavior:** The service maintains a `lastBitmap` cache. If `ImageReader.acquireLatestImage()` returns `null` (e.g., static screen or frame consumed by `ScreenRecorder`), it retries up to 5 times with 10ms delays, then falls back to the cached bitmap.

### `captureArea(cropX, cropY, cropW, cropH, saveImage?, isException?)`

An optimized alternative to `takeScreenshotNow()` that crops the image buffer **before** creating the Bitmap. This avoids the overhead of creating a full-screen Bitmap and then cropping it, which is significantly faster for small regions.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `cropX` | `Int` | — | X-coordinate of the crop region |
| `cropY` | `Int` | — | Y-coordinate of the crop region |
| `cropW` | `Int` | — | Width of the crop region |
| `cropH` | `Int` | — | Height of the crop region |
| `saveImage` | `Boolean` | `false` | Save the result to disk |
| `isException` | `Boolean` | `false` | Flag for exception logging |

**Returns:** `Bitmap?` — the cropped screenshot.

All parameters are automatically clamped to valid bounds to prevent out-of-bounds exceptions.

## Screen Recording

Recording is managed through `ScreenRecorder` but initiated/stopped via `MediaProjectionService`:

| Method | Description |
|---|---|
| `startRecording(context)` | Creates a `ScreenRecorder` instance using the shared `ImageReader`. Returns `false` if MediaProjection is not running or recording is already in progress. |
| `stopRecording()` | Stops the current recording and returns the `File` path of the saved `.mp4`, or `null` if no recording was active. |

## Orientation Handling

The service registers an `OrientationChangeCallback` that detects device rotation. When rotation changes:

1. The current `VirtualDisplay` is released.
2. A new `VirtualDisplay` is created with updated dimensions from `DisplayMetrics`.
3. `SharedData.displayWidth`, `SharedData.displayHeight`, `SharedData.displayDPI`, and `SharedData.displayDensity` are updated.

You can also force this manually via `forceGenerateVirtualDisplay(context)` if the VirtualDisplay gets stuck in the wrong orientation.

## Stopping the Service

Send a stop intent:

```kotlin
val stopIntent = MediaProjectionService.getStopIntent(context)
context.startService(stopIntent)
```

The `MediaProjectionStopCallback` handles cleanup:

1. Stops any active recording.
2. Releases the VirtualDisplay.
3. Disables orientation callbacks.
4. Stops `BotService`.
5. Clears the bitmap cache.
6. Sets `mediaProjection` to `null`.
7. Cancels all notifications.
8. Posts a `JSEvent("MediaProjectionService", "Not Running")` to notify the frontend.

## Static Members

| Member | Type | Description |
|---|---|---|
| `isRunning` | `Boolean` | Whether the MediaProjection is currently active |
| `getImageReader()` | `ImageReader` | Returns the current ImageReader instance (used by `ScreenRecorder`) |
| `getStartIntent(context, resultCode, data)` | `Intent` | Creates a START intent for this service |
| `getStopIntent(context)` | `Intent` | Creates a STOP intent for this service |
| `getScreenCaptureIntent(context)` | `Intent` | Creates the system screen capture permission dialog intent |
