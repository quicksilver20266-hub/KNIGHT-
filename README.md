# DayPliot — Android starter

An offline-first native Android starter for the DayPliot personal productivity app.

## Included in this first working slice
- Native Kotlin + Jetpack Compose application shell
- Local Room database for tasks
- Create tasks with a title and estimated hours
- Mark tasks complete / reopen them
- Dashboard totals for open tasks and estimated hours remaining
- Academic / professional / personal task categories
- No account or internet connection required for the included task workflow

## Open and run
1. Install Android Studio (a recent stable version).
2. Open this folder as an existing Gradle project.
3. Allow Gradle sync and install the required Android SDK platform if prompted.
4. Run the `app` configuration on an Android phone or emulator.

The project uses Android Gradle Plugin 8.7.3, Kotlin 2.0.21 and compile SDK 35. If Android Studio recommends a compatible Gradle/SDK update, accept its suggested upgrade.

## Planned modules (not yet implemented)
- Google Calendar OAuth and two-way sync
- Smart automatic scheduling and missed-task rescheduling
- Course-unit study plans, logged study sessions and mastery assessments
- Exercise targets and workout history
- Sleep tracking and progressive routine
- Screen-time reporting via Android Usage Access
- Optional encrypted cloud backup and restore
- Customisable modules and settings

## Important implementation notes
- This starter does not yet request Internet permission or collect screen-usage data.
- Screen-time access must be explicitly enabled by the phone owner in Android Settings.
- Google Calendar sync requires a Google Cloud project, OAuth consent configuration and authorised credentials. Do not place private client secrets in the app.
- Notifications and exact alarms are subject to Android permission and battery-optimisation behaviour.
- This is a starter project, not a signed production APK. Build and test it in Android Studio before installing it on a primary device.
