# Bookly

A book browsing app built with Flutter. The home screen shows featured and best-selling
books in carousels, every book opens a details screen, and a search screen queries the
Google Books API by keyword.

## Screenshots

| Home | Book details | Search | Search results |
| --- | --- | --- | --- |
| <img src="screenshots/01-home.png" width="220"/> | <img src="screenshots/02-book-details.png" width="220"/> | <img src="screenshots/03-search.png" width="220"/> | <img src="screenshots/04-search-results.png" width="220"/> |

## Features

- Animated splash screen with a sliding tagline.
- Home screen with a featured-books carousel and a best-seller list (cover, title, author, rating, page count).
- Book details screen: large cover, title, rating, "Free" / "not available" actions and a "You can also like" row of similar books.
- Search screen that queries books by category or keyword, with loading, empty and error states.
- Error and loading widgets used consistently across the screens.
- Dark theme with Montserrat and a custom display font.

## Tech stack

- **Flutter / Dart** (Dart SDK ^3.5.2)
- **flutter_bloc** (Cubit) for state management
- **Clean Architecture** split: `data` / `domain` / `presentation` per feature
- **Dio** for the Google Books REST API
- **dartz** (`Either`) for error handling, **get_it** for dependency injection
- **go_router** for navigation
- **cached_network_image**, **flutter_svg**, **google_fonts**, **font_awesome_flutter**, **url_launcher**

## Getting started

```bash
flutter pub get
flutter run
```

The app talks to the public Google Books API (`https://www.googleapis.com/books/v1/`), so no
key or extra setup is needed. On a very busy IP the API can answer `429`; the screens then show
their error state.

## Project structure

```
lib/
├── constans.dart
├── main.dart
├── core/
│   ├── erorrs/            # Failure types
│   ├── utils/             # ApiService, AppRouter, service locator, styles, assets
│   └── widget/            # Shared widgets (error widget, loading indicator, book actions)
└── Features/
    ├── splash/            # Animated splash screen
    ├── home/
    │   ├── data/          # BookModel + repos
    │   └── presintation/  # Home view, book details view, cubits and widgets
    └── search/            # Search view, cubit and result list
```
