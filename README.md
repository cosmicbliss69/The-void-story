# Void & Nova — Mobile App (Capacitor)

Everything is already wired up—your 10-chapter, 150-page illustrated storybook is in `www/index.html`.

## Prerequisites
- [Node.js](https://nodejs.org/) (LTS)
- **Android:** [Android Studio](https://developer.android.com/studio)
- **iOS (Mac only):** [Xcode](https://developer.apple.com/xcode/)

## Build & Run
Open a terminal inside this folder and run:

### Android
```bash
npm install
npx cap add android
npx cap sync
npx cap open android
```
Then click **Run** (▶) in Android Studio to launch on your phone or emulator, or go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

### iOS (Mac)
```bash
npm install
npx cap add ios
npx cap sync
npx cap open ios
```
Then select your iPhone/Simulator in Xcode and press **Run** (▶).
