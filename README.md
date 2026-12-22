# REPCLASH — Android App (Capacitor)

Native Android wrapper for [REPCLASH — AI Motion Fitness Battle Arena](https://repclash-eight.vercel.app), built with **Capacitor**.

- **Web App Repo**: [YONA2114/repclash](https://github.com/YONA2114/repclash)
- **Live Backend / UI**: [https://repclash-eight.vercel.app](https://repclash-eight.vercel.app)
- **Package ID**: `com.repclash.app`

## Features
- Full-screen native Android shell with dark Obsidian (`#09090B`) status & navigation bars
- Runtime **Camera permission** prompt for real-time **MediaPipe Pose** squat & sit-up tracking
- **Keep Screen On** (`FLAG_KEEP_SCREEN_ON`) so the display never sleeps mid-set
- Offline fallback retry card when launching without connectivity
- Live updates automatically from `https://repclash-eight.vercel.app` (no APK rebuild needed for web/matchmaking changes)

## Download or Build the APK

### Option 1: GitHub Actions (No Local Setup)
Every push to `main` runs `.github/workflows/android-build.yml`, compiles the debug APK using Java 21 + Android SDK, and uploads **`REPCLASH-debug-apk`** under **Actions → latest workflow run → Artifacts**.

### Option 2: Android Studio
1. Open the `android/` folder in Android Studio.
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)** (or run `./gradlew assembleDebug` inside `android/`).

## Note on Google Sign-In on Android
Google blocks standard OAuth inside embedded Android WebViews (`disallowed_useragent`).
- To sign in with Google on Android right now with full native support, install **REPCLASH as a PWA** directly from Chrome (`https://repclash-eight.vercel.app` → Menu → **Install app** / **Add to Home screen**).
- Inside the standalone Capacitor APK, Guest battles, MediaPipe camera tracking, Train Lab, Challenges, and Global Leaderboard browsing work natively out of the box; adding Chrome Custom Tabs (`@capacitor/browser`) + an Android App Link (`com.repclash.app://auth/callback`) enables native Google Sign-In in the APK too.
