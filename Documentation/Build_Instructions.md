# WeatherNow — Release Build Instructions

**App Name:** WeatherNow  
**Version:** `1.1.0+2` (`versionName: "1.1.0"`, `versionCode: 2`)  
**Package / Application ID:** `com.virtualworks.weather.weather_app`

---

## 1. Prerequisites

- Flutter SDK (tested with Flutter `3.47.8`, Dart `3.13.7`)
- Android SDK & Java 17 (Android Studio JBR)
- Release signing keystore configured via `android/key.properties` (excluded from Git)

---

## 2. Pre-Build Verification

Run clean dependency resolution, static analysis, and automated tests before building release artifacts:

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
```

---

## 3. Release Build Commands

### Build Signed Release APK
```bash
flutter build apk --release
```
- **Output Path:** `build/app/outputs/flutter-apk/app-release.apk`

### Build Signed Release Android App Bundle (AAB)
```bash
flutter build appbundle --release
```
- **Output Path:** `build/app/outputs/bundle/release/app-release.aab`

---

## 4. Installing the Release APK on a Device or Emulator

```bash
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

---

## 5. Signing Configuration & Backup Warning

- Release signing is configured in `android/app/build.gradle.kts` to read `android/key.properties`.
- `.gitignore` excludes `*.jks`, `*.keystore`, `key.properties`, and `android/key.properties` so signing credentials are never committed to Git.
- **Important Backup Warning:** Keep a secure offline backup of your release keystore (`weathernow-release.jks`) and its credentials. If the keystore is lost, you will not be able to publish updates to the same Application ID on Google Play. **Never commit keystores or `key.properties` to GitHub.**
