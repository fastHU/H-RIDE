<div align="center">
  <img src="assets/banner.png" alt="H RIDE" width="100%">
</div>

<h1 align="center">H RIDE</h1>

<p align="center">
  <b>隐私优先的 Android 骑行码表与骑行记录伴侣，专为车把场景打造。</b><br>
  实时速度与 G 力 · 实时海拔剖面 · 双模卫星/地形地图 · 本地骑行历史 · 玻璃质感流体界面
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
  <b>简体中文</b> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.ja-JP.md">日本語</a> ·
  <a href="README.ko-KR.md">한국어</a> ·
  <a href="README.es-ES.md">Español</a> ·
  <a href="README.ru-RU.md">Русский</a>
</p>

---

## 👋 H RIDE 是什么？

**H RIDE** 把 Android 手机变成紧凑的骑行座舱：固定在车把或把立上，开始骑行后，就能快速查看关键遥测数据——速度、加速度负载、距离、海拔、爬升，以及在双模地图上的轨迹位置。

界面采用克制、适合户外阅读的配色和干净的 Compose 界面，不依赖花哨霓虹风格；无论是烈日直射还是夜间骑行，优先保证读数清晰。

<div align="center">
  <img src="assets/app-preview.png" alt="H RIDE 界面预览" width="100%" style="border-radius: 12px; margin: 16px 0;">
</div>

<div align="center">
  <img src="assets/social-preview.png" alt="H RIDE 社交预览图" width="70%" style="border-radius: 12px; margin: 0 0 16px 0;">
</div>

### 隐私优先设计

H RIDE 将骑行历史保存在本机。记录通过本地应用仓库以 JSON 文件存入应用私有目录；源码中没有内置云端账号、远程同步、遥测上传或骑行数据分析服务。

| 隐私要点 | H RIDE 的处理方式 |
|---|---|
| 骑行记录 | 保存在本机应用私有文件中，无需账号或登录。 |
| 地图瓦片 | 地图影像用于显示；地图实现使用离线磁盘缓存。 |
| 传感器 | 位置与运动数据只在本机用于骑行速度、G 力、海拔和航向计算。 |
| 无订阅 | 开源项目不加入付费账号或数据锁定层。 |

> **v7.7.0+ 说明：** 从 v7.7.0 开始，H RIDE 以可编译的纯 Kotlin + Jetpack Compose 工程形式提供，源码位于 `app/`。v1.0.0 的历史反编译归档保留在 [`decompiled/`](decompiled/) 供参考。

> **界面语言：** 当前安装包使用简体中文界面；英文界面本地化仍在路线图中。

---

## ✨ 核心功能

| | 功能 | 说明 |
|:--:|---|---|
| ⚡ | **实时速度计** | GPS 速度响应显示，搭配渐变圆弧、移动平均速度和最高速度（km/h）。 |
| 🌀 | **G 力雷达** | 通过设备运动传感器展示多轴加速度与过弯负载，反馈制动、冲刺和下坡状态。 |
| 🛰️ | **双模地图引擎** | 在 OpenStreetMap 矢量地形与 ArcGIS World Imagery 卫星影像之间切换，支持离线缓存。 |
| 🧭 | **航向光标** | 航向箭头、随速度响应的脉冲波和 GPS 精度光晕。 |
| ⛰️ | **实时海拔剖面** | 骑行海拔曲线、坡度百分比以及累计爬升/下降。 |
| 🔧 | **胎压计算器** | 依据骑手体重、整车重量、轮胎宽度、胎体类型和地形/路况计算前后轮 PSI 与 Bar，分别提供山地车和公路车模型。 |
| 🎨 | **主题与 HEX/RGB 颜色控制** | 户外配色板，支持直接输入 HEX 色值和 RGB 滑块微调。 |
| 🖼️ | **封面照片裁剪** | 支持双指缩放和平移的 2D 手势裁剪器，用于个人背景，并带长按重置保护。 |
| 📊 | **骑行历史与统计** | 行程日志、累计爬升、平均速度、最高速度、海拔范围和轨迹点。 |
| 🌙 | **前台记录服务** | Android 前台服务在锁屏或应用切到后台时持续记录。 |
| 🍏 | **流体 Compose 界面** | 使用 Jetpack Compose 实现弹簧物理导航 Dock、拖拽手势跟踪和交互触感反馈。 |

---

## 📂 源代码与工程结构

完整可编译的 Kotlin + Jetpack Compose 源码树已包含在仓库中：

```text
H-RIDE/
├── app/
│   ├── build.gradle.kts                 # 依赖与编译 SDK 配置
│   ├── proguard-rules.pro               # 发布优化规则
│   └── src/main/
│       ├── AndroidManifest.xml           # 权限与前台服务声明
│       ├── java/com/liquidvelo/app/
│       │   ├── MainActivity.kt         # 应用容器与 Compose 导航协调器
│       │   ├── data/                    # 位置、传感器与本地骑行仓库
│       │   ├── model/                   # 骑行记录、轨迹点、资料、胎压模型
│       │   ├── service/                 # 前台骑行记录服务
│       │   ├── theme/                   # 颜色、玻璃表面、排版与主题
│       │   └── ui/
│       │       ├── components/          # Dock、速度表盘、海拔图、G 力雷达、裁剪器、按钮
│       │       └── screens/             # 地图、进行中骑行、历史、工具、个人资料页面
│       └── res/                         # 矢量图标、主题与字符串资源
├── assets/                              # 横幅、应用图标、预览图与社交预览图
├── decompiled/                          # 历史 v1.0.0 反编译参考归档
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew / gradlew.bat
├── gradle/wrapper/
└── README.zh-CN.md
```

---

## 📥 下载与校验

安装包可在 [Releases 页面](https://github.com/fastHU/H-RIDE/releases) 获取。

| 版本 | 文件 | 体积 | SHA-256 |
|---|---|---|---|
| **v7.7.0**（最新） | `H_RIDE.apk` | ~15.3 MiB | `824e2d64cc9b6083339b50d4da7b61443015ba0086a329eacee288c8c9bc70c2` |
| **v1.0.0**（历史版） | `H-RIDE-v1.0.0.apk` | ~17.1 MiB | `e8a5df497ba00f605bc6b3943e68b8ad10011dbb20457455a68214ec9bb34b76` |

> **签名说明：** v7.7.0 APK 使用 Android 标准调试密钥（`CN=Android Debug`）签名，并标记为 `debuggable`，适用于侧载和测试，不是应用商店生产签名包。v1.0.0 使用原 H RIDE 发布密钥签名。

> **从 v1.0.0 升级：** v7.7.0 使用应用 ID `com.liquidvelo.app`；v1.0.0 使用 `com.aistudio.summitpath.mtb`。两个版本可以并存安装，但骑行数据不会自动迁移。

### 校验文件哈希

```bash
# macOS / Linux
shasum -a 256 H_RIDE.apk

# Windows PowerShell
Get-FileHash H_RIDE.apk -Algorithm SHA256
```

---

## 🚀 编译与安装

### 开发环境

- Android Studio Hedgehog（2023.1.1）或更新版本
- JDK 17
- Target SDK：Android 14（API 34）· Min SDK：Android 8.0（API 26）

### 从源码编译

仓库已包含 Gradle Wrapper（Gradle 8.2），首次运行会自动下载对应发行版。

```bash
git clone https://github.com/fastHU/H-RIDE.git
cd H-RIDE
./gradlew assembleRelease
```

### 通过 ADB 安装

```bash
adb install -r H_RIDE.apk
```

---

## 🔐 权限与数据处理

| 权限 | 用途 |
|---|---|
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | 实时 GPS 速度、距离、海拔和航向。 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_LOCATION` | 锁屏或应用后台时持续记录骑行。 |
| `POST_NOTIFICATIONS` | Android 要求的常驻记录通知。 |
| `INTERNET` / `ACCESS_NETWORK_STATE` | 获取 OpenStreetMap 与 ArcGIS 地图瓦片用于显示。 |
| 运动传感器 | 通过设备加速度计读取实时 G 力与加速度。 |
| `HIGH_SAMPLING_RATE_SENSORS` | 高采样率传感器读取，驱动实时 G 力雷达。 |
| `WAKE_LOCK` | 长时间记录时保持 CPU 唤醒。 |
| `VIBRATE` | 控件与提醒的触感反馈。 |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | 长途骑行时申请绕过激进省电策略。 |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` | 在 Android 13+ 选择并裁剪个人封面照片。 |

本机保存的骑行字段包括：行程 ID、标题、开始/结束时间、时长、距离、平均速度、最高速度、累计爬升、海拔范围、最大/平均 G 力，以及包含经纬度、海拔、速度、时间戳和运动分量的轨迹点。

---

## 🗺️ 路线图

- [x] 首次公开发布（`v1.0.0`）
- [x] 基于纯 Kotlin + Jetpack Compose 全量重构并提供可编译源码（`v7.7.0`）
- [x] 流体导航 Dock，支持手势拖拽与弹簧物理
- [x] ArcGIS 卫星影像与 OSM 矢量双模地图
- [x] 实时海拔图与坡度百分比显示
- [x] 骑行历史日志与活动指标
- [x] 专业胎压计算器
- [x] 户外抗反光配色与自定义 HEX/RGB 颜色控制
- [ ] 英文界面本地化
- [ ] 可复现的发布签名构建 / CI
- [ ] GPX 轨迹导出与导入
- [ ] 蓝牙低功耗踏频与心率传感器配对

---

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 协议开源 © 2026 fastHU。

---

<div align="center">
  <img src="assets/icon.png" alt="H RIDE" width="72">
  <br><br>
  <sub>骑手打造，献给骑手。🚴‍♂️💨</sub>
</div>
