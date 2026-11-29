<div align="center">
   <img src="assets/banner.png" alt="H RIDE" width="100%">
 </div>
 <h1 align="center">H RIDE</h1>
 <p align="center">
   <b>A privacy-first Android cycling computer and ride-tracking companion, built for the handlebar.</b><br>
   Real-time speed and G-force · live elevation profile · dual satellite/topographic maps · local-first ride history · fluid glass-inspired UI
 </p>
 <p align="center">
   <a href="https://github.com/fastHU/H-RIDE/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/fastHU/H-RIDE?style=for-the-badge&label=Release&color=F5F1E8&labelColor=1A1A1A"></a>
   <a href="https://github.com/fastHU/H-RIDE/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/fastHU/H-RIDE/total?style=for-the-badge&label=Downloads&color=F5F1E8&labelColor=1A1A1A"></a>
   <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/fastHU/H-RIDE?style=for-the-badge&label=License&color=F5F1E8&labelColor=1A1A1A"></a>
   <a href="https://github.com/fastHU/H-RIDE/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/fastHU/H-RIDE?style=for-the-badge&label=Stars&color=F5F1E8&labelColor=1A1A1A"></a>
   <img alt="Platform" src="https://img.shields.io/badge/Android-8.0%2B-F5F1E8?style=for-the-badge&labelColor=1A1A1A&logo=android&logoColor=white">
   <a href="app/"><img alt="Code" src="https://img.shields.io/badge/Kotlin-Jetpack_Compose-F5F1E8?style=for-the-badge&labelColor=1A1A1A&logo=kotlin&logoColor=white"></a>
   <a href="https://github.com/fastHU/H-RIDE/issues"><img alt="Issues" src="https://img.shields.io/github/issues/fastHU/H-RIDE?style=for-the-badge&label=Issues&color=F5F1E8&labelColor=1A1A1A"></a>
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
 The current v7.7 visual direction uses a warm cream background with near-black linework. App surfaces follow a liquid-glass language: soft edge highlights, subtle rim reflections, and clean Compose layering keep the interface readable in sunlight and on night rides.
 <div align="center">
   <img src="assets/app-preview.png" alt="H RIDE interface preview" width="100%" style="border-radius: 12px; margin: 24px 0 28px 0;">
 </div>
 <div align="center">
   <img src="assets/social-preview.png" alt="H RIDE social preview" width="70%" style="border-radius: 12px; margin: 0 0 24px 0;">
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
