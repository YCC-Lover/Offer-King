# ダウンロードと更新 · Offer King 2.7.0

[简体中文](../../DOWNLOAD.md) · [English](../en/DOWNLOAD.md) · [日本語](DOWNLOAD.md) · [한국어](../ko/DOWNLOAD.md)

[はじめに](README.md) · [AI の設定](AI-SETUP.md) · [公式リリース候補版](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.7.0)

## 端末に合うファイルを選ぶ

- **Windows 10/11 x64**：[Offer-King-Setup-2.7.0.exe](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-Setup-2.7.0.exe) · 112,141,897 バイト · 未署名の NSIS インストーラー
- **Android**（最小 SDK 24、対象 36）：[Offer-King-2.7.0-android-trial.apk](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-2.7.0-android-trial.apk) · 33,762,711 バイト · 開発用署名

アカウントや開発環境は不要です。Latest や Source code ではなく、上記のファイルを選んでください。下の方法で照合後、端末の案内に従います。警告の意味が分からない場合は中止し、セキュリティ機能を無効にしないでください。macOS・iOS・Linux 版の配布はありません。

**検証状況：** Windows の実際の新規・上書きインストールとアンインストール、Android 実機での新規導入・上書き更新・ファイル権限・更新後の AI キー利用は未検証です。パッケージの動作試験と APK の署名確認は、実機試験の代わりにはなりません。まずは架空の記録でお試しください。

## 記録を残したまま更新するには

1. 旧版の「設定・バックアップ」で JSON を書き出し、アプリの外に保存します。添付元のファイルも別に保管してください。JSON には鍵、AI 設定、添付ファイル本体が含まれません。サービス提供元のアカウントにアクセスできることも確認します。**先にアンインストールしたりデータを消去したりしないでください。**
2. Windows：編集を保存して終了し、同じアカウント・場所でインストーラーを実行します。Android：同じ端末で APK を開き「更新」を選びます。2.6.1 とパッケージ名・開発用署名は同じです。署名不一致、ダウングレード、削除を求める表示が出たら中止してください。2.6.0 以前の試用版では手動でダウンロードしてください。互換性があれば中間版は不要です。
3. バージョン、応募先、最新のメモ、添付、AI 設定を確認します。空に見える場合は、フィルター、アーカイブ、端末のアカウントを確認し、旧バックアップを上書きしないでください。

Windows 2.6.0、Android 2.6.1 などの対応版は「ヘルプ・アプリ情報」で手動確認できます。候補版の通知を許可し、対象バージョンを無視していないか確認してください。自動確認はアプリ使用中に24時間につき最大1回です。通知から GitHub を開くだけで、自動インストールは行いません。

## ファイルを照合する

ダウンロード先のフォルダーで、該当する PowerShell コマンドを実行します。証明書ではなく EXE または APK のハッシュと全桁を比較してください。一致はファイルの同一性を示すもので、安全性の保証ではありません。

**Windows EXE · SHA-256**

`f8708eec0280af44f5df5668231186945f4938c59361c9094edb24bc22c3f7ba`

**Android APK · SHA-256**

`3a9d2e43d12e4339a4276a127a201d64ce9cdea3a6d9ce1cd76e9729ac9c66d6`

**Android 署名証明書 · SHA-256**

`fde52feb5504b0aae58de3856dc6902d6fa52b75af26f00ec0fe20cd347520ae`

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-Setup-2.7.0.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-2.7.0-android-trial.apk"
```

[SHA256SUMS.txt](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/SHA256SUMS.txt) · [TEST-RESULTS.md](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/TEST-RESULTS.md) · [TEST-RESULTS.json](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/TEST-RESULTS.json)
