# Waktu Solat & Quran (Android)

A modern, lightweight Android utility app built with **Kotlin** and **Jetpack Compose** featuring automatic **JAKIM e-Solat** prayer times (with global regional fallback outside Malaysia), a live **Qibla compass**, and a **PDF Al-Quran reader** with bookmarks and one-tap Mushaf download.

---

## Features

### 1. Prayer Times (Home / Default Tab)
* **Malaysia (JAKIM e-Solat):** Automatically detects your GPS coordinates, maps them to the nearest official JAKIM zone across all **59 Malaysian zones** and fetches daily schedules directly from `e-solat.gov.my`.
* **Outside Malaysia:** When located or searching outside Malaysia, automatically queries the AlAdhan API without forcing a fixed calculation method so the local regional authority for that location is used.
* **Manual Override:** Switch between **Auto GPS**, a searchable list of all **JAKIM zones**, or any **International City**.
* **Home Screen Widget (`4×2`):** Displays the active location/zone, next upcoming prayer, and all five daily fard prayer times (`Subuh`, `Zohor`, `Asar`, `Maghrib`, `Isyak`).
* **Exact Prayer Notifications:** Schedules exact alarms for each prayer with an **ON/OFF** toggle.

### 2. Qibla Direction (Tab 2)
* Real-time magnetic compass powered by `TYPE_ROTATION_VECTOR` (with accelerometer + magnetometer fallback).
* Calculates the great-circle bearing toward the Kaaba (`21.4225° N, 39.8262° E`) from your active GPS or selected location and highlights green when aligned within `4°`.

### 3. Al-Quran PDF Reader (Tab 3)
* **Local PDF Picker:** Open any Mushaf PDF from internal storage, Downloads, or SD card via Android's Storage Access Framework (`OpenDocument`) with persistent URI permissions.
* **Built-In Mushaf Download:** If no PDF is selected yet, download the English Quran PDF directly inside the app (`pdfquran.com`) into private app storage.
* **Smooth Vertical Reading:** Continuous single-finger vertical scrolling with two-finger pinch-to-zoom, pan, **Up/Down** controls, and a quick **Jump to Page** dialog.
* **Bookmarks & Resume:** Save and manage multiple page bookmarks (`Page N` badge indicator) and automatically resume from your last read page.

---

## Tech Stack

* **Language:** Kotlin 2.0
* **UI:** Jetpack Compose (Material 3)
* **Architecture:** MVVM (`ViewModel` + `StateFlow`), Coroutines
* **APIs & Services:**
  * JAKIM e-Solat API (`e-solat.gov.my`)
  * AlAdhan Prayer Times API (`api.aladhan.com`)
  * Google Play Services Location (`FusedLocationProviderClient`)
  * Android `PdfRenderer`, `AppWidgetProvider`, `AlarmManager`, and `FileProvider`
* **Build System:** Gradle 8.9 (Kotlin DSL), Android SDK 35 (`minSdk 26`)

---

## Building the APK

### Option A: Automated Build via GitHub Actions (Recommended)
This repository includes `.github/workflows/build-apk.yml`, which automatically builds a debug APK on push to `main`/`master` or via manual workflow dispatch:

1. Go to the **Actions** tab in your GitHub repository.
2. Select **Build Android APK** and click **Run workflow** (or push a commit).
3. Once completed, download the **`PrayerQiblaQuran-APK`** artifact containing `PrayerQiblaQuran-debug.apk`.

### Option B: Local Build with Android Studio / CLI
1. Clone or extract the `PrayerQiblaQuranApp` project directory.
2. Open the folder in **Android Studio** (or navigate to `PrayerQiblaQuranApp/` in a terminal).
3. Run:
   ```bash
   ./gradlew assembleDebug
   ```
4. Locate the generated APK at:
   ```text
   app/build/outputs/apk/debug/app-debug.apk
   ```

---

## Permissions Used

| Permission | Purpose |
| :--- | :--- |
| `INTERNET` | Fetch JAKIM/AlAdhan prayer schedules and optional Quran PDF download |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Auto-detect JAKIM zone or international coordinates and Qibla bearing |
| `POST_NOTIFICATIONS` | Display prayer time alerts on Android 13+ |
| `SCHEDULE_EXACT_ALARM` | Trigger prayer notifications at exact prayer times |
| `RECEIVE_BOOT_COMPLETED` | Restore scheduled prayer alarms after device restart |
