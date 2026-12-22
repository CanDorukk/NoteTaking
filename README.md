# NoteTaking

A small Flutter practice app for Firebase: user registration and login, plus a screen that creates, lists, updates and deletes items in Cloud Firestore in real time.

> **Status:** Practice project from February 2025, not developed further.

## Features

- Email/password registration and login (Firebase Authentication)
- CRUD screen: add an item, see the list update live (Firestore stream), edit an item in a dialog, delete an item
- Bottom navigation with home, CRUD, profile and settings screens
- English / Turkish language option and light/dark theme

## Tech stack

- Flutter, Dart (SDK `^3.6.1`)
- Firebase: `firebase_core`, `firebase_auth`, `cloud_firestore`
- `provider`, `flutter_localization`

## Project structure

```text
lib/
├── core/       # locale and theme managers
├── models/     # authentication model
├── screens/    # home, CRUD, login, register, profile, settings
└── widget/     # bottom navigation bar
assets/lang/    # en / tr strings
```

## Run locally

The app uses the Firebase project configured in `lib/firebase_options.dart`. To use your own project, run `flutterfire configure`, then:

```bash
flutter pub get
flutter run
```
