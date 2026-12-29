# Android-App

The Android app opens `app/src/main/assets/index.html` in a hardware-accelerated,
fullscreen WebView. The HTML is copied from the repository's original game file.

## Build an APK

Install JDK 17, Gradle 8.9, and Android SDK Platform 35, then run:

```sh
gradle :app:assembleDebug
```

The debug APK is written to
`app/build/outputs/apk/debug/app-debug.apk`.

The game loads Tailwind CSS, Three.js, and the Inter font from their HTTPS CDNs,
so an internet connection is required. WebXR headset mode is not available in
the Android WebView; the regular touch-controlled game is supported.
