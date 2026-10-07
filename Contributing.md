# Contributing

> Applies to library **v2.8.2**. Last reviewed 2026-10-06.

This page is for people working on the library itself: how the repository is laid out, how to build, format and test it, how to try changes in a real app before releasing, and how releases reach JitPack.

## Repository Layout

```
android-cv-automation-library/
    app/                                  The library module (com.android.library)
        build.gradle.kts                  Module build, publishing, ktlint, dependencies
        src/main/AndroidManifest.xml      Only the ML Kit provider removal and the updater receivers
        src/main/java/com/steve1316/automation_library/
            data/SharedData.kt            Global configuration
            events/                       StartEvent, JSEvent, ExceptionEvent
            utils/                        Every service, receiver and helper
        src/main/res/                     Overlay layout, animations, icons, strings, update dialog
        src/test/                         JVM unit tests
    gradle/libs.versions.toml             Every version, including the library's own
    build.gradle.kts, settings.gradle.kts Root build
    jitpack.yml                           How JitPack builds a release
    .editorconfig                         ktlint rules
```

The module is called `app` for historical reasons, but it builds an AAR, not an APK.

## Prerequisites

- JDK 17. Gradle's toolchain resolver (`foojay-resolver-convention`) downloads one if none is installed.
- Android SDK with platform 36 and build tools 36.0.0.
- Android Studio, or just the Gradle wrapper.

## Building

```bash
./gradlew :app:assembleRelease          # Build the AAR
./gradlew :app:compileReleaseKotlin     # Fast compile check
```

The library version is `app-versionName` in `gradle/libs.versions.toml`. It is compiled into `BuildConfig.VERSION_NAME`, which [[BotService]] logs at the start of every run, so a log always shows which library build produced it.

## Formatting

Kotlin is formatted with [ktlint](https://github.com/JLLeitschuh/ktlint-gradle) using a ktfmt-like rule set in `.editorconfig` (4-space indent, 200-character lines).

```bash
./gradlew ktlintFormat    # Rewrite files
./gradlew ktlintCheck     # Report only
```

`ignoreFailures = true` is set, so violations never fail a build. Run `ktlintFormat` before committing anyway.

Conventions used throughout the code:

- KDoc on every public function, with `@param` and `@return`.
- Long single statements stay on one line up to the 200-character limit. Let the formatter wrap them instead of wrapping by hand.
- Section comments use the three-line form:
  ```kotlin
  // //////////////////////////////////////////////////////////////////////////////////////////////////
  // //////////////////////////////////////////////////////////////////////////////////////////////////
  // Section name
  ```
- Log tags start with `SharedData.loggerTag` (`[AUTO_LIB]`).

## Unit Tests

```bash
./gradlew :app:testDebugUnitTest
```

Tests live in `app/src/test/` and run on the JVM. `testOptions.unitTests.isReturnDefaultValues = true` makes Android framework calls return defaults instead of throwing, and a real `org.json` implementation is on the test classpath because Android's stub does nothing. That makes pure logic easy to test. `AppUpdaterTest` (release parsing, version comparison, ABI selection) is the example to follow.

Code that needs a device (services, MediaProjection, gestures, OpenCV native code) is verified by running a consumer app. See the next section.

## Local SNAPSHOT Testing

Test changes in a real app without publishing to JitPack:

1. Set a SNAPSHOT version in `gradle/libs.versions.toml`:
   ```toml
   app-versionName = "2.8.3-SNAPSHOT"
   ```
2. Publish to your local Maven repository (`~/.m2/repository/`):
   ```bash
   ./gradlew publishToMavenLocal
   ```
3. In the consumer app, put `mavenLocal()` **first** in its repositories:
   ```kotlin
   repositories {
       mavenLocal()
       maven { url = uri("https://www.jitpack.io") }
       google()
       mavenCentral()
   }
   ```
4. Point the dependency at the local artifact. Note that the coordinates differ from JitPack's:
   ```kotlin
   implementation("com.github.steve1316:automation_library:2.8.3-SNAPSHOT")
   ```

| Source | Coordinates |
|---|---|
| JitPack | `com.github.steve1316:android-cv-automation-library:<tag>` |
| Maven Local | `com.github.steve1316:automation_library:<version>` |

Re-run `publishToMavenLocal` after every change. The `-SNAPSHOT` suffix makes Gradle pick up the new build instead of caching the old one. Remember to remove the suffix and switch the consumer back before releasing.

## Releasing

1. Merge the changes into `main`.
2. Bump `app-versionName` in `gradle/libs.versions.toml` in its own commit (the history uses messages like "Bump to 2.8.2").
3. Create a GitHub release with a tag equal to the version, **without** a `v` prefix (`2.8.2`).
4. JitPack builds the tag the first time anyone requests it, using `jitpack.yml` (OpenJDK 17, `./gradlew publishToMavenLocal`). Open [the JitPack page](https://jitpack.io/#steve1316/android-cv-automation-library) and request the new tag to trigger the build and check its log.
5. Update consumer apps to the new tag.

## Changing Things Safely

- **New manifest components.** Decide whether the library declares them (like the updater receivers) or the host must (like the services). Anything the host must declare needs to go into [[Getting Started]].
- **New settings.** Read them through [[SettingsHelper]] with a sensible default, and add them to the table on the [[SettingsHelper]] page.
- **New EventBus events or `JSEvent` names.** Add them to [[EventBus Events]]. Frontends match on the exact `eventName` strings.
- **Changes to `StartEvent`, `BotService` cleanup, or interruption.** Every consumer depends on the behavior described in [[Architecture]]. Test a normal finish, a manual stop, a screen-off stop and an exception on a device.
- **Coordinates and scaling.** Templates in consumer apps are authored for 1080x2340. Changing scaling rules in [[ImageUtils]] affects every app.

## Keeping This Wiki Current

The wiki is its own git repository:

```bash
git clone https://github.com/steve1316/android-cv-automation-library.wiki.git
```

Each page starts with an "Applies to library vX.Y.Z" line. Update it when you review a page against a new version, and add a page (and a sidebar entry in `_Sidebar.md`) for every new public class.
