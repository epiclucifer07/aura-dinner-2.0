# Aura Dining for Android

![Android](https://img.shields.io/badge/Android-24%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)

Aura Dining for Android is a native restaurant-app prototype built with Kotlin and Jetpack Compose. The app entry point wires together Home, Menu, Ordering, and Reservation screens with shared navigation and menu-detail sheets.

## Requirements

- Android Studio with a JDK 17 installation.
- Android SDK Platform 36, as configured by the app module.
- Gradle installed for command-line builds; this repository does not include a Gradle wrapper.

## Build and run

Open the repository root in Android Studio, allow Gradle to sync, then run the **app** configuration on an emulator or Android device.

With Gradle installed, build a debug APK from the repository root:

    gradle assembleDebug

The APK is written under **app/build/outputs/apk/debug/**.

## Project status

This repository contains Android source code and UI flows. A public release or live service endpoint has not been verified, so this README describes the project as a prototype.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md) for local build and pull request guidance. No license file is currently present; add a license before inviting reuse or redistribution.

