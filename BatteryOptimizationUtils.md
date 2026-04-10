# BatteryOptimizationUtils

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.BatteryOptimizationUtils`

**Type:** Kotlin `object` (singleton)
**Source:** [`BatteryOptimizationUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/BatteryOptimizationUtils.kt)

---

## Overview

`BatteryOptimizationUtils` manages Android's battery optimization settings to ensure the automation bot can run reliably in the background.

> [!WARNING]
> When battery optimization is **enabled** for your app, Android may pause background work (Doze), restrict network access (App Standby), or kill long-running services. All of these would interrupt a running bot.

## Methods

### `isIgnoringBatteryOptimizations(context)`

Returns `true` if the app is exempt from battery optimization (good), `false` if active (may cause issues).

### `requestIgnoreBatteryOptimizations(context)`

Opens the system dialog to exempt this app from battery optimization.

> [!IMPORTANT]
> Requires the `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` permission in your `AndroidManifest.xml`:
> ```xml
> <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />
> ```

### `openBatteryOptimizationSettings(context)`

Opens the general battery optimization settings page (lists all apps). Fallback for devices where the direct request doesn't work.

### `checkAndRequestBatteryOptimization(context)`

Convenience method: checks if already exempt, if not opens the request dialog.

**Returns:** `Boolean` — `true` if already exempt, `false` if a request was made.

## Usage in Your Activity

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (!BatteryOptimizationUtils.checkAndRequestBatteryOptimization(this)) {
            Log.i(TAG, "Requested battery optimization exemption.")
        }
    }
}
```

## Library Integration

> [!NOTE]
> [[MediaProjectionService]] automatically checks the battery optimization status on startup and logs a warning if the app is not exempt.
