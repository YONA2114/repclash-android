# REPCLASH — Android App (Capacitor)

Native Android app for [REPCLASH — AI Motion Fitness Battle Arena](https://repclash-eight.vercel.app), built with **Capacitor 9**.

## Direct APK Download
- **Latest APK (1-Click Download)**: [Download `REPCLASH.apk`](https://github.com/YONA2114/repclash-android/releases/latest/download/REPCLASH.apk)
- **In-Repo Copy**: [`REPCLASH.apk`](./REPCLASH.apk)
- **Releases Page**: [All Releases](https://github.com/YONA2114/repclash-android/releases)

## Links
- **Live Website**: [https://repclash-eight.vercel.app](https://repclash-eight.vercel.app)
- **Web App Repo**: [YONA2114/repclash](https://github.com/YONA2114/repclash)
- **Package ID**: `com.repclash.app`

## Features
- Full-screen native Android shell with dark Obsidian (`#09090B`) status & navigation bars
- Runtime **Camera permission** prompt for real-time **MediaPipe Pose** squat & sit-up tracking
- **Keep Screen On** (`FLAG_KEEP_SCREEN_ON`) so the display never sleeps mid-set
- Offline fallback retry card when launching without connectivity
- Live updates automatically from `https://repclash-eight.vercel.app`

## Building Locally (Android Studio)
1. Open `android/` in Android Studio and let Gradle sync.
2. Run **Build → Build Bundle(s) / APK(s) → Build APK(s)** or `./gradlew assembleDebug`.

## Note on Google Sign-In on Android
Google blocks standard OAuth inside embedded Android WebViews (`disallowed_useragent`).
- For instant Google Sign-In on Android, open [https://repclash-eight.vercel.app](https://repclash-eight.vercel.app) in Chrome and tap **Install App** (PWA).
- Inside the standalone APK, Guest battles, MediaPipe camera tracking, Train Lab, Challenges, and Global Leaderboard browsing work natively out of the box.
