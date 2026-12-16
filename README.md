# Notes

Flutter app to create, edit and delete notes stored on the phone. It is a small example of Clean Architecture with Provider. Written in 2021 and updated to Flutter 3 and Dart 3 in 2026.

## Structure

```
lib/
├── core/                       errors, notifications, base use case
├── features/notes/
│   ├── domain/                 Note entity, repository contract, use cases
│   ├── data/                   Hive data source and repository implementation
│   └── presentation/           NoteProvider, pages and widgets
└── injection_dependencies.dart GetIt setup
```

Use cases return `Either<Failure, T>` (dartz), so the UI handles errors explicitly.

## Stack

Flutter, Provider, Hive, GetIt, dartz, awesome_notifications.

## Run

Requires Flutter 3.x and, for Android, the Android SDK with Java 17.

```bash
flutter pub get
flutter run
flutter test
```

After changing `lib/features/notes/domain/entities/note.dart`, regenerate the Hive adapter:

```bash
dart run build_runner build --delete-conflicting-outputs
```
