# BatteryOptimizationUtils

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.BatteryOptimizationUtils`

**Type:** Kotlin `object` (singleton)
**Source:** [`BatteryOptimizationUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/BatteryOptimizationUtils.kt)

---

## Overview

Runs can last hours with the app in the background. With battery optimization on, Android may defer work in Doze, restrict network access in App Standby, or kill long-running services, and any of these can end a run early. `BatteryOptimizationUtils` checks whether the app is exempt and asks the user to exempt it.

[[MediaProjectionService]] logs a warning every time it starts while the app is not exempt.

## Manifest

```xml
<uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />
```

Without it, `requestIgnoreBatteryOptimizations()` cannot open the system dialog.

## Methods

| Method | Returns | Description |
|---|---|---|
| `isIgnoringBatteryOptimizations(context)` | `Boolean` | `true` if the app is already exempt |
| `requestIgnoreBatteryOptimizations(context)` | - | Opens the system dialog that asks the user to exempt this app |
| `openBatteryOptimizationSettings(context)` | - | Opens the general list of apps and their battery settings. A fallback for devices where the direct dialog does not work. |
| `checkAndRequestBatteryOptimization(context)` | `Boolean` | Returns `true` if already exempt. Otherwise opens the request dialog and returns `false`. |

All intents are started with `FLAG_ACTIVITY_NEW_TASK`, so any context works.

## Usage

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    try {
        BatteryOptimizationUtils.checkAndRequestBatteryOptimization(this)
    } catch (e: ActivityNotFoundException) {
        // Some vendor builds do not handle the direct request. Show the full list instead.
        BatteryOptimizationUtils.openBatteryOptimizationSettings(this)
    }
}
```

> [!NOTE]
> Several manufacturers (Xiaomi, Huawei, Samsung and others) add their own background limits on top of Android's. An exemption here does not cover those. Point users to [dontkillmyapp.com](https://dontkillmyapp.com/) for device-specific steps.
