# ImageUtils

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.ImageUtils`

**Type:** `open class ImageUtils(protected val context: Context)`, designed to be subclassed
**Source:** [`ImageUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/ImageUtils.kt)

---

## Overview

`ImageUtils` answers "what is on the screen right now?". It provides:

- **Template matching** with OpenCV, with automatic template scaling for non-baseline resolutions.
- **OCR** with Google ML Kit, falling back to Tesseract.
- **Pixel checks** for exact or tolerant color tests.
- **Bitmap helpers** for screenshots, regions, templates and safe cropping.
- **Coordinate scaling** from the 1080x2340 baseline to the current device.

Almost every method is `open`, and the OCR setup methods are `protected`, so the intended use is a subclass in your app.

## Setting Up a Subclass

```kotlin
class MyImageUtils(context: Context) : ImageUtils(context) {
    override var confidence = 0.85

    init {
        // Templates live in src/main/assets/images/.
        SharedData.templateSubfolderPathName = "images"

        // Copies assets/eng.traineddata into internal storage and creates both Tesseract instances.
        initTesseract("eng.traineddata")

        debugMode = SettingsHelper.getBooleanSetting("debug", "enableDebugMode", false)
    }
}
```

> [!IMPORTANT]
> - Call `OpenCVLoader.initDebug()` once at app start (see [[Getting Started]]). Every matching and OCR method converts `Bitmap`s to OpenCV `Mat`s.
> - Create the instance **after** [[MediaProjectionService]] has started, ideally inside your `StartEvent` handler. The constructor copies `SharedData.displayWidth` and `displayHeight`, and the resolution flags, scale lists and regions below are all computed from that copy. Create a new instance after a screen rotation.
> - Template matching throws `InterruptedException` whenever `BotService.isRunning` is `false`. Use it only during a run.

The constructor also initializes ML Kit by hand (the library's manifest disables ML Kit's automatic `ContentProvider` init to avoid a rare startup crash) and sets `matchFilePath` to `filesDir/temp`, where debug images are written.

## Configuration Properties

| Property | Visibility | Type | Default | Description |
|---|---|---|---|---|
| `confidence` | `open var` | `Double` | `0.8` | Minimum score for `findImage()` when no per-call confidence is given |
| `confidenceAll` | `open var` | `Double` | `0.8` | Minimum score for `findAll()` when no per-call confidence is given |
| `debugMode` | `open var` | `Boolean` | `false` | Writes debug images to `filesDir/temp/` and logs every match score to [[MessageLog]] |
| `customScale` | `open var` | `Double` | `1.0` | Template scale to use instead of the automatic scale ranges. See below. |
| `matchMethod` | `protected open var` | `Int` | `Imgproc.TM_CCOEFF_NORMED` | OpenCV matching method. `TM_SQDIFF` and `TM_SQDIFF_NORMED` are also handled (a match is a score at or below `1 - confidence`). |
| `matchFilePath` | `protected open var` | `String` | `filesDir/temp` | Folder for debug images |
| `displayWidth`, `displayHeight` | `open val` | `Int` | From [[SharedData]] at construction | Screen size used by this instance |
| `regionTopHalf` | `open val` | `IntArray` | `(0, 0, w, h/2)` | Ready-made search region |
| `regionBottomHalf` | `open val` | `IntArray` | `(0, h/2, w, h/2)` | Ready-made search region |
| `regionMiddle` | `open val` | `IntArray` | `(0, h/4, w, h/2)` | Ready-made search region |

Regions everywhere in this class are `intArrayOf(x, y, width, height)` in device pixels. `intArrayOf(0, 0, 0, 0)` means the full screenshot.

## Device Resolution Handling

Template images are expected to be cropped from a **1080-pixel-wide portrait** screen (the 1080x2340 baseline). On other screens the template is resized before matching. Which scales are tried depends on the device and on `customScale`:

| Condition (checked in order) | `findImage()` | `matchAll()` / `findAll()` |
|---|---|---|
| `testScale` passed (testing only) | `[testScale]` | n/a |
| `customScale != 1.0` | `[customScale]` | `customScale - 0.02` to `customScale + 0.04` in 0.01 steps (7 scales) |
| Width 720 (`is720p`) | 0.50 to 0.69 in 0.01 steps (20 scales) | same |
| Width 1600 or 2560 (`isTablet`, Galaxy Tab S7) | 1.00 to 1.99 in 0.01 steps (100 scales) | same |
| Width 1080 (`is1080p`) | `[1.0]` | same |
| Any other width | 0.50 to 3.00 in 0.01 steps (251 scales) | same |

The scales are tried in order and matching stops at the first scale that clears the confidence threshold. The upper ends are 0.69 and 1.99 rather than 0.70 and 2.00 because the lists are built by repeatedly adding 0.01 to a `Double`. A subclass calling the `protected` `match()` directly gets the 7-scale `customScale` range by default, because `useSingleScale` defaults to `false`. Only `findImage()` passes `true`.

> [!TIP]
> On an "any other width" device, a template that is **not** on screen costs up to 251 matching passes per attempt. Find the right scale once with `findImage(..., testMode = true)` or `startTemplateMatchingTest()`, then set `customScale` (for example from a user setting) so every later call tries a single scale.

`is1080p` only checks the width, so any 1080-pixel-wide phone (1080x2400, 1080x2340, ...) matches at scale 1.0.

## Template Matching

### How a match is computed

1. If a region is given, the screenshot is cropped to it with `createSafeBitmap()`.
2. The template is resized to the current scale.
3. Both images are converted to grayscale and compared with `Imgproc.matchTemplate()`.
4. The best location is accepted if its score clears the threshold.
5. The returned point is the **center** of the match, shifted back into full-screen coordinates when a region was used.

If the scaled template is larger than the source (or region), it is cropped from its top-left corner to the source size before matching. A region that is smaller than the template therefore only matches the template's top-left part.

All OpenCV `Mat`s are released on every path, including early returns and interruptions.

### `findImage(templateName, tries?, confidence?, region?, suppressError?, testMode?, retryDelayMs?)`

Finds one occurrence of a template.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `templateName` | `String` | - | Asset name without extension, inside `SharedData.templateSubfolderPathName` |
| `tries` | `Int` | `5` | How many screenshots to try |
| `confidence` | `Double` | `0.0` | Per-call threshold. `0.0` uses the `confidence` property. |
| `region` | `IntArray` | `(0, 0, 0, 0)` | Search region |
| `suppressError` | `Boolean` | `false` | Skip the "Failed to find" warning in [[MessageLog]] |
| `testMode` | `Boolean` | `false` | Scale discovery mode. See below. |
| `retryDelayMs` | `Long` | `100` | Pause before taking a fresh screenshot for the next try |

**Returns:** `Pair<Point?, Bitmap>` - the match center (or `null`) and the screenshot that was searched last. Reuse that bitmap for follow-up work such as OCR on the same frame.

The template is loaded once. Each try matches against a **new** screenshot taken after `retryDelayMs`, so `tries = 5` gives the screen roughly half a second to change. A missing asset throws `FileNotFoundException`.

```kotlin
val (location, screenshot) = imageUtils.findImage("confirm_button", tries = 3, region = imageUtils.regionBottomHalf)
if (location != null) {
    MyAccessibilityService.getInstance().tap(location.x, location.y, "confirm_button")
}
```

**Test mode.** With `testMode = true`, `customScale` is set to `0.20`, `tries` to 80, and the **same** screenshot is matched while `customScale` increases by 0.01 per try. On success it logs the working scale and recommends the next four to [[MessageLog]]. `customScale` is left at the found value afterwards.

### `findAll(templateName, region?, confidence?)`

Finds every occurrence of a template in **one** screenshot.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `templateName` | `String` | - | Asset name without extension |
| `region` | `IntArray` | `(0, 0, 0, 0)` | Search region |
| `confidence` | `Double` | `0.0` | Per-call threshold. `0.0` uses `confidenceAll`. |

**Returns:** `ArrayList<Point>` - match centers sorted **top to bottom**, with ties broken left to right. Empty when nothing is found.

It finds the first scale that produces a match, then repeatedly matches at that scale, painting a black rectangle over each hit so it is not found again, until the best remaining score drops below the threshold. A hit exactly 1 pixel to the right of and/or below an existing hit is skipped. Finding an exact repeat of an existing hit ends the search.

### `waitVanish(templateName, timeout?, region?, suppressError?)`

Polls once per second until the template is gone.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `templateName` | `String` | - | Asset name without extension |
| `timeout` | `Int` | `5` | Roughly how many seconds to wait |
| `region` | `IntArray` | `(0, 0, 0, 0)` | Search region |
| `suppressError` | `Boolean` | `false` | Passed to each `findImage()` check |

**Returns:** `Boolean` - `true` once the template is not found, `false` on timeout.

### `startTemplateMatchingTest(mapping)`

A diagnostic that finds working scale and confidence pairs for a set of templates on the current screen.

```kotlin
val results = imageUtils.startTemplateMatchingTest(
    mutableMapOf(
        "home_button" to mutableListOf(),
        "settings_icon" to mutableListOf(),
    ),
)
// results["home_button"] == [ScaleConfidenceResult(scale = 1.0, confidence = 0.8)] when the defaults work.
```

For each key it first tries scale 1.0 at confidence 0.8. If that fails it tries every scale from 0.5 to 2.9 in steps of 0.1, each at confidences 0.6 to 1.0 in steps of 0.1, and records every combination that matched. Results are added to the lists in place and the map is returned.

## Pixel Checks

### `checkColorAtCoordinates(x, y, rgb, tolerance?)`

Takes a fresh screenshot and compares one pixel.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `x`, `y` | `Int` | - | Pixel position in device pixels |
| `rgb` | `IntArray` | - | Expected color as `[red, green, blue]`, 0 to 255 each |
| `tolerance` | `Int` | `0` | Allowed difference per channel |

**Returns:** `Boolean` - `true` if every channel is within `tolerance`. Out-of-bounds coordinates return `false`.

### `pixelSearch(bitmap, red, blue, green, suppressError?)`

Scans a bitmap for the first pixel with an exact color.

> [!WARNING]
> The parameters are in **red, blue, green** order, not RGB. Use named arguments to avoid mistakes: `pixelSearch(bitmap, red = 255, green = 200, blue = 0)`.

**Returns:** `Pair<Int, Int>` - the `(x, y)` of the first hit, or `(-1, -1)`. The scan goes column by column, so the first hit is the left-most matching column.

## Bitmap Helpers

| Method | Returns | Description |
|---|---|---|
| `getSourceBitmap(saveImage = debugMode)` | `Bitmap` | Full screenshot from [[MediaProjectionService]]. Retries once, then throws `IllegalStateException`. The bitmap is the service's cache, so do not recycle it. |
| `getRegionBitmap(x, y, w, h)` | `Bitmap` | A region captured with `captureArea()`, faster than cropping a full screenshot. Throws `IllegalStateException` on failure. |
| `getTemplateBitmap(templateName, templatePath?)` | `Bitmap?` | Loads a template from assets without taking a screenshot. Useful for template dimensions. Throws `FileNotFoundException` if the asset is missing. |
| `getBitmaps(templateName, templatePath?)` | `Pair<Bitmap, Bitmap?>` | Screenshot plus template |
| `createSafeBitmap(source, x, y, width, height, context)` | `Bitmap?` | Crops with clamping instead of throwing. Logs a warning when it had to clamp and returns `null` if nothing is left. `context` is a label for the log message. |
| `getBitmapFromURL(url)` | `Bitmap` | Downloads an image. Runs network I/O on the calling thread, so never call it on the main thread. |
| `cropToRegion(source, region, context)` | `Triple<Bitmap, Int, Int>` | `protected`. Crops to a region and returns the x and y offsets of the crop. |

## Coordinate Scaling

Use these to convert hard-coded offsets that were measured on the baseline 1080x2340 screen.

| Method | Returns | Description |
|---|---|---|
| `relWidth(oldX)` | `Int` | `oldX * displayWidth / 1080` |
| `relHeight(oldY)` | `Int` | `oldY * displayHeight / 2340` |
| `relX(baseX, offset)` | `Int` | `baseX + relWidth(offset)`, e.g. an offset from a match location |
| `relY(baseY, offset)` | `Int` | `baseY + relHeight(offset)` |

```kotlin
// The value text sits 150 baseline pixels to the right of the label.
val (label, screenshot) = imageUtils.findImage("speed_label")
if (label != null) {
    val region = intArrayOf(imageUtils.relX(label.x, 150), imageUtils.relY(label.y, -30), imageUtils.relWidth(200), imageUtils.relHeight(60))
    val text = imageUtils.findText(region, sourceBitmap = screenshot, detectDigitsOnly = true)
}
```

> [!NOTE]
> Both `relWidth()` and `relHeight()` return the input unchanged whenever the screen is **1080 pixels wide**, whatever its height. Apps that support several 1080-wide heights with one set of offsets rely on this. For example, Uma Android Automation supports 1080x1920 and 1080x2340. Only screens of other widths get scaled vertical offsets.

## OCR

### `findText(cropRegion, grayscale?, thresh?, threshold?, thresholdMax?, scale?, sourceBitmap?, detectDigitsOnly?, debugName?, joinAllBlocks?)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `cropRegion` | `IntArray` | - | `(x, y, width, height)` to read |
| `grayscale` | `Boolean` | `true` | Convert to grayscale first |
| `thresh` | `Boolean` | `true` | Apply a binary threshold |
| `threshold` | `Double` | `130.0` | Threshold lower bound |
| `thresholdMax` | `Double` | `255.0` | Value given to pixels above the threshold |
| `scale` | `Double` | `1.0` | Resize factor applied after preprocessing. Must be greater than 0. Negative values are clamped to 0, which then throws when the bitmap is resized. |
| `sourceBitmap` | `Bitmap?` | `null` | Reuse an existing screenshot. A new one is taken when `null`. |
| `detectDigitsOnly` | `Boolean` | `false` | Use the digits-only Tesseract instance if Tesseract is needed |
| `debugName` | `String` | `"ocr"` | Name used for debug image files and log lines |
| `joinAllBlocks` | `Boolean` | `false` | Return every ML Kit text block, sorted top to bottom then left to right and joined with newlines. `false` returns only the **last** block ML Kit reports. |

**Returns:** `String` - the recognized text, or `""` if nothing was read, the region was empty after clamping, or the thread was interrupted.

```mermaid
graph LR
    A[Crop region<br/>widened to 32x32 minimum] --> B{grayscale?}
    B -- yes --> C[RGB to gray]
    B -- no --> D[unchanged]
    C --> E{thresh?}
    D --> E
    E -- yes --> F[binary threshold]
    E -- no --> G[unchanged]
    F --> H[scale]
    G --> H
    H --> I[ML Kit, 5 s timeout]
    I -- text found --> K[return text]
    I -- "error, timeout or empty" --> J[Tesseract]
    J --> K
```

Details worth knowing:

- ML Kit needs at least 32x32 pixels. Smaller regions are widened to 32 in each short dimension, growing right and down from `(x, y)`, and a warning is logged.
- ML Kit runs asynchronously. `findText()` blocks on a latch for up to 5 seconds. ML Kit delivers its result on the main thread, so **never call `findText()` from the main thread** or it will always time out.
- If the bot thread is interrupted while waiting, `findText()` restores the interrupt flag and returns `""` without trying Tesseract. Your next sleep or gesture then throws `InterruptedException`.
- Tesseract is only used if `initTesseract()` was called. Otherwise the fallback logs a warning and the result stays empty. If it was called but the data file was missing, the instances exist but read nothing, and no warning is logged at OCR time.

### Tesseract setup

| Method | Visibility | Description |
|---|---|---|
| `initTesseract(traineddataFileName)` | `protected` | Copies the file from the **assets root** to `filesDir/tesseract/tessdata/` (first run only) and creates two `TessBaseAPI` instances. Appends `.traineddata` if missing. Always returns `true`: a missing asset is only logged ("Tesseract I/O Exception") and the result of `TessBaseAPI.init()` is not checked. |
| `checkTesseractInitialization(traineddataFileName)` | `protected` | Calls `initTesseract()` only if it has not run yet |
| `readTextWithTesseract(bitmap, digitsOnly?)` | `protected` | Runs Tesseract on an already-processed bitmap under a lock. Returns `null` if Tesseract is not initialized or fails. |

| Instance | Page segmentation | Restrictions |
|---|---|---|
| `tessBaseAPI` | `PSM_SINGLE_BLOCK` | none |
| `tessDigitsBaseAPI` | `PSM_SINGLE_LINE` | Whitelist `0123456789`, letters and common symbols blacklisted, numeric mode on |

> [!WARNING]
> Both instances are always initialized with the language `"eng"`, whatever file name you pass. Tesseract looks for `tessdata/eng.traineddata`, so the asset must be named `eng.traineddata`.

Tesseract's API is not thread-safe. All library access goes through a single lock, so parallel `findText()` calls are safe, but they wait for each other when they fall back to Tesseract. If your subclass calls `tessBaseAPI` directly, use `readTextWithTesseract()` instead so you share that lock.

## Debug Output

With `debugMode = true`, files are written to `filesDir/temp/` (emptied at the start of every run):

| File | Written by |
|---|---|
| `source.png` | Every `getSourceBitmap()` / `getRegionBitmap()` call that saves |
| `match.png` | `findImage()` on success, with the match outlined |
| `matchAll.png` | `findAll()`, with every hit painted over |
| `debug_<debugName>_cropped.png` | `findText()`, the crop before processing |
| `debug_<debugName>_threshold.png` | `findText()`, after thresholding |

`findImage()` captures its own screenshots with `saveImage = false`, so it does not write `source.png` on every try.

## Other Members

| Member | Description |
|---|---|
| `ScaleConfidenceResult(scale, confidence)` | Data class used by `startTemplateMatchingTest()` |
| `wait(seconds)` | `protected open`. Blocks the thread with a coroutine delay. |
| `adjustTriggerNewImageSwipeBehavior(...)` | `protected open`. Legacy. It stores swipe coordinates that are no longer used anywhere. |
| `lowerEndScales`, `middleEndScales`, `tabletScales` | `protected open`. The scale lists from the table above. Override to change the ranges. |
