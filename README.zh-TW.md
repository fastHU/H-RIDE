<div align="center">
  <img src="assets/banner.png" alt="H RIDE" width="100%">
</div>

<h1 align="center">H RIDE</h1>

<p align="center">
  <b>隱私優先的 Android 騎行碼錶與騎乘記錄夥伴，專為車把場景打造。</b><br>
  即時速度與 G 力 · 即時海拔剖面 · 雙模衛星/地形地圖 · 本機騎乘歷史 · 玻璃質感流體介面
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
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <b>繁體中文</b> ·
  <a href="README.ja-JP.md">日本語</a> ·
  <a href="README.ko-KR.md">한국어</a> ·
  <a href="README.es-ES.md">Español</a> ·
  <a href="README.ru-RU.md">Русский</a>
</p>

---

## 👋 H RIDE 是什麼？

**H RIDE** 把 Android 手機變成緊湊的騎行座艙：固定在車把或把立上，開始騎行後，就能快速查看關鍵遙測資料——速度、加速度負載、距離、海拔、爬升，以及在雙模地圖上的軌跡位置。

介面採用克制、適合戶外閱讀的配色與乾淨的 Compose 畫面，不依賴浮誇霓虹風格；無論烈日直射還是夜間騎行，優先保證讀數清晰。

<div align="center">
  <img src="assets/app-preview.png" alt="H RIDE 介面預覽" width="100%" style="border-radius: 12px; margin: 16px 0;">
</div>

<div align="center">
  <img src="assets/social-preview.png" alt="H RIDE 社群預覽圖" width="70%" style="border-radius: 12px; margin: 0 0 16px 0;">
</div>

### 隱私優先設計

H RIDE 將騎乘歷史保存在本機。記錄透過本機應用倉庫以 JSON 檔案存入應用私有目錄；原始碼中沒有內建雲端帳號、遠端同步、遙測上傳或騎乘資料分析服務。

| 隱私要點 | H RIDE 的處理方式 |
|---|---|
| 騎乘記錄 | 保存在本機應用私有檔案中，無需帳號或登入。 |
| 地圖瓦片 | 地圖影像用於顯示；地圖實作使用離線磁碟快取。 |
| 感測器 | 位置與運動資料只在本機用於騎行速度、G 力、海拔與航向計算。 |
| 無訂閱 | 開源專案不加入付費帳號或資料鎖定層。 |

> **v7.7.0+ 說明：** 從 v7.7.0 開始，H RIDE 以可編譯的純 Kotlin + Jetpack Compose 工程形式提供，原始碼位於 `app/`。v1.0.0 的歷史反編譯封存保留在 [`decompiled/`](decompiled/) 供參考。

> **介面語言：** 目前安裝包使用繁體以外的簡體中文介面；英文介面本地化仍在路線圖中。

---

## ✨ 核心功能

| | 功能 | 說明 |
|:--:|---|---|
| ⚡ | **即時速度計** | GPS 速度即時顯示，搭配漸層圓弧、移動平均速度與最高速度（km/h）。 |
| 🌀 | **G 力雷達** | 透過裝置運動感測器展示多軸加速度與過彎負載，回饋煞車、衝刺與下坡狀態。 |
| 🛰️ | **雙模地圖引擎** | 在 OpenStreetMap 向量地形與 ArcGIS World Imagery 衛星影像之間切換，支援離線快取。 |
| 🧭 | **航向游標** | 航向箭頭、隨速度反應的脈衝波與 GPS 精度光暈。 |
| ⛰️ | **即時海拔剖面** | 騎行海拔曲線、坡度百分比與累計爬升/下降。 |
| 🔧 | **胎壓計算器** | 依騎士體重、整車重量、輪胎寬度、胎體類型與地形/路況計算前後輪 PSI 與 Bar，分別提供登山車與公路車模型。 |
| 🎨 | **主題與 HEX/RGB 顏色控制** | 戶外配色板，支援直接輸入 HEX 色值與 RGB 滑桿微調。 |
| 🖼️ | **封面照片裁剪** | 支援雙指縮放與平移的 2D 手勢裁剪器，用於個人背景，並帶長按重置保護。 |
| 📊 | **騎乘歷史與統計** | 行程日誌、累計爬升、平均速度、最高速度、海拔範圍與軌跡點。 |
| 🌙 | **前景記錄服務** | Android 前景服務在鎖屏或應用切到背景時持續記錄。 |
| 🍏 | **流體 Compose 介面** | 使用 Jetpack Compose 實作彈簧物理導航 Dock、拖曳手勢追蹤與互動觸感回饋。 |

---

## 📂 原始碼與工程結構

完整可編譯的 Kotlin + Jetpack Compose 原始碼樹已包含在倉庫中：

```text
H-RIDE/
├── app/
│   ├── build.gradle.kts                 # 依賴與編譯 SDK 設定
│   ├── proguard-rules.pro               # 發布最佳化規則
│   └── src/main/
│       ├── AndroidManifest.xml           # 權限與前景服務宣告
│       ├── java/com/liquidvelo/app/
│       │   ├── MainActivity.kt         # 應用容器與 Compose 導航協調器
│       │   ├── data/                    # 位置、感測器與本機騎行倉庫
│       │   ├── model/                   # 騎乘記錄、軌跡點、資料、胎壓模型
│       │   ├── service/                 # 前景騎行記錄服務
│       │   ├── theme/                   # 顏色、玻璃表面、排版與主題
│       │   └── ui/
│       │       ├── components/          # Dock、速度錶盤、海拔圖、G 力雷達、裁剪器、按鈕
│       │       └── screens/             # 地圖、進行中騎行、歷史、工具、個人資料頁面
│       └── res/                         # 向量圖示、主題與字串資源
├── assets/                              # 橫幅、應用圖示、預覽圖與社交預覽圖
├── decompiled/                          # 歷史 v1.0.0 反編譯參考封存
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew / gradlew.bat
├── gradle/wrapper/
└── README.zh-TW.md
```

---

## 📥 下載與校驗

安裝包可在 [Releases 頁面](https://github.com/fastHU/H-RIDE/releases) 取得。

| 版本 | 檔案 | 體積 | SHA-256 |
|---|---|---|---|
| **v7.7.0**（最新） | `H_RIDE.apk` | ~15.3 MiB | `824e2d64cc9b6083339b50d4da7b61443015ba0086a329eacee288c8c9bc70c2` |
| **v1.0.0**（歷史版） | `H-RIDE-v1.0.0.apk` | ~17.1 MiB | `e8a5df497ba00f605bc6b3943e68b8ad10011dbb20457455a68214ec9bb34b76` |

> **簽名說明：** v7.7.0 APK 使用 Android 標準除錯金鑰（`CN=Android Debug`）簽名，並標記為 `debuggable`，適用於側載與測試，不是應用商店正式簽名包。v1.0.0 使用原 H RIDE 發布金鑰簽名。

> **從 v1.0.0 升級：** v7.7.0 使用應用 ID `com.liquidvelo.app`；v1.0.0 使用 `com.aistudio.summitpath.mtb`。兩個版本可以並存安裝，但騎乘資料不會自動移轉。

### 校驗檔案雜湊

```bash
# macOS / Linux
shasum -a 256 H_RIDE.apk

# Windows PowerShell
Get-FileHash H_RIDE.apk -Algorithm SHA256
```

---

## 🚀 編譯與安裝

### 開發環境

- Android Studio Hedgehog（2023.1.1）或更新版本
- JDK 17
- Target SDK：Android 14（API 34）· Min SDK：Android 8.0（API 26）

### 從原始碼編譯

倉庫已包含 Gradle Wrapper（Gradle 8.2），首次執行會自動下載對應發行版。

```bash
git clone https://github.com/fastHU/H-RIDE.git
cd H-RIDE
./gradlew assembleRelease
```

### 透過 ADB 安裝

```bash
adb install -r H_RIDE.apk
```

---

## 🔐 權限與資料處理

| 權限 | 用途 |
|---|---|
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | 即時 GPS 速度、距離、海拔與航向。 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_LOCATION` | 鎖屏或應用背景時持續記錄騎行。 |
| `POST_NOTIFICATIONS` | Android 要求的常駐記錄通知。 |
| `INTERNET` / `ACCESS_NETWORK_STATE` | 取得 OpenStreetMap 與 ArcGIS 地圖瓦片用於顯示。 |
| 運動感測器 | 透過裝置加速度計讀取即時 G 力與加速度。 |
| `HIGH_SAMPLING_RATE_SENSORS` | 高取樣率感測器讀取，驅動即時 G 力雷達。 |
| `WAKE_LOCK` | 長時間記錄時保持 CPU 喚醒。 |
| `VIBRATE` | 控制項與提醒的觸感回饋。 |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | 長途騎行時申請繞過激進省電策略。 |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` | 在 Android 13+ 選擇並裁剪個人封面照片。 |

本機儲存的騎乘欄位包括：行程 ID、標題、開始/結束時間、時長、距離、平均速度、最高速度、累計爬升、海拔範圍、最大/平均 G 力，以及包含經緯度、海拔、速度、時間戳與運動分量的軌跡點。

---

## 🗺️ 路線圖

- [x] 首次公開發布（`v1.0.0`）
- [x] 基於純 Kotlin + Jetpack Compose 全量重構並提供可編譯原始碼（`v7.7.0`）
- [x] 流體導航 Dock，支援手勢拖曳與彈簧物理
- [x] ArcGIS 衛星影像與 OSM 向量雙模地圖
- [x] 即時海拔圖與坡度百分比顯示
- [x] 騎乘歷史日誌與活動指標
- [x] 專業胎壓計算器
- [x] 戶外抗反光配色與自訂 HEX/RGB 顏色控制
- [ ] 英文介面本地化
- [ ] 可重現的發布簽名建置 / CI
- [ ] GPX 軌跡匯出與匯入
- [ ] 藍牙低功耗踏頻與心率感測器配對

---

## 📄 開源授權

本專案基於 [MIT License](LICENSE) 協議開源 © 2026 fastHU。

---

<div align="center">
  <img src="assets/icon.png" alt="H RIDE" width="72">
  <br><br>
  <sub>騎士打造，獻給騎士。🚴‍♂️💨</sub>
</div>
