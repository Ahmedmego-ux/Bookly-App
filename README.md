# Bookly App

A book store app built in Flutter: browse books on the home screen and search for a title.

## Tech

- Flutter / Dart
- `flutter_bloc` (Bloc) for state management
- Clean Architecture layering with `dartz` `Either` results
- `get_it` for dependency injection and `go_router` for navigation
- `dio` for REST API calls
- `cached_network_image`, `flutter_svg` and `google_fonts` for the UI

## Project structure

```
lib/
  core/                 # shared widgets, theme, network, errors
  Features/
    home/               # book list + book model and repository
    search/             # search screen and repository
    splash/
  main.dart
```

## Run it

```bash
flutter pub get
flutter run
```

Built as a learning project while working through Flutter architecture and state management.
