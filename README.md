# Ruang Game Edisi JKT48

Android WebView game with online rooms for Ular Tangga, using Firebase
Authentication (anonymous) and Cloud Firestore.

## Firebase setup

The web app is configured for the `gelut-game` Firebase project used by the
login demo. In Firebase Console:

1. Enable **Authentication → Sign-in method → Anonymous**.
2. Create a **Cloud Firestore** database.
3. Publish the rules from [`firestore.rules`](firestore.rules).
4. Add the deployed web app's host to Authentication's authorized domains if
   Firebase rejects sign-in from that domain.

Room creation, room joining, turn validation, and chat require an authenticated
Firestore connection. Online play currently supports **Ular Tangga**; Ludo
remains local multiplayer/bot play.

## Build

Run `gradle assembleDebug` with Android SDK and Gradle 8.7 available. The
workflow in `.github/workflows/build.yml` builds and publishes the APK.
