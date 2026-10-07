# JSONParser

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.JSONParser`

**Type:** `open class JSONParser`, designed to be subclassed
**Source:** [`JSONParser.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/JSONParser.kt)

---

## Overview

`JSONParser` is a small base class for apps that keep their settings in a `settings.json` file instead of a SQLite database. You subclass it, override `initializeSettings()` to copy the values you need wherever you want them (usually `SharedPreferences`), and call it from your own code.

The library never calls `JSONParser` itself. Its own settings are always read through [[SettingsHelper]], so choosing JSON for your settings does not configure library features such as debug mode or recording. Use the SQLite route for those, or set the corresponding properties yourself.

> [!TIP]
> For a React Native or other JS frontend, [[SettingsHelper]] and [[SQLiteSettingsManager]] are usually the better fit.

## File Location

```
context.getExternalFilesDir(null)/settings.json
= /storage/emulated/0/Android/data/<your.package>/files/settings.json
```

## Methods

### `initializeSettings(myContext)`

`open`. The base implementation reads and parses the file, gets the default `SharedPreferences`, and then only logs a message saying it must be overridden. It throws `FileNotFoundException` if the file does not exist, so do not call `super.initializeSettings()` from your override.

```kotlin
class MySettings : JSONParser() {
    override fun initializeSettings(myContext: Context) {
        val file = File(myContext.getExternalFilesDir(null), "settings.json")
        if (!file.exists()) return

        val json = JSONObject(file.readText())
        PreferenceManager.getDefaultSharedPreferences(myContext).edit {
            putString("username", json.getString("username"))
            putInt("retryCount", json.getInt("retryCount"))
            putBoolean("debugMode", json.getBoolean("debugMode"))
            putStringSet("targets", toStringArrayList(json.getJSONArray("targets")).toSet())
        }
    }
}
```

### `toStringArrayList(jsonArray)`

Converts a `JSONArray` to `ArrayList<String>`. Every element must already be a JSON string. Numbers or nested objects throw `ClassCastException`.

### `toIntArrayList(jsonArray)`

Converts a `JSONArray` to `ArrayList<Int>`. Every element must be a whole number that fits in an `Int`. Decimals or very large numbers throw `ClassCastException`.

## JSONParser vs. SettingsHelper

| | JSONParser | SettingsHelper / SQLiteSettingsManager |
|---|---|---|
| Storage | `settings.json` in external files | `files/SQLite/settings.db` |
| Who writes it | Anything that can write the file | The frontend, through SQLite |
| Read by the library | No | Yes, for all library settings |
| Typical frontend | Native Kotlin UI, or files pushed by hand | React Native with `expo-sqlite` |

Both can be used in the same app.
