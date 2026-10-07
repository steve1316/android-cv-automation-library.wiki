# UserStorageManager

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.UserStorageManager`

**Type:** Singleton class (`UserStorageManager.getInstance(context)`)
**Source:** [`UserStorageManager.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/UserStorageManager.kt)

---

## Overview

`UserStorageManager` decides where user-visible files go. On modern Android, users cannot easily browse `Android/data/<package>/`, so the library lets the user pick a normal folder (for example `Documents/MyBot`) through the **Storage Access Framework** (SAF). All writes then go through SAF into that folder.

When no folder has been picked, everything falls back to the legacy location, `getExternalFilesDir(null)` (or `filesDir` if external storage is unavailable). Apps that never configure a folder keep working exactly as before.

[[MessageLog]] writes logs to the `logs/` subdirectory and [[ScreenRecorder]] writes videos to `recordings/`. Subdirectories are created on first use.

```mermaid
flowchart LR
    W[MessageLog / ScreenRecorder] --> M[UserStorageManager]
    M --> C{Tree Uri stored<br/>and still writable?}
    C -- yes --> S["picked folder/subdir/ (SAF)"]
    C -- no --> L["getExternalFilesDir()/subdir/"]
```

## Letting the User Pick a Folder

```kotlin
private val pickFolder = registerForActivityResult(ActivityResultContracts.OpenDocumentTree()) { uri ->
    if (uri != null) {
        val storage = UserStorageManager.getInstance(this)
        if (!storage.setTreeUri(uri)) {
            // Could not take a persistable permission on the folder.
        }
    }
}

fun onChooseFolderClicked() {
    pickFolder.launch(null)
}
```

`setTreeUri(uri)` takes a **persistable** read/write grant, so access survives reboots, and stores the URI in the `UserStorage` `SharedPreferences` file. Pass `null` to forget the folder and go back to legacy paths.

Check on app start that the folder is still usable. The user can delete it or revoke access in system settings at any time:

```kotlin
val storage = UserStorageManager.getInstance(context)
if (storage.isConfigured() && !storage.validateAccess()) {
    // Ask the user to pick the folder again.
}
```

If a stored folder is no longer writable, every operation quietly falls back to the legacy path and logs a warning.

## API

### Configuration

| Method | Returns | Description |
|---|---|---|
| `getInstance(context)` | `UserStorageManager` | The singleton, built on the application context |
| `setTreeUri(uri: Uri?)` | `Boolean` | Store (with a persistable grant) or clear the folder. `false` if the grant could not be taken. |
| `getTreeUri()` | `Uri?` | The stored folder, or `null` |
| `isConfigured()` | `Boolean` | Whether a folder is stored. Does not check that it still works. |
| `validateAccess()` | `Boolean` | Creates and deletes a probe file in the folder. `false` if no folder is configured or it is not writable. |
| `pathLabel()` | `String` | The folder's display name in SAF mode, or the absolute legacy path. For log lines and UI. |

### Files

`subdir` is a single folder name under the root, such as `"logs"`.

| Method | Returns | Description |
|---|---|---|
| `openOutputStream(subdir, filename, mimeType = "application/octet-stream")` | `OutputStream?` | Opens a file for writing. **An existing file with the same name is deleted first.** The caller closes the stream. |
| `openWriteFileDescriptor(subdir, filename, mimeType)` | `ParcelFileDescriptor?` | Writable descriptor for APIs like `MediaMuxer`. Overwrites an existing file. The caller closes it after the consumer is done. |
| `openInputStream(subdir, filename)` | `InputStream?` | `null` if the file does not exist. The caller closes the stream. |
| `listFilenames(subdir)` | `List<String>` | File names sorted A to Z, in both SAF and legacy mode |
| `listFiles(subdir)` | `List<DocumentFile>` | SAF mode only. Always empty in legacy mode. |
| `deleteFile(subdir, filename)` | `Boolean` | `true` if the file existed and was deleted |

`openOutputStream()`, `openWriteFileDescriptor()`, `openInputStream()` and `validateAccess()` catch errors, log them, and return `null` or `false`. The listing, delete and label helpers do not catch anything, so an exception from the SAF provider reaches the caller.

### Migrating existing files

When a user picks a folder after already having logs and recordings in the legacy location:

| Method | Returns | Description |
|---|---|---|
| `scanLegacyFiles()` | `Pair<Int, Int>` | Number of files in the legacy `logs/` and `recordings/` folders. Use it to decide whether to offer a migration. |
| `migrateLegacyFiles(mode)` | `MigrationResult` | `"move"` copies each legacy file into the picked folder and deletes the original. `"delete"` deletes the originals without copying. **Any other value, including a typo, also deletes without copying.** |

```kotlin
data class MigrationResult(
    val movedLogs: Int,
    val movedRecordings: Int,
    val error: String? = null,  // null, "PERMISSION_DENIED", "OUT_OF_SPACE" or "NO_DESTINATION"
    val remaining: Int = 0,      // files not processed when an error stopped the pass
)
```

Migration stops at the first error. If a copied file's original cannot be deleted, the copy is removed again so the next attempt starts clean. Only regular files directly inside `logs/` and `recordings/` are migrated. A `"move"` needs a writable picked folder. Without one (nothing picked, app default storage chosen, or the picked folder deleted or its access revoked), it returns `NO_DESTINATION` with `remaining` set to the file count and touches nothing.

> [!WARNING]
> Before v2.8.1, a `"move"` without a writable picked folder fell back to the legacy path. The copy target was then the source file itself, so every legacy file was emptied and deleted while the result still reported success. If your app can run on an older library version, only offer a move after a real folder has been picked.

> [!NOTE]
> Copying resets file modification times. [[MessageLog]] sorts logs by the timestamp in the file name rather than by modification time for this reason.

## Typical Layout

```
<picked folder or getExternalFilesDir()>/
    logs/
        log @ 2026-10-04 10_15_00.txt
        MyPrefix_2026-10-04 11_02_43.txt
    recordings/
        recording_20261004_101500.mp4
```
