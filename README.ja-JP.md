<div align="center">
  <img src="assets/banner.png" alt="H RIDE" width="100%">
</div>

<h1 align="center">H RIDE</h1>

<p align="center">
  <b>プライバシーを優先した Android 向けサイクルコンピューター兼ライド記録アプリ。ハンドルバー向けに設計。</b><br>
  リアルタイム速度と G フォース · ライブ標高プロファイル · デュアル衛星/地形マップ · ローカルのライド履歴 · ガラス質感の流動 UI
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
  <a href="README.zh-TW.md">繁體中文</a> ·
  <b>日本語</b> ·
  <a href="README.ko-KR.md">한국어</a> ·
  <a href="README.es-ES.md">Español</a> ·
  <a href="README.ru-RU.md">Русский</a>
</p>

---

## 👋 H RIDE とは

**H RIDE** は Android スマートフォンをコンパクトなライドコックピットに変えます。ハンドルバーやステムに取り付けてライドを開始すると、速度、加速度負荷、距離、標高、獲得標高、デュアルマップ上の軌跡位置など、必要なテレメトリーを一目で確認できます。

直射日光でも夜間でも読みやすい、控えめな配色とすっきりした Compose 画面を採用しています。派手なネオン表現は優先しません。

<div align="center">
  <img src="assets/app-preview.png" alt="H RIDE 画面プレビュー" width="100%" style="border-radius: 12px; margin: 16px 0;">
</div>

<div align="center">
  <img src="assets/social-preview.png" alt="H RIDE ソーシャルプレビュー" width="70%" style="border-radius: 12px; margin: 0 0 16px 0;">
</div>

### プライバシー設計

H RIDE はライド履歴を端末内に保存します。記録はローカルアプリリポジトリを通じてアプリ私有ストレージの JSON ファイルとして保存されます。ソースには、組み込みのクラウドアカウント、リモート同期、テレメトリーアップロード、ライドデータ分析サービスはありません。

| プライバシー項目 | H RIDE の扱い |
|---|---|
| ライド記録 | アプリ私有ファイルに端末内保存。アカウントやログインは不要。 |
| 地図タイル | 地図画像は表示用に取得。地図実装はオフラインディスクキャッシュを使用。 |
| センサー | 位置・運動データは端末内で速度、G フォース、標高、方位の計算に使用。 |
| サブスクリプションなし | オープンソースプロジェクトに有料アカウントやデータロック層はありません。 |

> **v7.7.0+ の注意：** v7.7.0 以降、H RIDE はコンパイル可能な純 Kotlin + Jetpack Compose プロジェクトとして `app/` に提供されます。v1.0.0 の旧デコンパイルアーカイブは [`decompiled/`](decompiled/) に参考用に残されています。

> **UI 言語：** 現在のビルドは簡体字中国語 UI です。英語 UI ローカライズはロードマップに残っています。

---

## ✨ 機能

| | 機能 | 説明 |
|:--:|---|---|
| ⚡ | **リアルタイム速度計** | GPS 速度をグラデーション弧、移動平均速度、最高速度（km/h）とともに表示。 |
| 🌀 | **G フォースレーダー** | 端末運動センサーによる多軸加速度とコーナリング負荷を可視化し、制動、スプリント、下りのフィードバックを提供。 |
| 🛰️ | **デュアルマップエンジン** | OpenStreetMap ベクター地形と ArcGIS World Imagery 衛星画像を切替。オフラインキャッシュ対応。 |
| 🧭 | **方位ピック** | 方位矢印、速度に反応するパルス波、GPS 精度ハロー。 |
| ⛰️ | **ライブ標高プロファイル** | ライド標高曲線、勾配率、累計上昇/下降。 |
| 🔧 | **タイヤ空気圧計算機** | ライダー体重、車体重量、タイヤ幅、カーカス、地形/路面条件から前後輪 PSI と Bar を計算。MTB とロードのモデルを分離。 |
| 🎨 | **テーマと HEX/RGB カラー制御** | 屋外パレット、HEX 直接入力、RGB スライダー調整。 |
| 🖼️ | **カバー写真クロップ** | 2D ジェスチャーによるピンチズームとパンでプロフィール背景を切り抜き。長押しリセット保護付き。 |
| 📊 | **ライド履歴と統計** | セッションログ、累計獲得標高、平均速度、最高速度、標高範囲、トラックポイント。 |
| 🌙 | **フォアグラウンド記録サービス** | Android フォアグラウンドサービスが、画面オフやバックグラウンドでも記録を継続。 |
| 🍏 | **流動 Compose 画面** | Jetpack Compose によるスプリング物理ナビゲーション Dock、ドラッグジェスチャー追跡、インタラクティブな触感フィードバック。 |

---

## 📂 ソースコードとプロジェクト構造

コンパイル可能な Kotlin + Jetpack Compose ソースツリーが同梱されています。

```text
H-RIDE/
├── app/
│   ├── build.gradle.kts                 # 依存関係とコンパイル SDK 設定
│   ├── proguard-rules.pro               # リリース最適化ルール
│   └── src/main/
│       ├── AndroidManifest.xml           # 権限とフォアグラウンドサービス宣言
│       ├── java/com/liquidvelo/app/
│       │   ├── MainActivity.kt         # アプリコンテナと Compose ナビゲーション調整
│       │   ├── data/                    # 位置、センサー、ローカルライドリポジトリ
│       │   ├── model/                    # ライド記録、トラックポイント、プロフィール、空気圧モデル
│       │   ├── service/                 # フォアグラウンド記録サービス
│       │   ├── theme/                    # カラー、ガラス表面、タイポグラフィ、テーマ
│       │   └── ui/
│       │       ├── components/          # Dock、速度ダイヤル、標高チャート、G フォースレーダー、クロップ、ボタン
│       │       └── screens/             # 地図、アクティブライド、履歴、ツール、プロフィール画面
│       └── res/                         # ベクターアイコン、テーマ、文字列リソース
├── assets/                              # バナー、アプリアイコン、プレビュー、ソーシャルプレビュー画像
├── decompiled/                          # 旧 v1.0.0 参考アーカイブ
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew / gradlew.bat
├── gradle/wrapper/
└── README.ja-JP.md
```

---

## 📥 ダウンロードと検証

リリース APK は [Releases ページ](https://github.com/fastHU/H-RIDE/releases) から取得できます。

| バージョン | ファイル | サイズ | SHA-256 |
|---|---|---|---|
| **v7.7.0**（最新） | `H_RIDE.apk` | 約 15.3 MiB | `824e2d64cc9b6083339b50d4da7b61443015ba0086a329eacee288c8c9bc70c2` |
| **v1.0.0**（旧版） | `H-RIDE-v1.0.0.apk` | 約 17.1 MiB | `e8a5df497ba00f605bc6b3943e68b8ad10011dbb20457455a68214ec9bb34b76` |

> **署名について：** v7.7.0 APK は Android 標準デバッグキー（`CN=Android Debug`）で署名され、`debuggable` が有効です。サイドロードとテスト向けであり、ストア配布用の本番署名ではありません。v1.0.0 は元の H RIDE リリースキーで署名されています。

> **v1.0.0 からのアップグレード：** v7.7.0 のアプリケーション ID は `com.liquidvelo.app`、v1.0.0 は `com.aistudio.summitpath.mtb` です。両バージョンは共存できますが、ライドデータは自動移行されません。

### チェックサム検証

```bash
# macOS / Linux
shasum -a 256 H_RIDE.apk

# Windows PowerShell
Get-FileHash H_RIDE.apk -Algorithm SHA256
```

---

## 🚀 ビルドとインストール

### 要件

- Android Studio Hedgehog（2023.1.1）以降
- JDK 17
- Target SDK：Android 14（API 34）· Min SDK：Android 8.0（API 26）

### ソースからビルド

リポジトリには Gradle Wrapper（Gradle 8.2）が含まれ、初回実行時にディストリビューションを自動ダウンロードします。

```bash
git clone https://github.com/fastHU/H-RIDE.git
cd H-RIDE
./gradlew assembleRelease
```

### ADB でインストール

```bash
adb install -r H_RIDE.apk
```

---

## 🔐 権限とデータ処理

| 権限 | 目的 |
|---|---|
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | リアルタイム GPS 速度、距離、標高、方位。 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_LOCATION` | 画面オフやバックグラウンドでもライド記録を継続。 |
| `POST_NOTIFICATIONS` | Android が要求する常駐記録通知。 |
| `INTERNET` / `ACCESS_NETWORK_STATE` | OpenStreetMap と ArcGIS の地図タイルを表示用に取得。 |
| モーションセンサー | 端末加速度計からライブ G フォースと加速度を取得。 |
| `HIGH_SAMPLING_RATE_SENSORS` | 高レートセンサーサンプリングで G フォースレーダーを駆動。 |
| `WAKE_LOCK` | 長時間記録中に CPU を起動状態に保持。 |
| `VIBRATE` | 操作とアラートの触感フィードバック。 |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | 長距離ライド時に積極的な省電力制御の回避を申請。 |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` | Android 13+ でプロフィールカバー写真を選択・切り抜き。 |

端末内に保存されるライド項目には、セッション ID、タイトル、開始/終了時刻、時間、距離、平均速度、最高速度、獲得標高、標高範囲、最大/平均 G フォース、緯度経度・標高・速度・タイムスタンプ・運動成分を含むトラックポイントがあります。

---

## 🗺️ ロードマップ

- [x] 初回公開リリース（`v1.0.0`）
- [x] 完全な Kotlin + Jetpack Compose 書き直しとコンパイル可能ソース（`v7.7.0`）
- [x] ジェスチャードラッグとスプリング物理付き流動ナビゲーション Dock
- [x] ArcGIS 衛星画像と OSM ベクターのデュアルマップ
- [x] ライブ標高チャートと勾配率表示
- [x] ライド履歴ログと活動指標
- [x] プロフェッショナルなタイヤ空気圧計算機
- [x] 屋外アンチグレア配色とカスタム HEX/RGB カラー制御
- [ ] 英語 UI ローカライズ
- [ ] 再現可能なリリース署名ビルド / CI
- [ ] GPX トラックのエクスポートとインポート
- [ ] Bluetooth LE ケイデンス・心拍センサー接続

---

## 📄 ライセンス

[MIT License](LICENSE) の下で公開 © 2026 fastHU。

---

<div align="center">
  <img src="assets/icon.png" alt="H RIDE" width="72">
  <br><br>
  <sub>ライダーによって、ライダーのために。🚴‍♂️💨</sub>
</div>
