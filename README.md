# 🎬 Fast Media

A movie discovery app built with Flutter using Clean Architecture, BLoC and Firebase. It is powered by the TMDB API.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white) ![BLoC](https://img.shields.io/badge/BLoC-1389FD?style=for-the-badge&logo=flutter&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black) ![TMDB](https://img.shields.io/badge/TMDB_API-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)

## ✨ Features

- Email authentication with Firebase, including forgot-password and splash flows
- Browse movies by genre, with details, cast, reviews and recommendations
- Actor details pages
- Trailer watch screen
- Search
- Favorites synced to Cloud Firestore
- Profile and settings pages
- Sharing with Firebase Dynamic Links

## 🧰 Tech Stack

| Area | Used |
|---|---|
| Architecture | Clean Architecture (data / domain / presentation) |
| State management | flutter_bloc |
| Functional errors | dartz (Either) |
| DI | get_it service locator |
| Networking | Dio |
| Backend | Firebase Auth, Cloud Firestore, Dynamic Links |
| UI | cached_network_image, flutter_svg, flutter_slidable, flutter_rating_bar, circular_bottom_navigation |

## 🗂️ Project Structure

```
lib/
├── core/             # Constants, services (get_it), base use cases
├── authentication/   # data / domain / presentation for auth
└── home/             # data / domain / presentation for movies
```

## 🚀 Getting Started

```bash
git clone https://github.com/Osama0habib/fast_media.git
cd fast_media
flutter pub get
flutter run
```

## 🔑 Configuration

1. Get a free API key from [TMDB](https://www.themoviedb.org/settings/api) and set it in `lib/core/constants/api_constants.dart`.
2. Configure Firebase for your own project (`flutterfire configure`).

## 👨‍💻 Author

**Osama Habib**, Flutter & mobile developer

[![GitHub](https://img.shields.io/badge/GitHub-Osama0habib-181717?style=flat&logo=github)](https://github.com/Osama0habib)
