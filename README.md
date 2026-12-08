# Workout Tracker

An Android app for logging workouts, built with Java. It was one of my first Android projects: log an exercise and see your history, with everything stored on the device.

## What it does

- Add a workout with exercise name, sets, reps, weight, and date.
- View the full workout history from the local database.
- All data stays on the device in SQLite. No account and no network needed.

## Tech stack

- Java with the Android SDK (minSdk 23, targetSdk 35, compileSdk 35)
- SQLite through SQLiteOpenHelper
- AndroidX AppCompat, Material Components, and RecyclerView
- Gradle with the Android Gradle Plugin 8.5.2

## How to run

You need JDK 17 and the Android SDK (API 35). Either open the project in Android Studio and run it on an emulator or a physical device, or build from the command line with the Gradle wrapper:

```bash
./gradlew assembleDebug
```

On Windows use `gradlew.bat assembleDebug` instead. The debug APK is written to `app/build/outputs/apk/debug/`.

## Project layout

- `app/src/main/java/`: activities and database helper
- `app/src/main/res/`: layouts and resources
- `app/build.gradle`: app module configuration and dependencies
- `settings.gradle`: project and repository configuration
