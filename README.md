# My HTML App — Android WebView APK Project

This project wraps your local HTML files inside a native Android `WebView` application.
On launch, `MainActivity` opens `file:///android_asset/index.html` and handles clicks to other local `.html` files directly inside the app.

## Bundled HTML & Asset Files
- `app/src/main/assets/index.html`
- `app/src/main/assets/styles.css`
- `app/src/main/assets/al-faatiha.html`

## How to Build the APK File

### Option 1: Android Studio (Recommended)
1. Extract this ZIP archive.
2. Open **Android Studio** and select **Open** -> choose the extracted folder.
3. Wait for Gradle Sync to finish.
4. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Find your APK at: `app/build/outputs/apk/debug/app-debug.apk`.

### Option 2: Command Line (Gradle)
If Gradle and the Android SDK are installed on your machine:
```bash
gradle assembleDebug
```
To install directly onto a connected Android phone via USB debugging:
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Option 3: GitHub Actions (No Local Install Required)
1. Upload this extracted project to a GitHub repository.
2. Open the **Actions** tab and run **Build Android APK** (or push to `main`).
3. Download `app-debug-apk` from the workflow artifacts.
