# JSONParser

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.JSONParser`

**Type:** Open class (designed to be subclassed)
**Source:** [`JSONParser.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/JSONParser.kt)

---

## Overview

`JSONParser` provides a base class for loading settings from a `settings.json` file stored in the app's external files directory. It is `open` — you subclass it and override `initializeSettings()` to parse your app-specific settings.

> [!TIP]
> For SQLite-based settings (e.g., when using a React Native frontend), see [[SQLiteSettingsManager]] and [[SettingsHelper]] instead.

## Methods

### `initializeSettings(myContext)`

**Open method — must be overridden in your subclass.**


```kotlin
class MySettingsParser : JSONParser() {
    override fun initializeSettings(myContext: Context) {
        val jString = File(myContext.getExternalFilesDir(null), "settings.json")
            .bufferedReader().use { it.readText() }
        val jObj = JSONObject(jString)

        val sharedPreferences = PreferenceManager.getDefaultSharedPreferences(myContext)
        sharedPreferences.edit().apply {
            putString("username", jObj.getString("username"))
            putInt("retryCount", jObj.getInt("retryCount"))
            putBoolean("debugMode", jObj.getBoolean("debugMode"))
            apply()
        }
    }
}
```


### `toStringArrayList(jsonArray)`

Converts a `JSONArray` to an `ArrayList<String>`.

### `toIntArrayList(jsonArray)`

Converts a `JSONArray` to an `ArrayList<Int>`.

## File Location

The `settings.json` file should be at:
```
/storage/emulated/0/Android/data/<your.package.name>/files/settings.json
```

This directory is accessible via `context.getExternalFilesDir(null)`.

## JSONParser vs. SettingsHelper

| Approach | Use When |
|---|---|
| **JSONParser** | Native Android UI (Kotlin/Java) with JSON file settings |
| **SettingsHelper / SQLiteSettingsManager** | React Native (or other JS) frontend writing to a shared SQLite database |

Both approaches can coexist — some apps use SQLite for main settings and JSON for auxiliary configuration.
