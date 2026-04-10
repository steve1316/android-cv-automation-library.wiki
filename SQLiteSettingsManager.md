# SQLiteSettingsManager

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.SQLiteSettingsManager`

**Type:** Class extending `SQLiteOpenHelper`
**Source:** [`SQLiteSettingsManager.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/SQLiteSettingsManager.kt)

---

## Overview

`SQLiteSettingsManager` provides direct SQLite database access for reading and writing settings. It is designed to share a database with a React Native (or other JS-based) frontend.

> [!TIP]
> In most cases, use [[SettingsHelper]] instead — it wraps this class with error handling and default values.

## Database Schema

**Database file:** `<internal-files-dir>/SQLite/settings.db`

### `settings` Table

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY AUTOINCREMENT | Auto-incrementing row ID |
| `category` | TEXT | NOT NULL | Settings category (e.g., "discord", "debug") |
| `key` | TEXT | NOT NULL | Setting key within the category |
| `value` | TEXT | NOT NULL | Setting value (stored as text, parsed on read) |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Last update timestamp |

**Unique constraint:** `(category, key)` — each setting is uniquely identified by its category and key.

**Index:** `idx_settings_category_key` on `(category, key)` for fast lookups.

## Methods

### `loadSetting(category, key)`

Core read method. Returns `String?` — the raw value, or `null` if not found.

### Type-Safe Getters

| Method | Return Type | On Failure |
|---|---|---|
| `getBooleanSetting(category, key)` | `Boolean` | Throws `RuntimeException` |
| `getIntSetting(category, key)` | `Int` | Throws `RuntimeException` |
| `getDoubleSetting(category, key)` | `Double` | Throws `RuntimeException` |
| `getStringSetting(category, key)` | `String` | Throws `RuntimeException` |
| `getStringArraySetting(category, key)` | `List<String>` | Throws `RuntimeException` |

> [!WARNING]
> Unlike [[SettingsHelper]], these methods **throw exceptions** on missing/invalid settings. Use `SettingsHelper` for safe access with defaults.

### `isAvailable()`

Returns `true` if the database file exists and is open and writable.

### `getInstance(context)`

Thread-safe singleton factory method.

## Migration Strategy

> [!CAUTION]
> Currently uses a **destructive migration** — when `DATABASE_VERSION` is incremented, the existing table is dropped and recreated. All settings are lost on version upgrade. Consider implementing incremental migrations for production apps.


The JS frontend can write to the same database using a SQLite plugin:

```javascript
const db = SQLite.openDatabase({
    name: 'settings.db',
    location: 'default'
});

db.transaction(tx => {
    tx.executeSql(
        'INSERT OR REPLACE INTO settings (category, key, value) VALUES (?, ?, ?)',
        ['automation', 'maxRetries', '5']
    );
});
```

