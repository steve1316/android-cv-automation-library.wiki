# Getting Started

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

This page takes you from an empty Android app to a bot that finds an image on screen and taps it. It covers every piece the host app has to provide, because the library ships its services as classes but does **not** declare them in its own manifest.

> [!TIP]
> [Uma Android Automation](https://github.com/steve1316/uma-android-automation) is a complete production app built on this library. When something here is unclear, its `android/app/src/main/AndroidManifest.xml`, `MainActivity.kt` and `StartModule.kt` show a working integration.

## 1. Requirements

| Requirement | Value | Notes |
|---|---|---|
| `minSdk` | 24 (Android 7.0) | Some features are API-gated. For example, the notification Stop button only exists on API 26+. |
| `compileSdk` | 36 | The library compiles against API 36 and pulls in AndroidX libraries that expect a matching `compileSdk`. |
| Java toolchain | 17 | |
| Kotlin | 2.2.x | The library is built with Kotlin 2.2.0. |

## 2. Add the Dependency

Add JitPack to your repositories (it also hosts the OpenCV SDK fork the library depends on):

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://www.jitpack.io") }
    }
}
```

Then add the library to your app module:

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.github.steve1316:android-cv-automation-library:<tag>")
}
```

Replace `<tag>` with a release tag such as `2.8.2` or a commit hash. Every dependency below is exposed with `api`, so your app can use these libraries directly without declaring them again:

| Library | Version | Used for |
|---|---|---|
| OpenCV Android SDK (`com.github.steve1316:opencv-android-sdk`) | 4.12.0 | Template matching, image processing |
| Google ML Kit Text Recognition | 16.0.1 | Primary OCR engine |
| Tesseract4Android | 4.9.0 | Fallback OCR engine |
| EventBus | 3.3.1 | Library-to-app communication |
| Kord | 0.17.0 | Discord DMs |
| Twitter4J | 4.1.2 | Twitter API v1.1 |
| Klaxon | 5.6 | JSON parsing |
| string-similarity | 1.0.0 | Jaro-Winkler matching in [[TextUtils]] |
| AppUpdater (javiersantos) | 2.7 | Legacy update prompt. Not related to the library's own [[AppUpdater]] class. |
| AndroidX core-ktx / preference-ktx / documentfile | 1.17.0 / 1.2.1 / 1.1.0 | |

> [!NOTE]
> To test unreleased library changes in your app before they reach JitPack, see [Local SNAPSHOT testing](Contributing#local-snapshot-testing).

## 3. Declare the Manifest Entries

The library's own manifest only removes ML Kit's auto-init provider and declares the two updater receivers. **Everything else must be declared in your app's `AndroidManifest.xml`.**

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Required -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <!-- Required only if your targetSdk is 34 or higher (see the note below) -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION" />

    <!-- Optional, depending on the features you use -->
    <uses-permission android:name="android.permission.INTERNET" />                              <!-- Discord, Twitter, AppUpdater, getBitmapFromURL() -->
    <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />  <!-- BatteryOptimizationUtils -->
    <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />             <!-- AppUpdater in-app install -->

    <application ...>

        <!-- Dispatches gestures. The user must enable it in Settings > Accessibility. -->
        <service
            android:name="com.steve1316.automation_library.utils.MyAccessibilityService"
            android:exported="false"
            android:label="@string/accessibility_service_label"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/accessibility_service_config" />
        </service>

        <!-- Captures the screen. Must be a mediaProjection foreground service. -->
        <service
            android:name="com.steve1316.automation_library.utils.MediaProjectionService"
            android:foregroundServiceType="mediaProjection" />

        <!-- Runs the bot and owns the floating button. Started by MediaProjectionService. -->
        <service android:name="com.steve1316.automation_library.utils.BotService" />

        <!-- Handles the Stop button in the status notification. -->
        <receiver
            android:name="com.steve1316.automation_library.utils.StopServiceReceiver"
            android:exported="false" />
    </application>
</manifest>
```

> [!WARNING]
> The library is used in production with `targetSdk` 30. On Android 14, apps targeting 34+ must register a `MediaProjection` callback **before** creating the virtual display, and [[MediaProjectionService]] currently registers it afterwards. Treat `targetSdk` 34+ as unsupported until that is changed.

`@xml/accessibility_service_config` comes from the library. It enables `canPerformGestures` and `canRetrieveWindowContent`, which the gesture and paste features need. You can override it by adding a file with the same name to your app's `res/xml/`.

## 4. Provide Resources and Assets

### Strings the library reads

Android merges resources so that your app's values win over the library's. Override these in your `res/values/strings.xml`:

| Resource | Library default | Where it appears |
|---|---|---|
| `accessibility_service_label` | **None. Your app must define it.** | The service's name in Settings > Accessibility. Referenced by the manifest snippet above. |
| `app_name` | `Automation Library` | Toasts from the services, notification channel name |
| `accessibility_service_description` | Generic description | The description in Settings > Accessibility |
| `accessibility_service_action` | `Stop` | The notification's action button label |

The notification's small icon is the drawable `ic_baseline_control_camera_24`. Add a drawable with the same name to your app to replace it. The update dialog's colors can be restyled the same way (see [AppUpdater theming](AppUpdater#theming)).

### Assets

| What | Where in `src/main/assets/` | Used by |
|---|---|---|
| Template images | `<SharedData.templateSubfolderPathName>/<name>.<SharedData.templateImageExt>`, e.g. `images/home_button.png` | [[ImageUtils]], tap randomization in [[MyAccessibilityService]] |
| Tesseract data | `eng.traineddata` at the assets root | [[ImageUtils]] OCR fallback |

Template images should be cropped from screenshots taken on the baseline device (1080x2340, 450 DPI). Other resolutions are handled by scaling at match time. See [device resolution handling](ImageUtils#device-resolution-handling).

## 5. Initialize at App Start

Do this once, typically in your launcher `Activity.onCreate()`:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    // Load OpenCV's native library. ImageUtils cannot convert Bitmaps to Mats without it.
    OpenCVLoader.initDebug()

    // Stop the bot automatically when the screen turns off.
    ScreenStateReceiver.register(applicationContext)

    // Optional: where the floating button should be placed, in baseline 1080x2340 coordinates.
    SharedData.guidanceRegions = arrayOf(intArrayOf(520, 0, 280, 110))

    // Optional: ask to be exempt from battery optimization so long runs are not killed.
    BatteryOptimizationUtils.checkAndRequestBatteryOptimization(this)
}

override fun onDestroy() {
    ScreenStateReceiver.unregister(applicationContext)
    super.onDestroy()
}
```

> [!IMPORTANT]
> `SharedData.guidanceRegions` is read once when the floating button is created, which happens when [[BotService]] starts. Set it **before** you start [[MediaProjectionService]].

## 6. Get the User's Permissions

Check these before starting, and send the user to the right settings screen if one is missing. Starting without them crashes or silently does nothing.

| Permission | How to check | How to request |
|---|---|---|
| Draw over other apps | `Settings.canDrawOverlays(context)` | `Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:$packageName"))` |
| Accessibility service | `MyAccessibilityService.checkStatus(context)` | `Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS)`. The user has to turn it on by hand. |
| Notifications (Android 13+, targetSdk 33+) | `ContextCompat.checkSelfPermission(context, POST_NOTIFICATIONS)` | Runtime permission request |
| Screen capture | Asked every time | `MediaProjectionService.getScreenCaptureIntent(context)` (step 7) |

Without the overlay permission, `BotService.onCreate()` fails when it adds the floating button window.

## 7. Start the Services

Starting is a two-step handshake: ask Android for screen capture consent, then hand the result to [[MediaProjectionService]]. That service shows the notification, creates the virtual display, and starts [[BotService]], which shows the floating button.

```kotlin
private const val REQUEST_SCREEN_CAPTURE = 100

fun start(activity: Activity) {
    // Register the entry point first so it receives the StartEvent.
    if (!EventBus.getDefault().isRegistered(entryPoint)) EventBus.getDefault().register(entryPoint)

    // On Android 14+ this asks for full-screen capture instead of single-app capture.
    activity.startActivityForResult(MediaProjectionService.getScreenCaptureIntent(activity), REQUEST_SCREEN_CAPTURE)
}

override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    if (requestCode == REQUEST_SCREEN_CAPTURE && resultCode == Activity.RESULT_OK && data != null) {
        startService(MediaProjectionService.getStartIntent(this, resultCode, data))
    }
}
```

The floating button now appears. Nothing runs until the user taps it.

## 8. Write the Entry Point

When the user taps the floating button, [[BotService]] starts a new thread and posts `StartEvent("Entry Point ON")` from it. Your subscriber is your bot's `main()`.

```kotlin
class EntryPoint(private val context: Context) {
    private val tag = "MyBot"

    @Subscribe
    fun onStartEvent(event: StartEvent) {
        if (event.message != "Entry Point ON") return

        try {
            MyBot(context).run()
        } catch (e: InterruptedException) {
            MessageLog.i(tag, "Run was stopped.")
        } catch (e: Exception) {
            // EventBus swallows exceptions thrown by subscribers. Post it so BotService can report it.
            EventBus.getDefault().post(ExceptionEvent(e))
        }
    }

    @Subscribe
    fun onJSEvent(event: JSEvent) {
        // Forward log lines and status changes to your UI. Skip internal ones.
        if (!event.isInternal) Log.d(tag, "${event.eventName}: ${event.message}")
    }
}
```

> [!WARNING]
> Three rules for `onStartEvent()`, all explained on [[EventBus Events]]:
> 1. **Run synchronously.** Use the default `ThreadMode.POSTING`. When your method returns, [[BotService]] immediately cleans up and marks the run as finished. `ThreadMode.ASYNC` or `MAIN`, or starting your own thread without joining it, ends the run at once.
> 2. **Do not use `sticky = true`.** `StartEvent` is posted sticky, so a sticky subscriber that registers again later receives the old event right away and starts a run nobody asked for.
> 3. **Catch your own exceptions** and post `ExceptionEvent`. EventBus catches anything thrown by a subscriber, so it never reaches [[BotService]].

A minimal bot using [[ImageUtils]] and [[MyAccessibilityService]]:

```kotlin
class MyImageUtils(context: Context) : ImageUtils(context) {
    init {
        SharedData.templateSubfolderPathName = "images"
        initTesseract("eng.traineddata")
        debugMode = SettingsHelper.getBooleanSetting("debug", "enableDebugMode", false)
    }
}

class MyBot(context: Context) {
    private val tag = "MyBot"
    private val imageUtils = MyImageUtils(context)
    private val gestures = MyAccessibilityService.getInstance()

    fun run() {
        MessageLog.i(tag, "Looking for the home button...")
        repeat(10) {
            // Throws InterruptedException as soon as the user stops the bot.
            MyAccessibilityService.checkInterruption()

            val (location, _) = imageUtils.findImage("home_button", tries = 3)
            if (location != null) {
                gestures.tap(location.x, location.y, "home_button")
                MessageLog.i(tag, "Tapped the home button.")
                return
            }
        }
        MessageLog.w(tag, "Gave up looking for the home button.")
    }
}
```

> [!IMPORTANT]
> Create [[ImageUtils]] and call `MyAccessibilityService.getInstance()` **inside** the run, not when your app starts. `ImageUtils` copies the display size from [[SharedData]] when it is constructed, and `getInstance()` throws unless a run is in progress.

## 9. Stopping

A run ends in any of these ways. All of them go through [[BotService]]'s cleanup, which saves the log. The notification is updated, or removed when the services stop.

| Trigger | What happens |
|---|---|
| Your entry point returns | Normal completion. |
| User taps the floating button again | The bot thread is interrupted. |
| Screen turns off | [[ScreenStateReceiver]] disables gestures and interrupts the bot thread. |
| User drags the button onto the X target | The run is interrupted and every service is shut down. |
| Notification Stop button | [[StopServiceReceiver]] stops [[MediaProjectionService]], which releases the projection and stops [[BotService]]. The run is interrupted and every service shuts down. |
| Your app sends `MediaProjectionService.getStopIntent(context)` | MediaProjection stops, which stops [[BotService]]. The run is interrupted and every service shuts down. |

To stop everything from your own UI, send the STOP intent. It also ends a run in progress:

```kotlin
EventBus.getDefault().unregister(entryPoint)
startService(MediaProjectionService.getStopIntent(this))
```

> [!NOTE]
> Before v2.8.2, stopping the services did not end a run in progress. On older versions, call `MyAccessibilityService.disableGestures()` and then `BotService.interruptBotThread()` before sending the STOP intent.

Your bot code must cooperate with interruption. [[ImageUtils]] matching throws `InterruptedException` once the run is stopped, and [[MyAccessibilityService]] gestures throw it when the thread is interrupted. After the screen turns off, though, gestures are disabled first and just return `false`. Call `MyAccessibilityService.checkInterruption()` in your loops, and let `InterruptedException` propagate rather than swallowing it.

## 10. Optional Features

| Feature | Page |
|---|---|
| Settings shared with a React Native frontend | [[SettingsHelper]], [[SQLiteSettingsManager]] |
| Settings from a JSON file | [[JSONParser]] |
| Saving logs and recordings to a folder the user picks | [[UserStorageManager]] |
| Screen recording of each run | [[ScreenRecorder]] |
| Discord notifications | [[DiscordUtils]] |
| In-app updates from GitHub releases | [[AppUpdater]] |

## Next Steps

- Read [[Architecture]] to understand the threads and lifecycles you are now part of.
- Keep [[Troubleshooting]] handy for the first run on a real device.
