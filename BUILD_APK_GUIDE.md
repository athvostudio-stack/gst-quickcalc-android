# GST QuickCalc — Android APK Build Guide

Package ID: `com.atharv.gstquickcalc`
Version: `1.0.0` (code `1`)
AdMob Enabled: `Yes`

---

## Option 1: Build APK in the Cloud (No Android Studio Needed — 2 Minutes)

This package includes a ready-to-run GitHub Actions workflow (`.github/workflows/build-apk.yml`).

1. Create a new repository on GitHub (free).
2. Extract this ZIP and upload all files (including the `.github` folder) to your repository.
3. Open the **Actions** tab in GitHub — the **Build Android APK** workflow runs automatically.
4. Once green (~2 minutes), open the workflow run and download **app-debug.apk** under **Artifacts**.
5. Transfer the `.apk` to your Android phone and tap to install.

---

## Option 2: Build Locally with Android Studio

Requirements: Node.js 18+ and Android Studio (with Android SDK + Java 21).

```bash
npm install
npm run android:init
npm run android:open
```

Inside Android Studio:
- For testing on your phone: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
- For Google Play Store: **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)**

---

## Option 3: Instant APK via PWABuilder (Zero Code)

Open the live hosted URL of GST QuickCalc in **https://www.pwabuilder.com**, click **Package for Stores → Android**, and download the signed TWA `.apk` and `.aab` bundle directly.

---

## AdMob Production Checklist

Before publishing to Google Play, replace the default Google test IDs in `scripts/configure-android.mjs` (AdMob App ID) and `www/index.html` (Banner Ad Unit ID) with your real AdMob IDs from https://admob.google.com.
