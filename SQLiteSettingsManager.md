# SQLiteSettingsManager

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.SQLiteSettingsManager`

**Type:** `class SQLiteSettingsManager(context: Context) : SQLiteOpenHelper`
**Source:** [`SQLiteSettingsManager.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/SQLiteSettingsManager.kt)

---

## Overview

`SQLiteSettingsManager` reads settings from a SQLite database that the app's frontend (typically React Native with `expo-sqlite`) writes. It is **read-only** from the library's point of view: there are no setter methods. The frontend owns the data, and the Kotlin side reads it at the start of a run.

> [!TIP]
> Use [[SettingsHelper]] in application code. It wraps this class, catches every exception, and returns defaults.

## Database Location

```
<filesDir>/SQLite/settings.db
```

This is the path `expo-sqlite` uses for `SQLite.openDatabaseAsync("settings.db")`, so both sides open the same file without any extra configuration. The `SQLite/` directory is created if it does not exist.

## Schema

```sql
CREATE TABLE IF NOT EXISTS settings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    category TEXT NOT NULL,
    `key` TEXT NOT NULL,
    value TEXT NOT NULL,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(category, `key`)
);
CREATE INDEX IF NOT EXISTS idx_settings_category_key ON settings(category, `key`);
```

Every value is stored as text. Store booleans as `true` / `false`, numbers as their decimal text, and string arrays as JSON (`["a","b"]`).

`onCreate()` uses `CREATE TABLE IF NOT EXISTS`, so a table the frontend already created is left untouched. Whichever side creates the table first, it must have the columns above.

## Writing From the Frontend

```ts
import * as SQLite from "expo-sqlite"

const db = await SQLite.openDatabaseAsync("settings.db")
await db.execAsync(`
    CREATE TABLE IF NOT EXISTS settings (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        category TEXT NOT NULL,
        key TEXT NOT NULL,
        value TEXT NOT NULL,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        UNIQUE(category, key)
    )
`)

const serialize = (value: unknown) => (typeof value === "string" ? value : JSON.stringify(value))
await db.runAsync("INSERT OR REPLACE INTO settings (category, key, value) VALUES (?, ?, ?)", ["debug", "enableDebugMode", serialize(true)])
```

Write settings before the user taps start. The library reads most of its settings once per run.

## Methods

| Method | Returns | On a missing row or bad value |
|---|---|---|
| `loadSetting(category, key)` | `String?` | Returns `null` and logs an error |
| `getBooleanSetting(category, key)` | `Boolean` | Throws `RuntimeException` if missing. Any text other than `true` reads as `false`. |
| `getIntSetting(category, key)` | `Int` | Throws `RuntimeException` |
| `getDoubleSetting(category, key)` | `Double` | Throws `RuntimeException` |
| `getStringSetting(category, key)` | `String` | Throws `RuntimeException` |
| `getStringArraySetting(category, key)` | `List<String>` | Throws `RuntimeException` |
| `isAvailable()` | `Boolean` | `true` if the database opens and is writable. Closes the connection it opened. |
| `getInstance(context)` (companion) | `SQLiteSettingsManager` | Thread-safe singleton on the application context. [[SettingsHelper]] does not use it. |

For queries the helpers do not cover, use `readableDatabase` / `writableDatabase` inherited from `SQLiteOpenHelper`.

## Versioning

`DATABASE_VERSION` is `1`. `onUpgrade()` drops and recreates the `settings` table, so **raising the version deletes every stored setting**. Add a real migration in `onUpgrade()` before you ever change the version.

> [!WARNING]
> The version is stored in the database's `PRAGMA user_version`, which the frontend shares. If the frontend sets `user_version` above 1 (a common migration pattern in `expo-sqlite` apps), `SQLiteOpenHelper` treats it as a downgrade and its default `onDowngrade()` throws. `loadSetting()` catches that and returns `null`, so **every setting silently falls back to its default**. Keep `user_version` at 0 or 1 on the frontend, or override `onDowngrade()` here.
