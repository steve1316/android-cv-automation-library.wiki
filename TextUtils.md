# TextUtils

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.TextUtils`

**Type:** Kotlin `object` (singleton)
**Source:** [`TextUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/TextUtils.kt)

---

## Overview

`TextUtils` provides fuzzy string matching using the [Jaro-Winkler similarity](https://en.wikipedia.org/wiki/Jaro%E2%80%93Winkler_distance) algorithm. Scores range from 0.0 (completely different) to 1.0 (identical), with a bias toward strings sharing a common prefix.

> [!TIP]
> This is especially useful for matching OCR output, which often contains small errors (e.g., "l" vs "1", "O" vs "0").

## Methods

### `findMostSimilarSubstring(query, source, threshold?)`

Searches for the substring within `query` that is most similar to `source`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | `String` | — | The string to search within |
| `source` | `String` | — | The target string to match against |
| `threshold` | `Double` | `0.8` | Minimum similarity score (0.0–1.0) |

**Returns:** `String?` — the best matching substring, or `null` if nothing meets the threshold.

**Algorithm:**
1. Checks for exact substring match first (fast path).
2. Generates all substrings of `query` within ±2 characters of `source` length.
3. Returns the substring with the highest Jaro-Winkler score above threshold.

### `matchStringInList(query, choices, threshold?)`

Finds the string in `choices` most similar to `query`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | `String` | — | The string to match |
| `choices` | `List<String>` | — | Candidate strings |
| `threshold` | `Double` | `0.8` | Minimum similarity score |

**Returns:** `String?` — the best match, or `null` if nothing meets the threshold.


```kotlin
val ocrResult = "Atack"  // OCR misread "Attack"
val validActions = listOf("Attack", "Defend", "Heal", "Flee")

val match = TextUtils.matchStringInList(ocrResult, validActions)
// match = "Attack" (high Jaro-Winkler similarity)
```


## Threshold Guidelines

| Threshold | Use Case |
|---|---|
| `0.9–1.0` | Very strict — only near-perfect matches |
| `0.8` (default) | Good balance for OCR correction |
| `0.6–0.7` | Loose matching — allows more variation |
| `< 0.6` | Not recommended — high false positive rate |
