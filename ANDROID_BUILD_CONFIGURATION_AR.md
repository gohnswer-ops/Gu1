# Ghost Caffee 7.7.6 — Android build configuration

This archive preserves the 7.7.6 application sources and web assets. Only the Android build-tool configuration and obsolete generated CI helper files were adjusted.

## Pinned toolchain
- Android Gradle Plugin: 9.4.1
- Gradle: 9.8.1
- Kotlin Gradle Plugin: 2.5.0 (AGP built-in Kotlin; Compose plugin pins the matching KGP)
- Compose compiler Gradle plugin: 2.5.0
- JDK: 17
- compileSdk / targetSdk: 35
- minSdk: 24

The versions are selected from the documented compatibility range: Kotlin 2.5.0 supports Gradle 8.14–9.8.1 and AGP 8.8.2–9.4.1; AGP 9.4 requires Gradle 9.6.0 or newer. This archive uses the upper tested Gradle version in that Kotlin compatibility range.

## Converter notes
The project files are placed directly at the ZIP root, matching the layout of the known-good 7.7.5 archive. The archive intentionally does not include a custom GitHub Actions workflow, because online APK converters generally generate/manage their own workflow and a second custom workflow can create duplicate build jobs.

The wrapper properties are included, as in the known-good archive. Wrapper scripts/JAR are not bundled, also matching that reference archive.

## Device compatibility
The Android app keeps applicationId `com.ghostcaffee.app`, minSdk 24 (Android 7.0+), targetSdk 35, and the existing 7.7.6 manifest/resources. Build-tool versions do not determine which phones can install the APK; minSdk and device ABI/features do.

A successful static archive/configuration check is not the same as a completed Android APK build. The final build must still be confirmed by the converter.
