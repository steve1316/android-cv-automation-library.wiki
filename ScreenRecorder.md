# ScreenRecorder

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.ScreenRecorder`

**Type:** `class ScreenRecorder(context, width, height, imageReader) : AutoCloseable`
**Source:** [`ScreenRecorder.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/ScreenRecorder.kt)

---

## Overview

`ScreenRecorder` records the screen to an H.264 MP4 while the bot runs, which makes it much easier to see what the bot saw when a run goes wrong. It reads frames from the **same** `ImageReader` that [[MediaProjectionService]] uses for screenshots, so it needs no second `VirtualDisplay` and no second consent prompt.

Recording starts as soon as the object is constructed and stops when `close()` is called.

> [!NOTE]
> You normally do not create a `ScreenRecorder` yourself. Turn on `debug.enableScreenRecording` and [[BotService]] records every run through `MediaProjectionService.startRecording()` and `stopRecording()`.

## Why It Works This Way

The current design is the third attempt:

1. **`MediaRecorder` on a second `VirtualDisplay`.** On Android 14+ this triggered a second consent prompt and invalidated the display used for screenshots.
2. **Passive capture from screenshot calls.** Video was choppy and uneven because frames only arrived when the bot happened to take a screenshot.
3. **Active capture thread (current).** A dedicated thread pulls the latest frame at a fixed rate, while screenshots keep working normally.

## Pipeline

```mermaid
graph LR
    IR[Shared ImageReader] --> CT[VideoCaptureThread<br/>acquireLatestImage at target FPS]
    IR --> SS[Screenshot calls]
    CT -- "Bitmap copies" --> Q[LinkedBlockingQueue<br/>capacity 10]
    Q --> ET[VideoEncoderThread]
    ET -- "draw onto input Surface<br/>+ device info overlay" --> MC[MediaCodec<br/>video/avc]
    MC --> MM[MediaMuxer<br/>MPEG-4]
    MM --> F["recordings/recording_yyyyMMdd_HHmmss.mp4"]
```

| Thread | Role |
|---|---|
| `VideoCaptureThread` | Every `1000 / fps` ms, takes the latest frame and queues a copy. When no new frame is available (static screen, or a screenshot just took it), it queues the last frame again so the video keeps its timing. If the queue is full, the frame is dropped. |
| `VideoEncoderThread` | Takes frames off the queue, draws them scaled onto the encoder's input `Surface`, and drains encoded output into the muxer. Keeps going until recording stops and the queue is empty. |
| Caller | Constructs the recorder and later calls `close()`. |

Each frame gets a small overlay in the top-left corner with the device info, for example `1080x2340 DPI 450 Density 2.8125`.

## Configuration

All settings come from [[SharedData]], which reads them through [[SettingsHelper]]:

| Setting | SharedData property | Default | Notes |
|---|---|---|---|
| `debug.enableScreenRecording` | `enableScreenRecording` | `false` | Read by [[BotService]] at the start of a run |
| `debug.recordingBitRate` | `recordingBitRate` | 6 Mbps | Values of 100 or less are treated as Mbps. Larger values are bits per second. |
| `debug.recordingFrameRate` | `recordingFrameRate` | `30` | 30 and 60 are the intended values. Anything else logs a warning but is still used. |
| `debug.recordingResolutionScale` | `recordingResolutionScale` | `1.0` | Clamped to 0.25 to 1.0. Applied by `MediaProjectionService.startRecording()`. |

The encoder uses an I-frame every second.

## Output Location

The file is opened through [[UserStorageManager]]:

| Storage mode | File |
|---|---|
| A folder was picked through SAF | `<picked folder>/recordings/recording_<yyyyMMdd_HHmmss>.mp4` |
| No folder configured | `getExternalFilesDir(null)/recordings/recording_<yyyyMMdd_HHmmss>.mp4` |

If no writable descriptor can be opened, the constructor throws `RuntimeException`. `MediaProjectionService.startRecording()` catches it and returns `false`.

## Public Members

| Member | Type | Description |
|---|---|---|
| `isRecording` | `Boolean` | `true` from construction until `close()` |
| `outputDisplayName` | `String` | File name, e.g. `recording_20261004_101500.mp4` |
| `outputDisplayPath` | `String` | `<storage label>/recordings/<file name>`, for logs and UI |
| `close()` | - | Stops recording and finalizes the file. Safe to call more than once. |

### What `close()` does

1. Flips `isRecording` to `false`. A second call returns immediately.
2. Waits up to 2 seconds for the capture thread to finish.
3. Waits up to 5 seconds for the encoder thread to drain the queue, signal end of stream, and write the remaining output.
4. Stops and releases `MediaCodec`, stops and releases `MediaMuxer`, and releases the input `Surface`.
5. Recycles the cached frame and any frames left in the queue.
6. Closes the file descriptor last, so the file is complete before it is released.

> [!IMPORTANT]
> An MP4 is only playable after the muxer has been stopped. If the process is killed mid-run, the partial file usually cannot be opened. [[BotService]] stops the recording at the very start of `performCleanUp()`, and the MediaProjection stop callback stops it too.

## Limitations

- **Rotation.** The recorder keeps the `ImageReader` it was created with. When [[MediaProjectionService]] recreates the virtual display after a rotation, that reader gets no more frames and the rest of the video repeats the last pre-rotation frame.
- **Frame sharing.** The recorder and screenshots compete for frames. Screenshots fall back to their own cache when the recorder took the latest frame, so the bot keeps working, but on a static screen each side may see slightly older frames.
- **Start-up race.** The capture and encoder threads are started before the recording flag is set, and both loops exit when the flag is `false`. If a thread is scheduled before the flag is set, it exits at once, and the recording can come out empty or unplayable. This is rare but possible.
- **Memory.** Frames are captured and queued at full device resolution (up to 10 `Bitmap` copies at once). `recordingResolutionScale` only shrinks the encoded video, not these frames.
