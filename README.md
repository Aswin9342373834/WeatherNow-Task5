# WeatherNow — Task 5 Release Submission Package

**App Name:** WeatherNow  
**Version:** `1.1.0+2` (`versionName: "1.1.0"`, `versionCode: 2`)  
**Package / Application ID:** `com.virtualworks.weather.weather_app`  
**GitHub Repository:** https://github.com/Aswin9342373834/Weather-App  
**Contact Email:** aswinmuthaiya43@gmail.com

---

## 1. Project Overview

**WeatherNow** is a release-ready Material 3 Flutter weather application powered by the free Open-Meteo Geocoding and Forecast APIs. Built on top of the completed Task 4 Weather App, this Task 5 release package adds branded app identity, adaptive launcher icons, a native Android 12+ splash screen, signed release APK and AAB builds, multi-screen emulator verification, a Google Play Store listing draft, and an accurate privacy policy.

---

## 2. App Features

- **Live Current Weather Dashboard**: Displays city, region/country, current temperature (`°C`), feels-like temperature (`°C`), humidity (`%`), wind speed (`km/h`), WMO weather condition & icon, today's date, and last updated timestamp.
- **5-Day Forecast**: Daily outlook with weather icons, descriptions, and min/max temperatures.
- **Worldwide City Search**: Powered by Open-Meteo Geocoding API with empty-query protection and friendly "City not found" handling.
- **Optional Device Location**: Permission-aware GPS coordinate lookup using `geolocator`, with polite handling for denied and permanently denied states.
- **Offline Caching**: Persists the last selected city, weather payload, and update timestamp in `SharedPreferences` and displays an **Offline** badge and retry banner when disconnected.
- **Error Recovery**: Handles timeouts and network failures gracefully with a one-tap **Retry** button.

---

## 3. Technologies Used

- **Flutter & Dart**: Flutter `3.47.8`, Dart `3.13.7`, Material 3
- **Packages**: `http`, `geolocator`, `shared_preferences`, `intl`
- **Build & Asset Tools**: `flutter_launcher_icons`, `flutter_native_splash`
- **APIs**: Open-Meteo Forecast API & Open-Meteo Geocoding API (no API key required)

---

## 4. Device Testing Results

The signed release APK (`app-release.apk`) was installed and verified on two Android emulators of different screen sizes:

| Emulator | Screen Size | Density | Android Version | Results |
| :--- | :--- | :--- | :--- | :--- |
| `Pixel_9_Pro` | `1280 × 2856 px` | Standard | Android 17.0 (API 37) | All flows passed (dashboard, search, invalid city, 5-day forecast, offline cache, no-cache error, granted/denied location, launcher icon, splash screen). |
| `Compact_Phone` (`pixel_4a`) | `1080 × 2340 px` | `440 dpi` | Android 17.0 (API 37) | All flows passed with responsive portrait layout and zero overflow. |

Automated checks prior to release builds:
- `flutter analyze`: **No issues found!**
- `flutter test`: **17/17 tests passed!**

---

## 5. APK and AAB Details

- **Signed Release APK**: `APK/app-release.apk` (52,070,073 bytes / 49.7 MB)
- **Signed Release App Bundle**: `AAB/app-release.aab` (51,210,191 bytes / 48.8 MB)
- *(No keystore files or signing passwords are included in this package.)*

---

## 6. Folder Structure

```text
Task5_WeatherNow_Submission/
  APK/
    app-release.apk
  AAB/
    app-release.aab
  App_Icon/
    app_icon.png
    app_icon_foreground.png
    app_icon_background.png
    play_store_icon.png
    splash_logo.png
    feature_graphic.png
  Screenshots/
    01_dashboard_pixel9pro.png
    02_five_day_forecast.png
    03_city_search.png
    04_offline_cached_compact.png
  Documentation/
    Store_Listing.docx
    Store_Listing.md
    Privacy_Policy.docx
    Privacy_Policy.md
    Build_Instructions.md
  README.md
```

---

## 7. Build Instructions

See [Documentation/Build_Instructions.md](Documentation/Build_Instructions.md) for full prerequisites, signing notes, and commands:

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
flutter build apk --release
flutter build appbundle --release
```
