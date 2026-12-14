# Ruang Game Edisi JKT48

Android WebView game with online rooms for Ular Tangga, using Firebase
Authentication (anonymous) and Realtime Database.

## Firebase setup

The app is configured for the `gelut-game-1b923` Firebase project. In Firebase
Console:

1. Enable **Authentication → Sign-in method → Anonymous**.
2. Create a **Realtime Database** in the `asia-southeast1` region.
3. Open **Realtime Database → Rules** and publish [`database.rules.json`](database.rules.json).
4. Add the deployed web app's host to Authentication's authorized domains if
   Firebase rejects sign-in from that domain.

Room creation, joining, turns, and chat require authenticated Realtime Database
access. Online play currently supports **Ular Tangga**; Ludo remains local
multiplayer/bot play.

## Build

Run `gradle assembleDebug` with Android SDK and Gradle 8.7 available. The
workflow in `.github/workflows/build.yml` builds and publishes the APK.
