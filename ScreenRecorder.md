# ScreenRecorder

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.ScreenRecorder`

**Type:** Class implementing `AutoCloseable`
**Source:** [ScreenRecorder.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/ScreenRecorder.kt)

## Overview

`ScreenRecorder` captures video from the device screen at a configurable FPS and saves it as an H.264-encoded MP4 file. It is designed to work alongside the existing screenshot system by sharing the same `ImageReader` — no second `VirtualDisplay` or consent prompt is required.

This is particularly important on **Android 14+**, where creating a second `VirtualDisplay` for recording triggers a second user consent dialog and can invalidate the original display used for screenshots.

## Design History

This implementation is the result of iterating through several approaches:

1. **MediaRecorder with a second VirtualDisplay** — triggered a second consent prompt on Android 14+ and invalidated the original VirtualDisplay.
2. **Passive ImageReader capture** — feeding frames from the bot's screenshot calls was too choppy and inconsistent since it depended on screenshot frequency.
3. **Active capture thread (current)** — a dedicated background thread pulls frames from the shared ImageReader at a fixed FPS, producing smooth video while screenshots continue working normally.

## Architecture

```mermaid
graph LR
    subgraph Shared
        IR[ImageReader] --> CT[Capture Thread]
        IR --> SS[Screenshot calls]
    end
    CT -- "Bitmap frames" --> FQ[Frame Queue<br/>LinkedBlockingQueue<10>]
    FQ --> ET[Encoder Thread]
    ET --> MC[MediaCodec<br/>H.264 encoder]
    MC --> MM[MediaMuxer<br/>MP4 container]
    MM --> F[recordings/*.mp4]
```

### Three Threads

| Thread | Name | Role |
|---|---|---|
| Capture | `VideoCaptureThread` | Pulls frames from `ImageReader` at the target FPS interval. If no new image is available (static screen or frame consumed by screenshotting), reuses the last captured bitmap. |
| Encoder | `VideoEncoderThread` | Polls frames from the queue, draws them onto the encoder's input `Surface`, and drains compressed output buffers into the muxer. |
| Main | (caller) | Creates the recorder and later calls `close()` to stop it. |

## Configuration

Recording parameters are read from [[SharedData]], which in turn reads from [[SettingsHelper]]:

| Setting | SharedData Property | Default | Description |
|---|---|---|---|
| `debug.enableScreenRecording` | `enableScreenRecording` | `false` | Master toggle for recording |
| `debug.recordingBitRate` | `recordingBitRate` | `6` (Mbps) | H.264 bit rate. Values ≤100 are treated as Mbps and multiplied by 1,000,000. |
| `debug.recordingFrameRate` | `recordingFrameRate` | `30` | Target FPS (30 or 60 recommended) |
| `debug.recordingResolutionScale` | `recordingResolutionScale` | `1.0` | Scale factor (0.25-1.0). Lower = smaller files. Applied to both width and height. |

## Output

Recordings are saved to:
```
<external-files-dir>/recordings/recording_<yyyyMMdd_HHmmss>.mp4
```

The `outputFile` property provides the `File` reference after recording starts.

## Text Overlay

Each video frame includes a semi-transparent device info overlay at the top-left corner showing:
```
1080x2340 DPI 450 Density 3.0
```

The text size and position scale proportionally with the recording resolution to remain readable at any scale.

## Usage

You typically don't interact with `ScreenRecorder` directly. It is managed by `MediaProjectionService`:

```kotlin
// Start recording (called by BotService if enabled)
MediaProjectionService.startRecording(context)

// Stop recording (called during cleanup)
val videoFile: File? = MediaProjectionService.stopRecording()
```

## Resource Management

When `close()` is called (or the recorder is used in a `use` block):

1. Sets `_isRecording` to `false` (atomic).
2. Waits for the capture thread to finish (2-second timeout).
3. Waits for the encoder thread to finish (5-second timeout). The encoder thread signals end-of-stream and drains remaining buffers.
4. Releases `MediaCodec`, `MediaMuxer`, and the input `Surface`.
5. Recycles the last captured bitmap and any remaining frames in the queue.
