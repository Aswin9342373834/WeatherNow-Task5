# WeatherNow — Privacy Policy

**App Name:** WeatherNow  
**Version:** 1.1.0 (versionCode 2)  
**Package ID:** `com.virtualworks.weather.weather_app`  
**Contact Email:** aswinmuthaiya43@gmail.com  
**Effective Date:** December 25, 2026

---

## 1. Overview

WeatherNow is a weather forecast application for Android. This privacy policy explains what information the app accesses, how that information is used to retrieve weather data, what is stored locally on your device, and how you can control or delete your data.

---

## 2. Information Accessed by the App

WeatherNow accesses only the information needed to display weather forecasts:

- **City Search Queries**: When you type a city name into the Search City screen, that query text is used to look up matching cities. Empty queries are ignored locally without making a network request.
- **Optional Device Location**: When you tap the **Use current location** button, WeatherNow requests Android location permission (`ACCESS_COARSE_LOCATION` / `ACCESS_FINE_LOCATION` via `geolocator` with low accuracy) to read your device's latitude and longitude.
- **Network Access**: Uses Android `INTERNET` permission to fetch geocoding and forecast data from Open-Meteo.

WeatherNow does **not** require an account, login, name, email address, phone number, contacts, camera, or microphone access.

---

## 3. Data Sent to External Services (Open-Meteo)

To provide live weather and city search results, WeatherNow sends requests over HTTPS to the **Open-Meteo** APIs:

- **Geocoding Requests**: Your city search text is sent to `https://geocoding-api.open-meteo.com/v1/search` to retrieve matching city names, regions, countries, and coordinates.
- **Weather Forecast Requests**: The selected city's latitude and longitude—or, if you choose **Use current location** and grant permission, your device's latitude and longitude—are sent to `https://api.open-meteo.com/v1/forecast` to retrieve current conditions and the 5-day forecast.

WeatherNow does **not** include advertising SDKs, analytics trackers, or crash-reporting services, and does **not** share your data with any other external services.

---

## 4. Data Stored Locally on Your Device

WeatherNow uses Android `SharedPreferences` to store the following data **only on your device** so that the app works offline:

- `cached_city_v1`: The last selected city (name, coordinates, region/country, and timezone).
- `cached_weather_v1`: The last successful current weather and 5-day forecast payload.
- `cached_timestamp_v1`: The timestamp of the last successful weather update.

This locally cached data stays on your phone and is never uploaded to any developer server.

---

## 5. Optional Location Permission & How to Revoke It

- Location access is **completely optional**. If you deny or permanently deny location permission, WeatherNow handles it politely, does not repeatedly prompt you, and keeps manual city search fully available.
- You can revoke location permission at any time in Android:
  **Settings → Apps → WeatherNow → Permissions → Location → Don't allow**.

---

## 6. How to Delete Locally Stored Data

You can remove all locally cached city and weather data at any time by:

- Clearing app storage in Android: **Settings → Apps → WeatherNow → Storage & cache → Clear storage** (or **Clear data**), or
- Uninstalling **WeatherNow** from your device.

---

## 7. Contact

If you have any questions about this privacy policy or WeatherNow, please contact:

- **Email:** aswinmuthaiya43@gmail.com
- **Source Repository:** https://github.com/Aswin9342373834/Weather-App
