# SettingsHelper

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.SettingsHelper`

**Type:** Kotlin `object` (singleton)
**Source:** [`SettingsHelper.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/SettingsHelper.kt)

---

## Overview

`SettingsHelper` is a convenience singleton providing type-safe, centralized access to settings stored in the SQLite database via [[SQLiteSettingsManager]]. It wraps every database call in a try/catch, returning a default value on failure.

> [!NOTE]
> `SettingsHelper` is initialized automatically by `BotService.onCreate()`. If not initialized, all getters return their default values — your app will never crash due to a missing setting.

## Initialization

```kotlin
SettingsHelper.initialize(myContext)
```

## Type-Safe Getters

All getters follow the pattern: `(category, key, defaultValue) -> value`

| Method | Return Type | Default |
|---|---|---|
| `getBooleanSetting(category, key, defaultValue?)` | `Boolean` | `false` |
| `getIntSetting(category, key, defaultValue?)` | `Int` | `0` |
| `getFloatSetting(category, key, defaultValue?)` | `Float` | `0.0f` |
| `getDoubleSetting(category, key, defaultValue?)` | `Double` | `0.0` |
| `getStringSetting(category, key, defaultValue?)` | `String` | `""` |
| `getStringArraySetting(category, key, defaultValue?)` | `List<String>` | `emptyList()` |

### `isAvailable()`

Returns `true` if the database is initialized, open, and writable.

## Settings Used by the Library

> [!IMPORTANT]
> The library reads these settings internally. Make sure they exist in your database if you want to use the corresponding features.

| Category | Key | Type | Default | Used By |
|---|---|---|---|---|
| `discord` | `enableDiscordNotifications` | Boolean | `false` | [[BotService]] |
| `discord` | `discordToken` | String | `""` | [[DiscordUtils]] |
| `discord` | `discordUserID` | String | `""` | [[DiscordUtils]] |
| `debug` | `enableDebugMode` | Boolean | `false` | [[BotService]], [[MessageLog]] |
| `debug` | `enableScreenRecording` | Boolean | `false` | [[SharedData]] |
| `debug` | `recordingBitRate` | Int | `6` | [[SharedData]] |
| `debug` | `recordingFrameRate` | Int | `30` | [[SharedData]] |
| `debug` | `recordingResolutionScale` | Float | `1.0` | [[SharedData]] |
| `misc` | `overlayButtonSizeDP` | Float | 40/50 | [[SharedData]] |
| `misc` | `overlayDismissButtonSizeDP` | Float | 50/72 | [[SharedData]] |

## Usage Example

```kotlin
val maxRetries = SettingsHelper.getIntSetting("automation", "maxRetries", 3)
val targetName = SettingsHelper.getStringSetting("automation", "targetName", "default")
val enabledItems = SettingsHelper.getStringArraySetting("automation", "enabledItems", emptyList())
```
