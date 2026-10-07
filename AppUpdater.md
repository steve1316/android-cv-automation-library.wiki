# AppUpdater

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.AppUpdater` and its helpers

**Source:**
- [`AppUpdater.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/AppUpdater.kt) - checks GitHub and decides
- [`AppUpdateDialog.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/AppUpdateDialog.kt) - the dialog and its states
- [`AppUpdateInstaller.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/AppUpdateInstaller.kt) - download and `PackageInstaller` session
- [`InstallResultReceiver.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/InstallResultReceiver.kt) - install status callback
- [`AppUpdatedReceiver.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/AppUpdatedReceiver.kt) - reopens the app after the update

---

## Overview

Automation apps built on this library are usually distributed as APKs on GitHub releases, not through an app store. `AppUpdater` gives them an in-app update flow:

1. Ask the GitHub API for the repository's latest release.
2. If it is newer than the installed version, show a dialog with the release notes.
3. On **Update**, download the APK built for the device's CPU architecture, with progress.
4. Hand it to Android's `PackageInstaller`, which asks the user to confirm.
5. After the update replaces the app, reopen it.

It also has a read-only **changelog** mode that shows the notes of the installed version.

> [!NOTE]
> This is unrelated to the `com.github.javiersantos:AppUpdater` dependency that the library also exposes. The class names match by coincidence.

## Setup

### Manifest

The two receivers are declared in the library's manifest and merge into your app automatically. You only add permissions:

```xml
<uses-permission android:name="android.permission.INTERNET" />

<!-- Needed for the in-app download and install. Without it, the dialog's button opens the release page instead. -->
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
```

### Release requirements

| Requirement | Why |
|---|---|
| The release is the repository's **latest** release, not a draft or pre-release | The check uses `GET /repos/{owner}/{repo}/releases/latest`, which skips drafts and pre-releases |
| Tag is `X.Y.Z` or `vX.Y.Z` | The leading `v` is removed, then segments are compared as numbers |
| One APK asset per ABI, named `...-<abi>-release.apk` by default | Picks the right APK, e.g. `v5.8.8-MyBot-arm64-v8a-release.apk`. Change the rule with `Config.isApkFor`. |
| Signed with the same key as the installed app | Otherwise Android refuses the install |
| Notes written above any `## ` heading or `**Full Changelog**` line | Everything from the first such line on (GitHub's generated sections) is cut. Change with `Config.notesEndMarkers`. |

## Usage

`checkForUpdate()` is a `suspend` function that shows a dialog, so call it from a coroutine on the main thread. Network work is moved to `Dispatchers.IO` internally.

```kotlin
class MainActivity : AppCompatActivity() {
    private val updater by lazy {
        AppUpdater(
            this,
            AppUpdater.Config(
                owner = "steve1316",
                repo = "my-bot",
                currentVersion = BuildConfig.VERSION_NAME,
            ),
        )
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        lifecycleScope.launch {
            try {
                val result = updater.checkForUpdate()
                Log.d(TAG, "Update check: ${result.decision} (latest ${result.version})")
            } catch (e: IOException) {
                Log.w(TAG, "Could not check for updates: ${e.message}")
            }
        }
    }

    fun onShowChangelogClicked() {
        updater.showCurrentChangelog()
    }
}
```

### `AppUpdater.Config`

| Field | Type | Default | Description |
|---|---|---|---|
| `owner` | `String` | - | GitHub owner of the repository |
| `repo` | `String` | - | Repository name |
| `currentVersion` | `String` | - | Installed version, usually `BuildConfig.VERSION_NAME` |
| `isApkFor` | `(assetName, abi) -> Boolean` | name ends with `-$abi-release.apk` | Whether an asset is the APK for an ABI |
| `notesEndMarkers` | `List<String>` | `["## ", "**Full Changelog**"]` | Line prefixes where the release notes end |
| `holdWhileBotRunning` | `Boolean` | `true` | Do not offer the update while `BotService.isRunning`, because installing kills the app |

### `checkForUpdate(): CheckResult`

1. If an update dialog is already open (for example mid-download), returns `CheckResult(SHOW, <its version>)` without touching it.
2. Deletes any APK left in `cacheDir/app-update/`.
3. Fetches the latest release. Throws `IOException` if GitHub cannot be reached, answers with a non-200 status, or the release has no tag or URL.
4. Decides and, for `SHOW`, opens the dialog.

| `Decision` | Meaning |
|---|---|
| `SHOW` | Newer release, dialog shown |
| `HOLD` | Newer release, but held back because a run is active |
| `UP_TO_DATE` | The release is not newer than `currentVersion` |

> [!TIP]
> If you get `HOLD`, check again after the run ends, for example when you receive `JSEvent("MediaProjectionService", "Not Running")` or when your activity resumes.

### `showCurrentChangelog()`

Fetches the release tagged `v<currentVersion>` (falling back to the latest release, e.g. for local builds) and shows it read-only, with a "View on GitHub" button. Runs on its own main-thread coroutine and silently ignores network errors.

## Dialog States

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> [*]: Dismiss
    Available --> ReleasePage: Download (no install permission declared)
    Available --> AllowUpdates: Update (installs not allowed yet)
    Available --> Downloading: Update
    AllowUpdates --> Downloading: user allows, returns to the dialog
    Downloading --> Available: Cancel
    Downloading --> Failed: error
    Downloading --> Installing: done
    Installing --> AndroidInstallScreen
    AndroidInstallScreen --> [*]: confirmed, app restarts on the new version
    AndroidInstallScreen --> NotInstalled: user cancelled
    NotInstalled --> Installing: Retry
    Failed --> Downloading: Retry
```

| State | Title | Buttons |
|---|---|---|
| Available | "Update Available", "Version X is available (N MB)" | Dismiss, **Update** (or **Download** without the permission) |
| Allow updates | "Allow App Updates" | Close, Open Settings (the "Allow from this source" screen). The download starts automatically when the user comes back with the permission granted. |
| Downloading | "Downloading Update" with a progress bar | Cancel. Back and outside taps are ignored. |
| Installing | "Installing Update" | Close |
| Not installed | "Update Not Installed" | Close, Retry (reuses the downloaded APK) |
| Failed | "Update Failed" | Close, Retry or Open Release Page |
| Changelog | "Changelog", "Installed version vX" | Close, View on GitHub |

The release notes are shown below the state in a scroll view capped at half the screen height. Lines starting with `- ` become bullets, and text in backticks is drawn as an inline code pill.

## How Installing Works

```mermaid
sequenceDiagram
    participant D as AppUpdateDialog
    participant I as AppUpdateInstaller
    participant PI as PackageInstaller
    participant IR as InstallResultReceiver
    participant AU as AppUpdatedReceiver

    D->>I: download(asset)
    I-->>D: cacheDir/app-update/<name>.apk
    D->>I: install(apk)
    I->>AU: enable component
    I->>PI: create session, write APK, commit
    PI->>IR: STATUS_PENDING_USER_ACTION
    IR->>IR: start Android's confirm screen
    PI->>IR: SUCCESS / ABORTED / FAILURE
    Note over PI: On success Android kills the app and installs
    PI->>AU: ACTION_MY_PACKAGE_REPLACED
    AU->>AU: delete leftovers, disable itself, start launcher activity
```

- **Download.** Needs free space of twice the APK size (the installer copies it into its session). The file size is checked against the release asset, and the partial file is deleted on any failure or cancellation. Connect and read timeouts are 15 seconds.
- **ABI choice.** `Build.SUPPORTED_ABIS` is walked in the device's preference order, and the first ABI with a matching asset wins. If none matches, the dialog explains that the release has no build for this device.
- **Reopening.** `AppUpdatedReceiver` ships **disabled** and is only enabled right before an in-app install, so `adb install` or store updates never relaunch the app. It disables itself again after it runs. Android only allows this background activity start because these apps hold the overlay permission.

## Theming

Override these color resources in your app (the library also ships `values-night` variants):

| Color | Used for |
|---|---|
| `app_update_background` | Dialog background |
| `app_update_title` | Title text |
| `app_update_subtitle` | Subtitle text |
| `app_update_body` | Status and release notes text |
| `app_update_divider` | Divider lines |
| `app_update_btn_dismiss` | Left button text |
| `app_update_btn_update` | Right button text |
| `app_update_code_background` | Inline code pill background |
| `app_update_code_text` | Inline code pill text |

## Helper API

These are plain functions, unit-tested in `app/src/test/.../AppUpdaterTest.kt`:

| Function | Description |
|---|---|
| `AppUpdater.parseRelease(json, notesEndMarkers)` | Parses GitHub release JSON into `UpdateInfo`, or `null` if the tag or page URL is missing |
| `AppUpdater.isNewerVersion(latest, current)` | Numeric segment comparison. Missing segments count as 0, and non-numeric segments (such as `0-beta`) also count as 0. |
| `AppUpdater.decide(latest, current, holdBack)` | Returns the `Decision` |
| `AppUpdateInstaller.pickApk(assets, supportedAbis, isApkFor)` | The asset for the first supported ABI, or `null` |
| `AppUpdateInstaller.clearLeftovers(context)` | Deletes `cacheDir/app-update/` |
| `AppUpdateInstaller.toMb(bytes)` | Whole megabytes (1 MB = 1,000,000 bytes), rounded down |

## Data Classes

| Class | Fields |
|---|---|
| `UpdateInfo` | `latestVersion` (no `v`), `url` (release page), `releaseNotes`, `assets` |
| `ReleaseAsset` | `name`, `size` (bytes), `url` (download link) |
| `CheckResult` | `decision`, `version` |
| `AppUpdateInstaller.InstallResult` | `Aborted`, or `Failed(message)` |

## Notes

- The GitHub API is called without authentication, which GitHub limits to 60 requests per hour per IP address. Check once per app start, not in a loop.
- Only one update dialog exists at a time (`AppUpdateDialog.current`). Install results are delivered to it by `InstallResultReceiver`.
