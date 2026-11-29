<div align="center">
  <img src="assets/banner.png" alt="H RIDE" width="100%">
</div>

<h1 align="center">H RIDE</h1>

<p align="center">
  <b>A privacy-first Android cycling computer and ride-tracking companion, built for the handlebar.</b><br>
  Real-time speed and G-force · live elevation profile · dual satellite/topographic maps · local-first ride history · fluid glass-inspired UI
</p>

<p align="center">
  <a href="https://github.com/fastHU/H-RIDE/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/fastHU/H-RIDE?style=for-the-badge&label=Release&color=FFC400&labelColor=1A1A1A"></a>
  <a href="https://github.com/fastHU/H-RIDE/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/fastHU/H-RIDE/total?style=for-the-badge&label=Downloads&color=FFC400&labelColor=1A1A1A"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/fastHU/H-RIDE?style=for-the-badge&label=License&color=FFC400&labelColor=1A1A1A"></a>
  <a href="https://github.com/fastHU/H-RIDE/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/fastHU/H-RIDE?style=for-the-badge&label=Stars&color=FFC400&labelColor=1A1A1A"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Android-8.0%2B-FFC400?style=for-the-badge&labelColor=1A1A1A&logo=android&logoColor=white">
  <a href="app/"><img alt="Code" src="https://img.shields.io/badge/Kotlin-Jetpack_Compose-FFC400?style=for-the-badge&labelColor=1A1A1A&logo=kotlin&logoColor=white"></a>
  <a href="https://github.com/fastHU/H-RIDE/issues"><img alt="Issues" src="https://img.shields.io/github/issues/fastHU/H-RIDE?style=for-the-badge&label=Issues&color=FFC400&labelColor=1A1A1A"></a>
</p>

<p align="center">
  <b>English</b> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.ja-JP.md">日本語</a> ·
  <a href="README.ko-KR.md">한국어</a> ·
  <a href="README.es-ES.md">Español</a> ·
  <a href="README.ru-RU.md">Русский</a>
</p>

---

## 👋 What is H RIDE?

**H RIDE** turns an Android phone into a compact cycling cockpit: mount it on the handlebar or stem, start the ride, and glance at the telemetry that matters — speed, acceleration load, distance, altitude, climb, and track position on dual-engine maps.

The interface uses a restrained outdoor-friendly palette and clean Compose surfaces rather than flashy neon styling. Readability stays the priority in direct sunlight and on night rides.

<div align="center">
  <img src="assets/app-preview.png" alt="H RIDE interface preview" width="100%" style="border-radius: 12px; margin: 16px 0;">
</div>

<div align="center">
  <img src="assets/social-preview.png" alt="H RIDE social preview" width="70%" style="border-radius: 12px; margin: 0 0 16px 0;">
</div>

### Privacy by design

H RIDE keeps ride history on the device. Records are stored through the local app repository as a JSON file in app-private storage; the repository source shows no built-in cloud account, remote sync, telemetry upload, or ride-data analytics service.

| Privacy point | What H RIDE does |
|---|---|
| Ride records | Saved locally in app-private files; no account or login required. |
| Map tiles | Map imagery is fetched for display; offline disk caching is used by the map implementation. |
| Sensors | Motion and location data are used on-device for ride speed, G-force, altitude, and heading. |
| No subscription | The open-source project does not add a paid account or locked-data layer. |

> **v7.7.0+ note:** Since v7.7.0, H RIDE ships as a compilable pure Kotlin + Jetpack Compose project under `app/`. The legacy v1.0.0 decompiled archive remains in [`decompiled/`](decompiled/) for reference.

> **UI language:** Current builds use a Simplified Chinese interface; English UI localization remains on the roadmap.

---

## ✨ Features

| | Feature | Description |
|:--:|---|---|
| ⚡ | **Real-time speedometer** | Responsive GPS speed readout with gradient arc, moving average, and maximum speed in km/h. |
| 🌀 | **G-force radar** | Multi-axis acceleration and cornering load from device motion sensors for braking, sprinting, and descent feedback. |
| 🛰️ | **Dual-engine mapping** | Toggle between OpenStreetMap vector terrain and ArcGIS World Imagery satellite imagery, with offline caching. |
| 🧭 | **Directional heading puck** | Heading arrow, speed-reactive pulse wave, and GPS accuracy halo. |
| ⛰️ | **Live elevation profile** | Ride altitude curve with slope percentage and cumulative climb/descent. |
| 🔧 | **Tire-pressure calculator** | Front/rear PSI and Bar based on rider weight, bike weight, tire width, casing, and terrain/road condition, with separate MTB and road models. |
| 🎨 | **Theme and HEX/RGB color controls** | Outdoor palettes plus direct HEX entry and RGB slider adjustments. |
| 🖼️ | **Cover photo cropper** | 2D gesture pinch-zoom and pan cropper for profile backgrounds, with long-press reset protection. |
| 📊 | **Ride history and statistics** | Session logs, total elevation gain, average speed, maximum speed, altitude range, and track points. |
| 🌙 | **Foreground recording service** | An Android foreground service keeps tracking active with the screen off or the app in the background. |
| 🍏 | **Fluid Compose surfaces** | Spring-physics navigation dock, drag gesture tracking, and interactive touch feedback implemented with Jetpack Compose. |

---

## 📂 Source code and project structure

The full compilable Kotlin + Jetpack Compose source tree is included:

```text
H-RIDE/
├── app/
│   ├── build.gradle.kts                 # Dependencies and compile SDK configuration
│   ├── proguard-rules.pro               # Release optimization rules
│   └── src/main/
│       ├── AndroidManifest.xml           # Permissions and foreground service declaration
│       ├── java/com/liquidvelo/app/
│       │   ├── MainActivity.kt         # App container and Compose navigation coordinator
│       │   ├── data/                    # Location, sensor, and local ride repository
│       │   ├── model/                    # Ride record, track point, profile, tire-pressure models
│       │   ├── service/                 # Foreground ride-tracking service
│       │   ├── theme/                    # Color, glass surface, typography, and theme
│       │   └── ui/
│       │       ├── components/           # Dock, speed dial, elevation chart, G-force radar, cropper, buttons
│       │       └── screens/             # Map, active ride, history, tools, profile screens
│       └── res/                         # Vector icons, themes, and string resources
├── assets/                              # Banner, app icon, preview, and social preview images
├── decompiled/                          # Historical legacy v1.0.0 reference archive
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew / gradlew.bat
├── gradle/wrapper/
└── README.md
```

---

## 📥 Download and verification

Release APKs are available on the [Releases page](https://github.com/fastHU/H-RIDE/releases).

| Version | File | Size | SHA-256 |
|---|---|---|---|
| **v7.7.0** (latest) | `H_RIDE.apk` | ~15.3 MiB | `824e2d64cc9b6083339b50d4da7b61443015ba0086a329eacee288c8c9bc70c2` |
| **v1.0.0** (legacy) | `H-RIDE-v1.0.0.apk` | ~17.1 MiB | `e8a5df497ba00f605bc6b3943e68b8ad10011dbb20457455a68214ec9bb34b76` |

> **Signing note:** The v7.7.0 APK is signed with the standard Android debug key (`CN=Android Debug`) and marked `debuggable`. It is intended for sideloading and testing, not a Play Store production build. v1.0.0 was signed with the original H RIDE release key.

> **Upgrading from v1.0.0:** v7.7.0 uses application ID `com.liquidvelo.app`; v1.0.0 used `com.aistudio.summitpath.mtb`. The two can be installed side by side, but ride data is not migrated automatically.

### Verify checksum

```bash
# macOS / Linux
shasum -a 256 H_RIDE.apk

# Windows PowerShell
Get-FileHash H_RIDE.apk -Algorithm SHA256
```

---

## 🚀 Build and installation

### Requirements

- Android Studio Hedgehog (2023.1.1) or newer
- JDK 17
- Target SDK: Android 14 (API 34) · Min SDK: Android 8.0 (API 26)

### Build from source

The repository includes the Gradle wrapper (Gradle 8.2); the first run downloads the distribution automatically.

```bash
git clone https://github.com/fastHU/H-RIDE.git
cd H-RIDE
./gradlew assembleRelease
```

### Install via ADB

```bash
adb install -r H_RIDE.apk
```

---

## 🔐 Permissions and data handling

| Permission | Purpose |
|---|---|
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Real-time GPS speed, distance, altitude, and heading. |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_LOCATION` | Continued ride recording when the screen is off or the app is backgrounded. |
| `POST_NOTIFICATIONS` | Persistent tracking notification required by Android. |
| `INTERNET` / `ACCESS_NETWORK_STATE` | Fetch OpenStreetMap and ArcGIS map tiles for display. |
| Motion sensors | Live G-force and acceleration from the device accelerometer. |
| `HIGH_SAMPLING_RATE_SENSORS` | High-rate sensor sampling for the live G-force radar. |
| `WAKE_LOCK` | Keep the CPU awake during long recordings. |
| `VIBRATE` | Haptic feedback for controls and alerts. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Ask to bypass aggressive battery savers during long rides. |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` | Select and crop a profile cover photo on Android 13+. |

Ride fields stored locally include session ID, title, start/end time, duration, distance, average and maximum speed, elevation gain, altitude range, maximum/average G-force, and track points with latitude, longitude, altitude, speed, timestamp, and motion components.

---

## 🗺️ Roadmap

- [x] First public release (`v1.0.0`)
- [x] Full Kotlin + Jetpack Compose rewrite with compilable source (`v7.7.0`)
- [x] Fluid navigation dock with gesture dragging and spring physics
- [x] ArcGIS satellite imagery and OSM vector dual mapping
- [x] Live elevation chart and slope percentage display
- [x] Ride history logs and activity metrics
- [x] Professional tire-pressure calculator
- [x] Outdoor anti-glare palettes and custom HEX/RGB color controls
- [ ] English UI localization
- [ ] Reproducible release-signed builds / CI
- [ ] GPX track export and import
- [ ] Bluetooth LE cadence and heart-rate sensor pairing

---

## 📄 License

Released under the [MIT License](LICENSE) © 2026 fastHU.

---

<div align="center">
  <img src="assets/icon.png" alt="H RIDE" width="72">
  <br><br>
  <sub>Crafted for riders, by riders. 🚴‍♂️💨</sub>
</div>
