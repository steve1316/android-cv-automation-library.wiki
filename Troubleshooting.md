# Troubleshooting

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

Problems people hit when integrating or running the library, grouped by area. Each entry gives the symptom, the cause, and the fix.

> [!TIP]
> Filter Logcat by `[AUTO_LIB]` to see only the library's own log lines. Turn on `debug.enableDebugMode` to get match scores and debug images in `filesDir/temp/`.

## Starting a Run

### Tapping the button does nothing, or the run "completes" immediately

**Cause:** Your `StartEvent` subscriber is not registered, runs on another thread, or starts work without waiting for it. [[BotService]] cleans up and reports success the moment the subscriber returns.

**Fix:**
- Register the subscriber with `EventBus.getDefault().register(...)` before the user can tap start.
- Use plain `@Subscribe` (default `ThreadMode.POSTING`). Not `ASYNC`, not `MAIN`.
- If you start your own thread, `join()` it. See [StartEvent](EventBus-Events#startevent).

### A run starts on its own when the app opens

**Cause:** Your subscriber uses `@Subscribe(sticky = true)`. `StartEvent` is posted sticky and never removed, so every new registration receives the last one.

**Fix:** Remove `sticky = true`.

### The app crashes as soon as the services start: `BadTokenException` or "permission denied for window type"

**Cause:** "Display over other apps" was not granted, so [[FloatingOverlayButton]] cannot add its window.

**Fix:** Check `Settings.canDrawOverlays(context)` before starting and send the user to `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`.

### Nothing happens after the screen capture dialog

**Cause:** One of: [[MediaProjectionService]] is not declared with `android:foregroundServiceType="mediaProjection"`, your `onActivityResult()` does not start it, or (targetSdk 34+) `FOREGROUND_SERVICE_MEDIA_PROJECTION` is missing.

**Fix:** Compare your manifest with [step 3 of Getting Started](Getting-Started#3-declare-the-manifest-entries) and look for `MediaProjection Service received START Intent.` in Logcat.

### Android 14 offers "A single app" in the capture dialog and the bot sees only part of the screen

**Fix:** Build the consent intent with `MediaProjectionService.getScreenCaptureIntent(context)`, which asks for full-screen capture on Android 14+.

## Gestures

### `IllegalStateException: Accessibility Service not initialized`

**Cause:** The service never connected in this process. Common right after installing, updating, or force-stopping the app, because of an Android bug.

**Fix:** Ask the user to turn the accessibility service off and on again. The "Accessibility Service ... is now running." toast confirms it connected.

### `IllegalStateException: Accessibility Service is not running`

**Cause:** `MyAccessibilityService.getInstance()` was called while no run is active, for example in your app's startup code or after the run was stopped.

**Fix:** Get the instance inside your `StartEvent` handler.

### `tap()` returns `false` and nothing is tapped

**Cause:** Gestures are disabled (`isGestureAllowed = false`), usually because the screen turned off during this run. They are re-enabled on the next start.

**Fix:** Look for "Gestures disabled" in Logcat. Start a new run.

### Taps land in the wrong place

**Cause:** Usually coordinates that were computed for a different screen size: an [[ImageUtils]] instance created before the virtual display existed or before a rotation, or hard-coded baseline offsets not converted with `relX()` / `relY()`.

**Fix:** Create `ImageUtils` inside the run, and convert every hard-coded offset. Gesture coordinates are always device pixels.

## Template Matching

### `UnsatisfiedLinkError` or "No implementation found" from `org.opencv.android.Utils`

**Cause:** OpenCV's native library was never loaded.

**Fix:** Call `OpenCVLoader.initDebug()` once at app start.

### `FileNotFoundException` for a template

**Cause:** The asset path is wrong. Templates are loaded from `assets/<SharedData.templateSubfolderPathName>/<name>.<SharedData.templateImageExt>`.

**Fix:** Set `SharedData.templateSubfolderPathName` to your folder, pass names without the extension, and check the extension matches `templateImageExt` (default `png`).

### `InterruptedException` from `findImage()` even though nothing was stopped

**Cause:** Template matching throws whenever `BotService.isRunning` is `false`, which is the case outside a run.

**Fix:** Only match during a run.

### Templates are never found on one device but work on another

**Cause:** Usually scale. Templates are authored for a 1080-pixel-wide screen and are resized for others. On some resolutions none of the automatic scales fits well enough.

**Fix:**
1. Turn on debug mode and look at the "Match not found ... with `<score>`" lines in the log. Scores just under the threshold mean a scale or confidence issue.
2. Run `findImage(name, testMode = true)` or `startTemplateMatchingTest()` on that device to find a working scale.
3. Set `customScale` to it (ideally from a user setting).

### `findImage()` is very slow when the image is not on screen

**Cause:** On resolutions other than 720, 1080, 1600 and 2560 pixels wide, a miss tries up to 251 scales per attempt.

**Fix:** Set `customScale` so only one scale is tried. Pass a `region` to search a smaller area. Lower `tries` for checks that are expected to fail.

## OCR

### `findText()` always returns an empty string

Check, in order:

1. **Main thread.** ML Kit delivers results on the main thread. Called from the main thread, `findText()` times out after 5 seconds every time. Call it from the bot thread.
2. **Region.** Look at `debug_<name>_cropped.png` in `filesDir/temp/` with debug mode on. Is the text actually inside the crop?
3. **Threshold.** Look at `debug_<name>_threshold.png`. Light text on a dark background may need `threshold` adjusted, or `thresh = false`.
4. **Tesseract.** If ML Kit finds nothing, the fallback only works after `initTesseract()`. Look for "Tesseract was never initialized" (never called) or "Tesseract I/O Exception" (data file missing) in Logcat.

### Tesseract fails to initialize

**Cause:** Tesseract always loads the language `"eng"`, so it looks for `tessdata/eng.traineddata`, and the file is copied from the **assets root**.

**Fix:** Put `eng.traineddata` directly in `src/main/assets/`. `initTesseract()` returns `true` even when the file is missing, so look for "Tesseract I/O Exception" in Logcat.

### OCR returns only part of the text

**Cause:** ML Kit splits text into blocks and `findText()` returns only the last block by default.

**Fix:** Pass `joinAllBlocks = true`.

## Stopping and Notifications

### The notification's Stop button does nothing, or the bot keeps running after it

**Cause:** Either [[StopServiceReceiver]] is not declared in your manifest, or the app uses a library version before 2.8.2. Before 2.8.2, stopping the services did not end an active run, so the bot kept tapping with no overlay or notification left.

**Fix:** Add the `<receiver>` entry from [[Getting Started]], and update to library 2.8.2 or later. On older versions, interrupt the run before stopping the services, as described in [Stopping](Getting-Started#9-stopping).

### The notification says "Completed successfully with no errors." after I stopped the bot

This is expected. Cleanup writes that message at the end of every run that did not report an exception, replacing "Bot was manually stopped." or "Bot stopped: Device went to sleep.".

### My exceptions do not show up in the notification or on Discord

**Cause:** EventBus catches exceptions thrown in subscribers, so they never reach [[BotService]].

**Fix:** Catch exceptions in your entry point and post `ExceptionEvent(e)`.

### `UninitializedPropertyAccessException: lateinit property notificationManager`

**Cause:** `NotificationUtils.updateNotification()` was called before [[MediaProjectionService]] created the notification.

**Fix:** Only update the notification while the services are running.

## Files

### Where are my logs and recordings?

In `logs/` and `recordings/` under the folder picked through [[UserStorageManager]], or under `/storage/emulated/0/Android/data/<package>/files/` if no folder was picked. Android 11+ hides `Android/data` from most file managers. Use a computer over USB, `adb pull`, or let users pick a folder.

### Recordings will not play

**Cause:** An MP4 is only finalized when the recorder is closed. If the app was killed mid-run, the file is incomplete. After a rotation, the rest of the video repeats the last frame.

**Fix:** End runs normally, and avoid rotating during a recording.

### Only 50 logs are kept

This is by design. [[MessageLog]] deletes the oldest logs beyond 50.

## Settings and Integrations

### Changed settings have no effect

**Cause:** Most library settings are read once at the start of a run. Discord credentials are cached for the life of the process.

**Fix:** Start a new run after changing settings. For Discord, restart the app or clear `DiscordUtils.discordToken` / `discordUserID`.

### Logcat is full of "Setting not found: ... Using default"

This is normal when your database does not define every setting the library reads. Defaults are used.

### Discord messages never arrive

Check, in order: `discord.enableDiscordNotifications` is `true`, the token is a **bot** token, the user ID is numeric, the bot shares a server with the user and the user accepts DMs. Setup failures are logged to Logcat with a `[DISCORD]` prefix. Messages queued after a run ended are never sent.

## Background and Release Builds

### The run stops after a while with the screen on

**Cause:** Battery optimization or a manufacturer's background limits killed the app.

**Fix:** See [[BatteryOptimizationUtils]], and [dontkillmyapp.com](https://dontkillmyapp.com/) for vendor-specific steps.

### Everything works in debug builds but subscribers never fire in release

**Cause:** R8 removed or renamed `@Subscribe` methods. The library ships no consumer ProGuard rules.

**Fix:** Keep your subscriber methods. See [R8 / ProGuard](EventBus-Events#r8--proguard).
