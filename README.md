# 🕌 Waktu Solat & Quran (Android)

A modern, lightweight Android utility app built with **Kotlin** and **Jetpack Compose**, featuring automatic **JAKIM e-Solat** prayer times, a live **Qibla compass 🧭**, and a built-in **Al-Quran PDF reader 📖** with bookmarks and one-tap Mushaf download.

Designed for a seamless experience, the app supports Malaysian prayer schedules with intelligent international fallback, accurate Qibla navigation, and convenient Quran reading in one place.

---

## ✨ Features

### 🕋 1. Prayer Times (Home / Default Tab)

- **🇲🇾 Malaysia (JAKIM e-Solat):** Automatically detects your GPS coordinates, identifies the nearest official JAKIM zone across all **59 Malaysian zones**, and retrieves daily prayer schedules directly from `e-solat.gov.my`.

- **🌍 International Support:** When located in or searching for locations outside Malaysia, the app automatically queries the AlAdhan API without enforcing a fixed calculation method, allowing the appropriate regional calculation method to be used.

- **📍 Manual Location Override:** Easily switch between:
  - **Auto GPS** for automatic location detection.
  - **JAKIM Zones** with a searchable list of all Malaysian prayer zones.
  - **International Cities** for worldwide prayer schedules.

- **📱 Home Screen Widget (`4×2`):** Displays essential prayer information at a glance:
  - Active location or JAKIM zone.
  - Next upcoming prayer.
  - All five daily fard prayer times: **Subuh, Zohor, Asar, Maghrib, and Isyak**.

- **🔔 Prayer Notifications:** Schedules exact alarms for each prayer, with a convenient **ON/OFF** toggle to manage notifications.

### 🧭 2. Qibla Direction (Tab 2)

- **Real-Time Compass:** Uses Android's `TYPE_ROTATION_VECTOR` sensor, with accelerometer and magnetometer fallback for broader device compatibility.

- **Accurate Qibla Bearing:** Calculates the great-circle direction toward the Kaaba at **21.4225° N, 39.8262° E**, based on your active GPS coordinates or selected location.

- **Alignment Indicator:** The compass highlights **green** when the device is aligned within **4°** of the calculated Qibla direction.

### 📖 3. Al-Quran PDF Reader (Tab 3)

- **📂 Local PDF Support:** Open any Mushaf PDF from internal storage, Downloads, or an SD card using Android's Storage Access Framework (`OpenDocument`), with persistent URI permissions.

- **Built-In Mushaf Download:** If no PDF has been selected, download an English Quran PDF directly within the app from `pdfquran.com`. The downloaded file is stored securely in private app storage.

- **📜 Smooth Reading Experience:**
  - Continuous vertical scrolling with a single finger.
  - Two-finger pinch-to-zoom and panning.
  - Dedicated **Up/Down** navigation controls.
  - Quick **Jump to Page** dialog.

- **🔖 Bookmarks & Reading Progress:**
  - Create and manage multiple page bookmarks.
  - Identify bookmarked pages through a **Page N** badge indicator.
  - Automatically resume reading from the last viewed page.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Language** | Kotlin 2.0 |
| **UI Framework** | Jetpack Compose (Material 3) |
| **Architecture** | MVVM (`ViewModel` + `StateFlow`) |
| **Asynchronous Operations** | Kotlin Coroutines |
| **Prayer Times (Malaysia)** | JAKIM e-Solat API (`e-solat.gov.my`) |
| **Prayer Times (International)** | AlAdhan API (`api.aladhan.com`) |
| **Location Services** | Google Play Services (`FusedLocationProviderClient`) |
| **PDF Rendering** | Android `PdfRenderer` |
| **Home Screen Widget** | Android `AppWidgetProvider` |
| **Notifications & Alarms** | Android `AlarmManager` |
| **File Sharing** | Android `FileProvider` |
| **Build System** | Gradle 8.9 (Kotlin DSL) |
| **Android SDK** | Target SDK 35 / Minimum SDK 26 |

---

## 📦 Building the APK

The application can be built automatically through **GitHub Actions** or locally using **Android Studio / Gradle**.

### 🚀 Option A: Automated Build via GitHub Actions (Recommended)

The repository includes a GitHub Actions workflow:

`.github/workflows/build-apk.yml`

This workflow automatically builds a debug APK when changes are pushed to the `main` or `master` branch. Manual builds are also supported through workflow dispatch.

**Steps:**

1. Open the **Actions** tab in your GitHub repository.
2. Select **Build Android APK**.
3. Click **Run workflow**, or push a new commit to trigger the build automatically.
4. Wait for the workflow to complete successfully.
5. Download the **`PrayerQiblaQuran-APK`** artifact.

The artifact contains:

**`PrayerQiblaQuran-debug.apk`**

### 💻 Option B: Local Build with Android Studio / CLI

**Steps:**

1. Clone or extract the `PrayerQiblaQuranApp` project directory.
2. Open the project in **Android Studio**, or navigate to `PrayerQiblaQuranApp/` using a terminal.
3. Execute the following command:

   `./gradlew assembleDebug`

4. Once the build completes, locate the generated APK at:

   `app/build/outputs/apk/debug/app-debug.apk`

---

## 🔐 Permissions Used

The application requests the following Android permissions to support its core functionality.

| Permission | Purpose |
| :--- | :--- |
| `INTERNET` | Retrieve JAKIM/AlAdhan prayer schedules and download the optional Quran PDF. |
| `ACCESS_FINE_LOCATION` | Determine precise GPS coordinates for prayer zone detection and Qibla calculations. |
| `ACCESS_COARSE_LOCATION` | Provide approximate location access when precise location is unavailable. |
| `POST_NOTIFICATIONS` | Display prayer time notifications on Android 13 and newer. |
| `SCHEDULE_EXACT_ALARM` | Schedule prayer notifications at their designated times. |
| `RECEIVE_BOOT_COMPLETED` | Restore scheduled prayer alarms after a device restart. |

---

### 🌙 Waktu Solat & Quran

**Prayer times, Qibla direction, and Al-Quran reading, thoughtfully combined in one lightweight Android application.**
