# LumiGeo

<p align="center">
  <img src="icon.png" width="128" height="128" alt="LumiGeo App Icon" style="border-radius: 24px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);">
</p>

<p align="center">
  <strong>Panasonic LUMIX カメラ GPS 自動同期・写真動画取り込み iOS アプリ</strong><br>
  <em>Automatic GPS Geotagging &amp; Photo/Video Import for Panasonic LUMIX Cameras</em><br>
  <em>Panasonic LUMIX 相机 GPS 自动同步与照片视频导入 iOS 应用</em>
</p>

<p align="center">
  <a href="https://ryu2012.github.io/LumiGeo-Support/">Official Support Website</a> •
  <a href="https://ryu2012.github.io/LumiGeo-Support/privacy.html">Privacy Policy</a> •
  <a href="https://github.com/ryu2012/LumiGeo-Support/issues">Issues / Feedback</a>
</p>

---

## 🇯🇵 日本語 (Japanese)

### 概要
**LumiGeo（ルミジオ）** は、Panasonic LUMIX カメラをお使いのフォトグラファーのための、常時 Bluetooth Low Energy (BLE) バックグラウンド接続・高精度 GPS 位置情報・時刻自動同期 iOS アプリケーションです。対応カメラからの写真・動画 Wi-Fi 取り込みにも対応し、日本語・英語・簡体字中国語の 3 言語でご利用いただけます。

iPhone をポケットやバッグに入れたまま、カメラの電源を入れるだけで自動的に再接続し、撮影写真へリアルタイムに正確な位置情報と時刻を記録します。

### 配信について (App Store)
Apple **App Store** にて無料で配信中です（**対応 OS: iOS 18.0 以降**／GPS・時刻同期、およびカメラ内メディアの一覧・サムネイル閲覧は無料。保存機能のみ任意の買い切りアドオン「写真・動画の保存アドオン」で解放されます）。<br>
👉 [App Store でダウンロード](https://apps.apple.com/app/lumigeo/id6831895829)

### 主な特徴
- **自動再接続 & バックグラウンド同期**:
  iOS の CoreBluetooth バックグラウンド復帰機能を活用。iPhone がスリープ状態でも、カメラの電源 ON を検知して自動で接続・位置情報送信を開始します。
- **高精度リアルタイム GPS**:
  撮影位置のズレを防ぐため、移動速度や測位精度に応じた最適な更新頻度でカメラへ緯度・経度・高度を送信します。
- **時刻・タイムゾーン自動同期**:
  カメラとの接続確立時に、iPhone の現在時刻・タイムゾーン・夏時間（DST）を自動でカメラへ同期します。
- **Wi-Fi 写真・動画取り込み（閲覧無料／保存は買い切り）**:
  Bluetooth からカメラの Wi-Fi を起動して接続し、JPEG / HEIF / RAW (.RW2) 写真や MP4 / MOV 動画を撮影日ごとのサムネイル一覧・形式フィルタ・未取り込みフィルタで閲覧できます。iOS 18 の AccessorySetupKit に対応し、初回許可後は接続確認ダイアログなしで再接続できます。買い切りアドオン「写真・動画の保存アドオン」で、「写真」アプリ（指定アルバム対応・デフォルト「LumiGeo」）や「ファイル」アプリへの保存、RAW+JPEG / RAW+HEIF のペア保存を解放できます。
- **3 言語対応 & 複数カメラ管理**:
  UI・権限説明・通信ログ（通常／詳細モード）すべてが日本語・英語・簡体字中国語に対応。複数の LUMIX ボディを登録してワンタップで切り替えられます。
- **高いプライバシー保護**:
  位置情報、カメラ識別情報、取り込んだ写真・動画は iPhone とカメラの間だけで完結します。外部サーバーへの送信・広告 SDK・トラッキングは一切ありません。

### 動作確認済み機種
- **LUMIX Lab 方式**: Panasonic LUMIX DC-S9 / DC-L10（BLE 直接同期・Wi-Fi 写真動画取り込み）
- **LUMIX Sync 方式**: Panasonic LUMIX DC-S1 / DC-S9（ペアリング時 Wi-Fi 認証 ➡ BLE 同期・Wi-Fi 写真動画取り込み）

---

## 🇺🇸 English

### Overview
**LumiGeo** is an iOS utility app tailored for photographers using Panasonic LUMIX cameras, offering seamless Bluetooth Low Energy (BLE) background reconnection, accurate real-time GPS geotagging, and automatic clock/time zone sync. It also supports Wi-Fi photo & video import from compatible cameras and is fully localized in Japanese, English, and Simplified Chinese.

Keep your iPhone in your pocket or camera bag; simply turn on your camera, and LumiGeo automatically reconnects and writes accurate location and time data to your photos.

### Availability (App Store)
Available for free on the Apple **App Store** (**Requires iOS 18.0 or later**). GPS/clock sync and media list/thumbnail browsing are free; saving photos and videos is unlocked by the optional one-time (non-consumable) "Photo & Video Save Add-on" (no subscription or auto-renewal).<br>
👉 [Download on the App Store](https://apps.apple.com/app/lumigeo/id6831895829)

### Key Features
- **Automatic Background Reconnection**:
  Utilizes iOS CoreBluetooth background preservation and restoration. LumiGeo automatically wakes up and resumes GPS sync whenever your camera powers on.
- **Accurate Real-Time Geotagging**:
  Continuously supplies high-precision latitude, longitude, and altitude with optimal transmission intervals, ensuring every shot captures the exact location.
- **Automatic Clock & Time Zone Sync**:
  Automatically syncs your iPhone's current time, time zone, and DST settings to the camera each time it connects.
- **Wi-Fi Photo & Video Import (Browse Free / One-Time Save Add-on)**:
  Start camera Wi-Fi from Bluetooth and browse JPEG / HEIF / RAW (.RW2) photos and MP4 / MOV videos grouped by date with format and unimported filters. With iOS 18 AccessorySetupKit support, once a camera's Wi-Fi is authorized, subsequent transfers reconnect automatically without repeated OS join dialogs. The optional one-time "Photo & Video Save Add-on" unlocks saving to the Photos app (custom album supported, default "LumiGeo") or Files app, including RAW+JPEG / RAW+HEIF pairs.
- **3 Languages & Multi-Camera Management**:
  Fully supports Japanese, English, and Simplified Chinese across the UI, permission prompts, and communication logs (Normal & Detailed modes). Register multiple LUMIX bodies and switch with a single tap.
- **Privacy-First Design**:
  All GPS data, camera identifiers, and imported media stay strictly local between your iPhone and camera. No external servers, advertising SDKs, or tracking are involved.

### Verified Camera Models
- **LUMIX Lab Protocol**: Panasonic LUMIX DC-S9 / DC-L10 (Direct BLE sync & Wi-Fi media import)
- **LUMIX Sync Protocol**: Panasonic LUMIX DC-S1 / DC-S9 (Wi-Fi pairing auth ➡ BLE sync & Wi-Fi media import)

---

## 🇨🇳 简体中文 (Simplified Chinese)

### 简介
**LumiGeo** 是一款专为 Panasonic LUMIX 数码相机摄影师打造的 iOS 实用工具应用，提供持续的低功耗蓝牙（BLE）后台重连、高精度实时 GPS 地理标记以及时间与时区自动同步功能。同时支持通过 Wi-Fi 从兼容相机导入照片与视频，并完整支持简体中文、日语和英语三种语言。

只需将 iPhone 放在口袋或相机包中，打开相机电源即可自动重连，实时为拍摄照片写入精准的位置与时间信息。

### 下载方式 (App Store)
可在 Apple **App Store** 免费下载（**系统要求：iOS 18.0 及以上**／GPS 与时间同步、照片与视频列表及缩略图浏览均为免费；保存功能可通过可选的一次性买断“照片与视频保存附加功能”解锁，无订阅或自动续费）。<br>
👉 [在 App Store 下载](https://apps.apple.com/app/lumigeo/id6831895829)

### 主要功能
- **自动重连与后台同步**:
  利用 iOS CoreBluetooth 后台保持与恢复机制，即使 iPhone 处于锁屏或睡眠状态，相机开机后也会自动连接并恢复位置信息发送。
- **高精度实时 GPS 标记**:
  根据移动速度与定位精度以合适的频率持续发送纬度、经度与海拔坐标，确保每张照片都能记录准确位置。
- **时间与时区自动同步**:
  每次与相机建立连接时，自动将 iPhone 的当前时间、时区与夏令时（DST）设置同步至相机。
- **Wi-Fi 照片与视频导入（免费浏览／买断解锁保存）**:
  可通过蓝牙唤醒并连接相机 Wi-Fi，按拍摄日期分组浏览 JPEG / HEIF / RAW (.RW2) 照片及 MP4 / MOV 视频缩略图，支持格式筛选与未导入筛选。借助 iOS 18 AccessorySetupKit 支持，首次授权相机 Wi-Fi 后，后续导入可直接重连而无需重复弹出系统加入确认框。购买一次性买断的“照片与视频保存附加功能”后，即可保存至“照片”应用（支持自定义相簿，默认“LumiGeo”）或“文件”应用，并支持 RAW+JPEG / RAW+HEIF 成对保存。
- **三语支持与多相机管理**:
  界面、系统权限说明以及通信日志（标准／详细模式）完整支持简体中文、日语和英语。可注册多台 LUMIX 机身并一键切换。
- **高度重视隐私保护**:
  所有位置信息、相机标识符以及导入的照片和视频均仅在 iPhone 与相机之间本地处理，绝不上传至外部服务器，也不包含广告 SDK 或追踪框架。

### 已验证兼容机型
- **LUMIX Lab 方式**: Panasonic LUMIX DC-S9 / DC-L10（BLE 直接同步・Wi-Fi 照片与视频导入）
- **LUMIX Sync 方式**: Panasonic LUMIX DC-S1 / DC-S9（配对时 Wi-Fi 认证 ➡ BLE 同步・Wi-Fi 照片与视频导入）

---

## リンク / Links / 相关链接
- **プライバシーポリシー / Privacy Policy / 隐私政策**: [https://ryu2012.github.io/LumiGeo-Support/privacy.html](https://ryu2012.github.io/LumiGeo-Support/privacy.html)
- **不具合報告・ご要望・お問い合わせ / Issues & Contact / 反馈与联系**: [GitHub Issues](https://github.com/ryu2012/LumiGeo-Support/issues)

---

### 免責事項 / Disclaimer / 免责声明
*LUMIX および Panasonic は、パナソニックホールディングス株式会社の登録商標または商標です。LumiGeo は独立したサードパーティツールであり、パナソニックと提携、承認、支援されているものではありません。*  
*Panasonic and LUMIX are registered trademarks of Panasonic Holdings Corporation. LumiGeo is an independent third-party tool and is not affiliated with, endorsed, or sponsored by Panasonic.*<br>
*Panasonic 和 LUMIX 是松下控股株式会社（Panasonic Holdings Corporation）的注册商标或商标。LumiGeo 为独立的第三方工具，与松下公司无隶属、认可或赞助关系。*
