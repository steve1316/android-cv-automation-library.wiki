# TextUtils

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.TextUtils`

**Type:** Kotlin `object` (singleton)
**Source:** [`TextUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/TextUtils.kt)

---

## Overview

OCR output is rarely perfect: `l` reads as `1`, `O` as `0`, letters go missing. `TextUtils` uses [Jaro-Winkler similarity](https://en.wikipedia.org/wiki/Jaro%E2%80%93Winkler_distance) (from the `string-similarity` library) to match noisy text against known strings. Scores go from 0.0 (nothing in common) to 1.0 (identical), and strings that share a prefix score higher.

## `matchStringInList(query, choices, threshold?)`

Finds the entry in `choices` that is most similar to `query`. This is the one you want most of the time, for example to map OCR output to a known item name.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | `String` | - | The noisy text, e.g. OCR output |
| `choices` | `List<String>` | - | Known valid strings |
| `threshold` | `Double` | `0.8` | Minimum score to accept |

**Returns:** `String?` - `query` itself if it is in `choices`, otherwise the best-scoring choice if its score is at least `threshold`, otherwise `null`.

```kotlin
val ocrResult = "Atack"
val match = TextUtils.matchStringInList(ocrResult, listOf("Attack", "Defend", "Heal", "Flee"))
// match == "Attack"
```

## `findMostSimilarSubstring(query, source, threshold?)`

Finds the part of `query` that best matches `source`, for example the item name inside a longer OCR line.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | `String` | - | The longer text to search through |
| `source` | `String` | - | The text you are looking for |
| `threshold` | `Double` | `0.8` | Minimum score to accept |

**Returns:** `String?` - a substring of `query`, or `null` if no substring reaches `threshold`.

How it works:

1. If `query` occurs inside `source`, `query` is returned immediately.
2. Otherwise every substring of `query` whose length is within 2 characters of `source`'s length is scored against `source`.
3. The highest-scoring substring at or above `threshold` is returned.

```kotlin
val line = "Reward: Gold Coln x3"
val found = TextUtils.findMostSimilarSubstring(line, "Gold Coin")
// found != null, so the line mentions something very close to "Gold Coin".
```

> [!NOTE]
> - Treat the result as "is it in there?", not as an exact cut-out. Jaro-Winkler rewards a shared prefix, so a slightly shorter substring can beat the full word. In the example above, a shorter cut such as `"Gold Co"` can win over `"Gold Coln"`.
> - Step 2 checks every substring, so the cost grows with the square of `query`'s length. That is fine for an OCR line, but avoid it on long paragraphs inside tight loops.

## Choosing a Threshold

| Threshold | Use case |
|---|---|
| 0.9 to 1.0 | Strict, only near-perfect matches |
| 0.8 (default) | Good balance for OCR correction |
| 0.6 to 0.7 | Loose. Use only when the choices are very different from each other. |
| Below 0.6 | Not recommended. Unrelated strings start to match. |

Short strings score high easily, so for one- or two-character choices prefer an exact comparison.
