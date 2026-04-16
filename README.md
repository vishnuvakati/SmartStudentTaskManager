# SmartStudentTaskManager

SmartStudentTaskManager is a Kotlin + XML Android app with a colorful, gamified productivity experience inspired by playful study apps. It ships with secure local email/password authentication, Room persistence, MVVM architecture, reminders, a calendar view, daily streaks, badges, and an unlockable break-time memory game.

## What is included

- Login and register flow with encrypted local session handling
- Dashboard with daily progress, streaks, XP, quotes, and task preview
- Full task management: add, edit, delete, prioritize, categorize, and complete
- Alarm reminders and notification channel setup
- Calendar screen for tasks and important dates
- Focus Match mini game that unlocks after completing 3 tasks in a day
- Settings for profile, notifications, sound, dark mode, language, and theme
- MVVM structure with Room, StateFlow, DataStore, and clean screen separation

## Architecture

- `ui/`
  - Screen activities, fragments, adapters, bottom sheets, and view models
- `data/local/`
  - Room database, entities, DAOs, and type converters
- `data/preferences/`
  - Encrypted session storage and DataStore-backed preferences
- `data/repository/`
  - App repositories for auth, tasks, and calendar aggregation
- `domain/model/`
  - Enums and UI/domain models such as badges, progress, and themes
- `domain/util/`
  - Password hashing, date helpers, quote/badge logic, and UI format helpers
- `notifications/`
  - Alarm scheduling, receivers, and notification helpers

## Key screens

- `AuthActivity`
  - Tabbed login/register experience
- `MainActivity`
  - Bottom navigation host for Dashboard, Tasks, Calendar, Rewards, and Settings
- `TaskFormBottomSheet`
  - Add/edit task workflow
- `AddImportantDateBottomSheet`
  - Add/edit calendar events, birthdays, and exams
- `EditProfileBottomSheet`
  - Profile update flow

## Tech stack

- Kotlin
- XML layouts with Material 3
- Room
- StateFlow / Android ViewModel
- DataStore Preferences
- EncryptedSharedPreferences
- AlarmManager notifications
- Gradle Kotlin DSL

## Run in Android Studio

1. Open the folder in Android Studio: `C:\Users\vishn\Desktop\SmartStudentTaskManager`
2. Let Android Studio sync the Gradle project.
3. If Android Studio asks for the SDK path, point it to your local Android SDK.
4. Make sure an emulator or Android device is available.
5. Run the `app` configuration.

## Command-line verification

This project was verified with:

```powershell
.\gradlew.bat assembleDebug
```

## Debug APK output

After a successful build, the debug APK is generated under:

`app/build/outputs/apk/debug/`

## Authentication note

The current project is fully runnable out of the box with secure local authentication and encrypted session persistence. Optional Google Sign-In / Firebase auth was left as an extension point so the project can run immediately without external cloud configuration. If you want, the next step can be wiring Credential Manager or Firebase Authentication on top of the existing auth layer.
