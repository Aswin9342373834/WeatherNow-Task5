# WeatherNow — Google Play Store Listing Draft

> **Status**: Draft prepared for VirtualWorks Internship Task 5 (not published on Google Play).

---

## App Metadata

| Field | Value |
| :--- | :--- |
| **App Name** (10 / 30 chars) | `WeatherNow` |
| **Short Description** (70 / 80 chars) | `Live forecasts, 5-day outlook, city search, and offline weather cache.` |
| **Category** | `Weather` |
| **Package / Application ID** | `com.virtualworks.weather.weather_app` |
| **Version** | `1.1.0` (`versionCode: 2` / `1.1.0+2`) |
| **GitHub Repository** | https://github.com/Aswin9342373834/Weather-App |
| **Contact Email** | aswinmuthaiya43@gmail.com |

---

## Full Description (1,203 / 4,000 chars)

WeatherNow delivers fast, accurate local and global weather forecasts in a clean Material 3 interface powered by the Open-Meteo API.

**Key Features:**
- **Current Weather Dashboard**: View real-time temperature (°C), feels-like temperature (°C), humidity (%), wind speed (km/h), weather condition, today's date, and last updated time.
- **5-Day Daily Forecast**: Plan ahead with a 5-day outlook showing daily weather icons, condition descriptions, and minimum/maximum temperatures.
- **Worldwide City Search**: Search cities globally by name using Open-Meteo Geocoding, with clear handling for empty queries and unmatched city names.
- **Optional Device Location**: Fetch weather for your current GPS coordinates with polite permission handling—manual city search always remains available.
- **Offline Weather Cache**: Automatically saves your last selected city and latest weather response locally so you can view cached forecasts with an Offline indicator even without internet access.
- **Reliable Error Recovery**: Handles timeouts and connection errors gracefully with a one-tap Retry button.

**Who It Is For:**
Anyone looking for a lightweight, ad-free, no-account weather app with clear forecasts and reliable offline support.

---

## Store Graphic Assets

- **Play Store Icon (512 × 512 px)**: [play_store_icon.png](../assets/icon/play_store_icon.png)
- **Feature Graphic (1024 × 500 px)**: [feature_graphic.png](../assets/icon/feature_graphic.png)

---

## Screenshots (4)

| # | Screen | File | Caption |
| :---: | :--- | :--- | :--- |
| 1 | Weather Dashboard | [01_dashboard_pixel9pro.png](../screenshots/store/01_dashboard_pixel9pro.png) | Current temperature, feels-like, humidity, wind speed, and 5-day preview (`Pixel_9_Pro`). |
| 2 | 5-Day Forecast | [02_five_day_forecast.png](../screenshots/store/02_five_day_forecast.png) | Detailed 5-day daily outlook with min/max temperatures and WMO icons (`Pixel_9_Pro`). |
| 3 | City Search | [03_city_search.png](../screenshots/store/03_city_search.png) | Worldwide city search powered by Open-Meteo Geocoding API (`Pixel_9_Pro`). |
| 4 | Offline Cached Weather | [04_offline_cached_compact.png](../screenshots/store/04_offline_cached_compact.png) | Cached weather displayed with Offline badge and retry banner (`Compact_Phone`). |

---

## Privacy Note Summary

To show the weather, WeatherNow sends the city name you search for (or, if you grant permission, your device latitude and longitude) to the Open-Meteo weather and geocoding APIs. WeatherNow saves your last selected city, last successful weather response, and update timestamp locally on your phone using `SharedPreferences` so the app works offline. It does not require an account, does not contain ads or analytics, and does not share your data with any other third parties. Uninstalling the app or clearing app storage deletes all locally cached data.

---

## Tested Devices

| Device / Emulator | Screen Size | Android Version | Problems Found and Fixed |
| :--- | :--- | :--- | :--- |
| `Pixel_9_Pro` (Emulator) | `1280 × 2856 px` | Android 17.0 (API 37) | None — dashboard, search, 5-day forecast, offline cache, error/retry, and location permissions all passed. |
| `Compact_Phone` (Pixel 4a Emulator) | `1080 × 2340 px` (`440 dpi`) | Android 17.0 (API 37) | None — responsive portrait layout, search, forecast, and offline cache verified with zero overflow. |
