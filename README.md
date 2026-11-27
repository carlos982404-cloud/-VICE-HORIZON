# VICE HORIZON — Android Studio project

This is an Android wrapper project for the VICE HORIZON mobile 3D game prototype.
It loads the included game from `app/src/main/assets/index.html` inside Android WebView.

## Build an APK

1. Install **Android Studio** on a computer.
2. Extract this ZIP.
3. In Android Studio, choose **Open** and select the `VICE_HORIZON_Android` folder.
4. Allow Gradle sync. Install Android SDK Platform 35 if Android Studio asks.
5. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. When the build finishes, use **locate** in the notification to find the APK.
   Expected debug APK path:
   `app/build/outputs/apk/debug/app-debug.apk`
7. Transfer the APK to your Oppo Reno 5F, open it, and allow installation from that source if Android asks.

## Device target

- Minimum Android: 6.0 (API 23)
- Target / compile SDK: 35
- Orientation: landscape
- Package: `com.vicehorizon.game`

## Notes

- The game uses Three.js from a public CDN, so the first launch needs an internet connection.
- This ZIP is the Android Studio source project, **not a precompiled APK**.
- For a signed release APK, configure a release signing key in Android Studio before distributing.
- The game is an original GTA-inspired prototype, not a copy of Rockstar assets or code.
