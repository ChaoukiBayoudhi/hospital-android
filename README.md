# Hospital Android

Modernized Hospital Management System mobile client targeting the latest Android platform capabilities.

## Project Layout

- `app/` — Android application module containing Kotlin-friendly Gradle configuration, Java sources and XML resources
- `app/src/main/java` — legacy Java codebase migrated to AndroidX
- `app/src/main/res` — layouts, resources and themes refreshed for Material 3
- `settings.gradle` / `build.gradle` — modern Gradle 8+ multi-module configuration

## Prerequisites

- Android Studio Jellyfish (or newer)
- Android SDK 34
- JDK 17 (bundled with recent Android Studio)
- Gradle 8.2.1+ (generated automatically via wrapper once online)

## First-Time Setup

1. Clone or download this repository.
2. Inside the project root, generate a Gradle wrapper that matches the Android Gradle Plugin version:
   ```bash
   gradle wrapper --gradle-version 8.2.1
   ```
   > If you do not have Gradle installed, open the project in Android Studio and let it create the wrapper for you.
3. Accept any prompted Android SDK licenses (`sdkmanager --licenses`).

## Build & Run

```bash
./gradlew clean assembleDebug
```

Then deploy from Android Studio or with:

```bash
./gradlew installDebug
adb shell am start -n com.whysoserious.neeraj.hospitalmanagementsystem/.MainActivity
```

## Testing

```bash
./gradlew testDebugUnitTest
./gradlew connectedDebugAndroidTest   # requires an emulator/device running
```

## Notes

- All legacy `android.support.*` references are migrated to AndroidX.
- Target SDK is bumped to 34; runtime storage permission has been removed since external storage is not used.
- App theme now inherits from Material 3 and is ready for further UI refinements.
