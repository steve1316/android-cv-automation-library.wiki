# SettingsHelper

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.SettingsHelper`

**Type:** Kotlin `object` (singleton)
**Source:** [`SettingsHelper.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/SettingsHelper.kt)

---

## Overview

`SettingsHelper` is the safe way to read settings from the shared SQLite database (see [[SQLiteSettingsManager]]). Every getter takes a default and returns it when the database, the row, or the parse fails, so a missing setting never crashes a run.

The library reads all of its configurable settings through this object. Only the overlay button position and the storage folder are kept elsewhere, in their own `SharedPreferences`. If your app never creates the database, every library setting simply uses its default.

## Initialization

```kotlin
SettingsHelper.initialize(context)
```

[[BotService]] calls this in `onCreate()`. Call it yourself if you need settings before the services start, for example in your activity. Every call creates a **new** [[SQLiteSettingsManager]] and replaces the previous one. Use `isAvailable()` to avoid re-initializing:

```kotlin
if (!SettingsHelper.isAvailable()) SettingsHelper.initialize(context)
```

Before `initialize()` has been called, every getter returns its default.

## Getters

All getters have the shape `(category: String, key: String, defaultValue) -> value`.

| Method | Return type | Default `defaultValue` | Parsing of the stored text |
|---|---|---|---|
| `getBooleanSetting` | `Boolean` | `false` | `"true"` (any case) is `true`, anything else `false` |
| `getIntSetting` | `Int` | `0` | `String.toInt()` |
| `getFloatSetting` | `Float` | `0.0f` | Parsed as `Double`, then converted |
| `getDoubleSetting` | `Double` | `0.0` | `String.toDouble()` |
| `getStringSetting` | `String` | `""` | Raw value |
| `getStringArraySetting` | `List<String>` | `emptyList()` | A JSON array such as `["a","b"]` |

When a getter falls back to the default it logs `Setting not found: <category>.<key>. Using default: <value>` at error level. Seeing these lines in Logcat for settings you never defined is normal.

### `isAvailable()`

Returns `true` if `initialize()` has been called and the database can be opened for writing.

## Settings the Library Reads

| Category | Key | Type | Default | Read by |
|---|---|---|---|---|
| `debug` | `enableDebugMode` | Boolean | `false` | [[BotService]] -> `MessageLog.debugMode` |
| `debug` | `enableScreenRecording` | Boolean | `false` | [[SharedData]] / [[BotService]] |
| `debug` | `recordingBitRate` | Int | `6` (Mbps) | [[SharedData]] |
| `debug` | `recordingFrameRate` | Int | `30` | [[SharedData]] |
| `debug` | `recordingResolutionScale` | Float | `1.0` | [[SharedData]] |
| `discord` | `enableDiscordNotifications` | Boolean | `false` | [[BotService]] |
| `discord` | `discordToken` | String | `""` | [[DiscordUtils]] |
| `discord` | `discordUserID` | String | `""` | [[DiscordUtils]] |
| `misc` | `overlayButtonSizeDP` | Float | 40 or 50 by DPI | [[SharedData]] |
| `misc` | `overlayDismissButtonSizeDP` | Float | 50 or 72 by DPI | [[SharedData]] |

Your own settings can use any category and key.

## Example

```kotlin
val maxRetries = SettingsHelper.getIntSetting("automation", "maxRetries", 3)
val targetName = SettingsHelper.getStringSetting("automation", "targetName", "default")
val enabledItems = SettingsHelper.getStringArraySetting("automation", "enabledItems")
```

Each call runs a database query, so read a setting once into a local value instead of inside a tight loop.
