# RankIt

**A Flutter app where the community ranks anything: pick a topic, drag your Top 10 into order, and watch the shared leaderboard update.**

Users browse ranking topics (for example "Best football player" or "Best street food"), add candidate items with photos, and submit their own ranked ballot by drag and drop. Every ballot is turned into points, and a community leaderboard shows the overall result.

> Built as a **Mobile Cloud Computing (MCC)** course project. UiTM, 2026.

<!-- Add screenshots here, for example:
<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/home.png" alt="Home" width="200"><br><em>Home</em></td>
    <td align="center"><img src="docs/screenshots/ranking.png" alt="Arrange rankings" width="200"><br><em>Arrange rankings</em></td>
    <td align="center"><img src="docs/screenshots/leaderboard.png" alt="Leaderboard" width="200"><br><em>Leaderboard</em></td>
  </tr>
</table>
-->

---

## Features

- **Accounts.** Sign up and log in with email and password, or with Google. Sessions are restored when you reopen the app.
- **Categories and topics.** Browse categories (Football, Movies, Food and more), search them, and open the ranking lists inside each one. The code and API client can also create, edit and delete categories and topics, but the app has no screens for that yet, so they are managed through the backend.
- **Drag-and-drop ballots.** Arrange the candidates in your preferred order on the **Arrange Rankings** screen, then submit. You need to select at least two candidates, and you can edit your vote later. Candidates are pre-sorted by the current community standings, and newly approved candidates are added to your list automatically.
- **Borda-count scoring.** Rank 1 earns 10 points, rank 2 earns 9, and so on down to 1 point. Points from all voters are added up on the **Community Leaderboard**.
- **Candidate photos.** Pick a picture from the gallery or search Unsplash, and upload images with Cloudinary. Photos appear next to the leaderboard rankings.
- **Suggest a candidate.** Logged-in users can suggest a new candidate for a topic. Suggestions are reviewed by an admin on the backend before they appear.
- **Offline-friendly demo mode.** If the API returns no data, the app falls back to built-in sample data (see [Mock data](#mock-data)).
- **Dark, glass-style theme** built with Google Fonts and a custom Material theme.

## How it works

```
Flutter app (Provider)
   │
   ├── Firebase Authentication ........ email/password and Google sign-in
   ├── REST API (JSON over HTTP) ...... categories, topics, candidates, votes, leaderboard
   ├── Cloudinary ..................... image uploads
   └── Unsplash ....................... photo search
```

The app is a **client**. It expects a separate REST API (planned as a Laravel and MySQL backend) at `http://localhost:8000/api` by default. **The backend is not included in this repository.** Without it the app still starts and shows the sample data.

### API endpoints the app calls

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` / `POST` | `/categories` | List or create categories |
| `PUT` / `DELETE` | `/categories/{id}` | Update or delete a category |
| `GET` / `POST` | `/topics` | List or create ranking topics |
| `GET` | `/topics/{id}` | Topic with its candidates (and the user's ranking, with `?user_id=`) |
| `POST` | `/topics/{id}/candidates` | Add a candidate |
| `POST` | `/topics/{id}/suggestions` | Suggest a candidate for admin review |
| `POST` | `/submissions` | Submit a ranked ballot |
| `GET` | `/leaderboard/{topicId}` | Aggregated leaderboard |
| `POST` | `/register`, `/login`, `/logout`, `GET /user` | Token-based account endpoints |

Authenticated requests send `Authorization: Bearer <token>`.

## Tech stack

| Area | Technology |
| :--- | :--- |
| App | Flutter and Dart (`sdk ^3.11`) |
| State management | Provider (`ChangeNotifier`) |
| Authentication | Firebase Authentication, Google Sign-In |
| Networking | `http` |
| Images | `image_picker`, `cached_network_image`, Cloudinary, Unsplash |
| Storage | `flutter_secure_storage` for tokens and connection settings |
| UI | Google Fonts, Font Awesome, `flutter_spinkit` |

## Project structure

```
lib/
├── main.dart               # App start-up, Firebase init, providers
├── firebase_options.dart   # Generated Firebase configuration
├── config/
│   └── mock_data.dart      # Sample categories, topics and candidates
├── models/                 # Category, ranking list, item, user and vote models
├── providers/
│   ├── auth_provider.dart      # Login, registration and session state
│   └── ranking_provider.dart   # Lists, ballots and leaderboard state
├── services/
│   ├── api_service.dart        # REST client for the backend
│   ├── auth_service.dart       # Firebase and Google authentication
│   ├── auth_api_service.dart   # Backend login, register and logout
│   ├── config_service.dart     # API URL and service settings (secure storage)
│   ├── cloudinary_service.dart # Image upload
│   ├── unsplash_service.dart   # Photo search
│   ├── gemini_service.dart     # Optional AI summary helper (not shown in the UI)
│   ├── database_service.dart   # Data layer
│   └── token_storage_service.dart
├── theme/app_theme.dart
└── views/                  # Login, home, lists, arrange rankings, leaderboard, profile
```

## Getting started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3.11 or newer)
- A Firebase project with **Email/Password** and **Google** sign-in enabled
- Optional: the REST backend running at `http://localhost:8000/api`
- Optional: a Cloudinary account (unsigned upload preset) and an Unsplash API key

### Run the app

```bash
git clone https://github.com/malsaaaa/RankIt.git
cd RankIt
flutter pub get
flutter run
```

Run on Chrome with `flutter run -d chrome`.

### Use your own Firebase project

The repository contains Firebase client configuration for the original project. To use your own, run `flutterfire configure` to regenerate `lib/firebase_options.dart`, and replace `android/app/google-services.json`. For Google Sign-In on the web, set your web client ID in `web/index.html` and `lib/services/auth_service.dart`.

### Connect the backend and services

Connection values are read from secure storage through `lib/services/config_service.dart`, with these defaults:

| Setting | Default |
| :--- | :--- |
| API base URL | `http://localhost:8000/api` |
| Cloudinary cloud name and upload preset | Values set in `config_service.dart` (replace with your own) |
| Unsplash API key | Empty (photo search needs your own key) |

On an Android emulator, `localhost` points at the emulator itself, so use `http://10.0.2.2:8000/api` to reach a backend on your computer.

### Mock data

`lib/config/mock_data.dart` contains sample categories, topics and candidates. The app uses them whenever the API returns an empty result, controlled by:

```dart
const bool useMockData = true;
```

Set it to `false` to see only real backend data.

## Tests

```bash
flutter test
```

There is currently one widget smoke test that starts the app with a mocked auth provider.

## Limitations

- The REST backend is not part of this repository, so voting is only stored when a compatible API is running.
- Sample data appears whenever the API is empty or unreachable, unless you turn mock mode off.
- The app was developed and tested mainly on Android and in Chrome.
- Admin review of suggested candidates is handled on the backend, not in the app.

## Acknowledgements

Thanks to Mohd Hafidz bin Rahmat and My Team and UiTM.

## License

Copyright (c) 2026 malsaaaa. All rights reserved.

This repository is public for viewing and portfolio purposes. No license is granted to copy, modify, distribute or use the code without the author's written permission.
