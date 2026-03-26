# Futago

1台のスマホで同じアプリを2つ同時に使えるAndroidアプリです。
LINEやゲームなどの複数アカウントを1台で運用できます。

Run two copies of the same app on one Android phone.
Use two LINE accounts, two game accounts, and more — all on a single device.

## ダウンロード / Download

[Releases](https://github.com/fedlic/futago/releases) から最新のAPKをダウンロードしてください。

Download the latest APK from [Releases](https://github.com/fedlic/futago/releases).

## 仕組み / How It Works

Androidの「仕事用プロファイル」機能を利用して、アプリの完全なコピーを作成します。
データは個人用と仕事用で完全に分離されるため、2つの独立したアカウントを同時に運用できます。

Futago uses Android's built-in **Work Profile** feature to create a complete copy of any app.
Data is fully isolated between personal and work profiles, allowing two independent accounts to run simultaneously.

## 使い方 / Usage

1. **Futago をインストール** → APKをダウンロードしてインストール
2. **セットアップ** → 初回起動時に仕事用プロファイルを作成
3. **アプリをクローン** → Main タブからクローンしたいアプリを選んで「Clone to Work Profile」
4. **2つのアカウントを使用** → ホーム画面に元のアプリとクローンの両方が表示されます

1. **Install Futago** → Download and install the APK
2. **Setup** → Create a Work Profile on first launch
3. **Clone apps** → Select an app from the Main tab and tap "Clone to Work Profile"
4. **Use two accounts** → Both the original and cloned app appear on your home screen

## 機能 / Features

- **アプリクローン** - どんなアプリでも複製可能 / Clone any app
- **アプリ凍結** - 使わないクローンを凍結してリソース節約 / Freeze cloned apps to save resources
- **自動凍結** - 画面ロック時に自動で凍結 / Auto-freeze on screen lock
- **ファイルシャトル** - プロファイル間でファイル共有 / Share files between profiles

## 動作要件 / Requirements

- Android 7.0 (API 24) 以上 / Android 7.0 or higher
- 仕事用プロファイルが未使用であること / No existing Work Profile

## インストール方法 / Installation

APKをインストールするには「提供元不明のアプリ」を許可する必要があります：

To install the APK, you need to allow "Unknown sources":

1. 設定 > セキュリティ > 提供元不明のアプリ を許可
2. ダウンロードしたAPKファイルをタップしてインストール

## アンインストール / Uninstalling

アンインストールするには、先に 設定 > アカウント から仕事用プロファイルを削除し、その後 Futago を通常通りアンインストールしてください。

To uninstall, first delete the Work Profile in Settings -> Accounts, then uninstall Futago normally.

## ビルド / Build

```bash
git clone https://github.com/fedlic/futago.git
cd futago
./gradlew assembleDebug
```

APKは `app/build/outputs/apk/debug/app-debug.apk` に生成されます。

## クレジット / Credits

Based on [Shelter](https://github.com/PeterCxy/Shelter) by PeterCxy.

## ライセンス / License

GPL-3.0 License
