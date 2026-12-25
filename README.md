# People List

Multi-module Android application built with Jetpack Compose, Dagger Hilt, and Retrofit that fetches a list of people from a MockAPI endpoint and displays a detail view with each person's avatar, first name, last name, and formatted address.

## Features

- Fetch a list of people from the remote `GET test` endpoint via Retrofit
- Format ISO-8601 UTC `createdAt` timestamps into localized dates
- Display people in a Compose `LazyColumn` with avatar thumbnails loaded by Coil
- Navigate from the list screen to a detail screen showing the avatar and key-value profile fields (first name, last name, address)

## Tech Stack

- Language: Kotlin (plugin `kotlin-android` 1.9.22, `kotlin-compose` 2.0.10 in `gradle/libs.versions.toml`)
- Build system: Gradle 8.11.1, Android Gradle Plugin 8.9.0, KSP 2.0.10-1.0.24
- Android SDK: compileSdk 35, targetSdk 35, minSdk 24, Java 11
- UI: Jetpack Compose (BOM 2024.09.00), Material 3, Navigation Compose 2.8.9, ConstraintLayout Compose 1.1.1, Activity Compose 1.10.1
- Dependency injection: Dagger Hilt 2.54, Hilt Navigation Compose 1.2.0
- Networking: Retrofit 2.9.0, Gson 2.11.0, Retrofit Gson Converter 2.9.0, OkHttp Logging Interceptor 4.12.0
- Image loading: Coil Compose 2.4.0

## Project Structure

```text
people-list/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/libs.versions.toml
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/apriega77/peoplelist/PeopleListApplication.kt
└── peoplelist/
    ├── abstraction/
    │   └── src/main/java/com/apriega77/abstraction/PeopleRepository.kt
    ├── data/
    │   └── src/main/java/com/apriega77/data/
    │       ├── di/
    │       ├── mapper/PeopleMapper.kt
    │       ├── network/ApiService.kt
    │       └── repository/PeopleRepositoryImpl.kt
    ├── model/
    │   └── src/main/java/com/apriega77/model/
    ├── presentation/
    │   └── src/main/java/com/apriega77/presentation/
    │       ├── PeopleListActivity.kt
    │       ├── PeopleListMainScreen.kt
    │       ├── PeopleListViewModel.kt
    │       ├── detail/DetailScreen.kt
    │       └── list/ListScreen.kt
    └── usecase/
        └── src/main/java/com/apriega77/usecase/GetPeopleListUseCase.kt
```

## Requirements

- Android Studio compatible with AGP 8.9.0
- JDK 17 or higher
- Android SDK 35

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/apriega77/people-list.git
   cd people-list
   ```
2. Open the project in Android Studio and sync Gradle, or build from the command line:
   ```bash
   ./gradlew assembleDebug
   ```
3. Run the `app` module on an Android emulator or device running API 24 or higher.

## Status and Known Limitations

- Relies on a hardcoded MockAPI base URL in `peoplelist/data/src/main/java/com/apriega77/data/di/NetworkModule.kt`.
- `ListScreen.kt` does not render loading, empty, or error states.
- `gradle/libs.versions.toml` pins `kotlin-android` to `1.9.22` while `kotlin-compose` is `2.0.10` and `ksp` is `2.0.10-1.0.24`, which may require aligning Kotlin plugin versions to build.
