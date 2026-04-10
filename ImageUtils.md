# ImageUtils

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.ImageUtils`

**Type:** Open class (designed to be subclassed)
**Source:** [ImageUtils.kt](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/ImageUtils.kt)

## Overview

`ImageUtils` is the image processing powerhouse of the framework. It provides template matching via OpenCV, OCR via Google ML Kit and Tesseract, pixel color searching, and coordinate translation utilities. This is the primary class you'll interact with when building automation logic — it answers the question "what's on the screen right now?"

The class is `open`, meaning you are expected to subclass it in your app to override configuration properties like `confidence`, `customScale`, and `debugMode`.

## Configuration Properties

These properties control how template matching and OCR behave. Override them in your subclass or set them at runtime:

| Property | Type | Default | Description |
|---|---|---|---|
| `confidence` | `Double` | `0.8` | Minimum confidence threshold for single-image template matching (`findImage`, `match`) |
| `confidenceAll` | `Double` | `0.8` | Minimum confidence threshold for multi-image template matching (`findAll`, `matchAll`) |
| `debugMode` | `Boolean` | `false` | When `true`, saves debug images (cropped regions, match rectangles, OCR intermediaries) to `/files/temp/` and logs detailed match results |
| `customScale` | `Double` | `1.0` | Custom scale factor for template images. Set this for non-1080p devices. |
| `matchMethod` | `Int` | `TM_CCOEFF_NORMED` | OpenCV template matching algorithm. Options include `TM_SQDIFF`, `TM_SQDIFF_NORMED`, `TM_CCORR_NORMED`, `TM_CCOEFF_NORMED`, etc. |

## Device Resolution Handling

Template images are assumed to be captured from a **1080p portrait** device (the baseline). For other resolutions, the framework automatically scales templates:

| Device Type | Detection | Scale Range |
|---|---|---|
| 1080p portrait | `displayWidth == 1080` | `1.0` (no scaling) |
| 720p portrait | `displayWidth == 720` | `0.50` to `0.70` |
| Tablet (Galaxy Tab S7) | `displayWidth == 1600` or `2560` | `1.00` to `2.00` |
| Other resolutions | Everything else | `0.50` to `3.00` |

When `customScale` is set to a value other than `1.0`, the framework tries a narrow range around that value (±0.02 to +0.04) unless `useSingleScale` is `true`.

### Pre-defined Screen Regions

Convenience regions for restricting template matching to part of the screen:

| Property | Region |
|---|---|
| `regionTopHalf` | `(0, 0, width, height/2)` |
| `regionBottomHalf` | `(0, height/2, width, height/2)` |
| `regionMiddle` | `(0, height/4, width, height/2)` |

## Template Matching

### `findImage(templateName, tries?, confidence?, region?, suppressError?, testMode?)`

The primary method for locating a single image on screen. Takes a screenshot, loads the template from assets, and performs multi-scale template matching.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `templateName` | `String` | — | File name of the template (without extension) in the assets subfolder |
| `tries` | `Int` | `5` | Number of retry attempts |
| `confidence` | `Double` | `0.0` | Custom confidence (0.0 = use class default) |
| `region` | `IntArray` | `(0,0,0,0)` | Restrict search to `(x, y, width, height)`. `(0,0,0,0)` = full screen |
| `suppressError` | `Boolean` | `false` | Suppress "not found" warning in logs |
| `testMode` | `Boolean` | `false` | Enables scale discovery mode (tries 80 scales from 0.20 upward) |

**Returns:** `Pair<Point?, Bitmap>` — the match location (or `null`) and the source screenshot.

**Usage:**
```kotlin
val (location, screenshot) = imageUtils.findImage("confirm_button", region = imageUtils.regionBottomHalf)
if (location != null) {
    myAccessibilityService.tap(location.x, location.y, "confirm_button")
}
```

### `findAll(templateName, region?, confidence?)`

Finds **all** occurrences of a template on screen. Uses a "paint over match" technique — after finding each match, it draws a black rectangle over it on the source Mat to prevent re-detection, then searches again until no more matches are found.

**Returns:** `ArrayList<Point>` — all match locations, sorted by ascending x then y coordinates.

### `waitVanish(templateName, timeout?, region?, suppressError?)`

Waits for a template image to disappear from the screen. Polls every 1 second.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `templateName` | `String` | — | Template to wait for |
| `timeout` | `Int` | `5` | Seconds before giving up |

**Returns:** `Boolean` — `true` if the image vanished within the timeout.

### `startTemplateMatchingTest(mapping)`

A diagnostic tool that tests all scale/confidence combinations for a set of template images. Useful for finding the right `customScale` for a new device.

**Input:** `MutableMap<String, MutableList<ScaleConfidenceResult>>` — template names mapped to empty result lists.
**Output:** The same map, populated with working scale/confidence pairs.

## Pixel Operations

### `pixelSearch(bitmap, red, blue, green, suppressError?)`

Scans every pixel in the bitmap for an exact RGB color match.

**Returns:** `Pair<Int, Int>` — the `(x, y)` coordinates of the first matching pixel, or `(-1, -1)` if not found.

### `checkColorAtCoordinates(x, y, rgb, tolerance?)`

Takes a fresh screenshot and checks if the pixel at `(x, y)` matches the expected `rgb` values within the given `tolerance` (0-255 per channel).

**Returns:** `Boolean`

## Bitmap Acquisition

### `getBitmaps(templateName, templatePath?)`

Takes a screenshot and loads the template image from assets. Returns both as a `Pair<Bitmap, Bitmap?>`.

### `getSourceBitmap()`

Takes a screenshot and returns it. Retries once if the first capture returns null.

### `getRegionBitmap(x, y, w, h)`

Captures only a specific region of the screen using `MediaProjectionService.captureArea()`, which is faster than capturing the full screen and cropping.

### `getTemplateBitmap(templateName, templatePath?)`

Loads only the template bitmap from assets (no screenshot). Useful for getting template dimensions.

### `getBitmapFromURL(url)`

Downloads an image from a URL and returns it as a Bitmap.

### `createSafeBitmap(sourceBitmap, x, y, width, height, context)`

Safely creates a cropped bitmap with automatic bounds clamping. Prevents `IllegalArgumentException` from out-of-bounds crop regions by clamping coordinates and dimensions to the source bitmap's bounds.

**Returns:** `Bitmap?` — the cropped bitmap, or `null` if the region is too small after clamping.

## Coordinate Translation

For handling different device resolutions, these methods translate coordinates from the baseline resolution (1080x2340) to the current device:

| Method | Description |
|---|---|
| `relWidth(oldX)` | Translate an X coordinate from baseline to current width |
| `relHeight(oldY)` | Translate a Y coordinate from baseline to current height |
| `relX(baseX, offset)` | Calculate `baseX + relWidth(offset)` |
| `relY(baseY, offset)` | Calculate `baseY + relHeight(offset)` |

## OCR (Text Recognition)

### `findText(cropRegion, grayscale?, thresh?, threshold?, thresholdMax?, scale?, sourceBitmap?, detectDigitsOnly?, debugName?)`

Performs OCR on a cropped region of the screen with image preprocessing.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `cropRegion` | `IntArray` | — | `(x, y, width, height)` of the area to OCR |
| `grayscale` | `Boolean` | `true` | Convert to grayscale before OCR |
| `thresh` | `Boolean` | `true` | Apply binary thresholding |
| `threshold` | `Double` | `130.0` | Threshold minimum value |
| `thresholdMax` | `Double` | `255.0` | Threshold maximum value |
| `scale` | `Double` | `1.0` | Scale factor for the processed image before OCR |
| `sourceBitmap` | `Bitmap?` | `null` | Use a pre-captured bitmap (or capture a new one) |
| `detectDigitsOnly` | `Boolean` | `false` | Use digit-only Tesseract configuration |
| `debugName` | `String` | `"ocr"` | Prefix for debug image files |

**Returns:** `String` — the detected text.

**OCR Pipeline:**
1. Crop the source bitmap to the specified region (minimum 32x32 for ML Kit).
2. Optionally convert to grayscale via OpenCV.
3. Optionally apply binary thresholding via OpenCV.
4. Optionally scale the result.
5. Try **Google ML Kit** first (async, with 5-second timeout).
6. If ML Kit fails or returns empty, fall back to **Tesseract**.

### Tesseract Setup

To use Tesseract, place your `.traineddata` file in the root of your app's `/assets/` folder. Call `initTesseract("eng.traineddata")` (or use `checkTesseractInitialization()`) before the first `findText()` call that might fall back to Tesseract.

Two Tesseract instances are maintained:
- `tessBaseAPI` — general text detection (PSM_SINGLE_BLOCK)
- `tessDigitsBaseAPI` — digits only, with a whitelist of `0123456789` (PSM_SINGLE_LINE)
