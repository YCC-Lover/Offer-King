# ダウンロードと更新 · Offer King 2.9.1

[简体中文](../../DOWNLOAD.md) · [English](../en/DOWNLOAD.md) · [日本語](DOWNLOAD.md) · [한국어](../ko/DOWNLOAD.md)

[はじめに](README.md) · [AI の設定](AI-SETUP.md) · [公式リリース候補版](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1)

## 端末に合うファイルを選ぶ

- **Windows 10/11 x64**：[Offer-King-Setup-2.9.1.exe](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-Setup-2.9.1.exe) · 112,185,277 バイト · 未署名の NSIS インストーラー
- **Android**（最小 SDK 24、対象 36）：[Offer-King-2.9.1-android-trial.apk](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-android-trial.apk) · 33,866,703 バイト · 開発用署名

アカウントや開発環境は不要です。Latest や Source code ではなく、上記のファイルを選んでください。下の方法で照合後、端末の案内に従います。警告の意味が分からない場合は中止し、セキュリティ機能を無効にしないでください。macOS・iOS・Linux 版の配布はありません。

**検証状況：** Windows の実際の新規・上書きインストールとアンインストール、Android 実機での新規導入・上書き更新・ファイル権限・更新後の AI キー利用は未検証です。パッケージの動作試験と APK の署名確認は、実機試験の代わりにはなりません。まずは架空の記録でお試しください。

## 記録を残したまま更新するには

1. 旧版の「設定・バックアップ」で JSON を書き出し、アプリの外に保存します。添付元のファイルも別に保管してください。JSON には鍵、AI 設定、添付ファイル本体が含まれません。サービス提供元のアカウントにアクセスできることも確認します。**先にアンインストールしたりデータを消去したりしないでください。**
2. Windows：編集を保存して終了し、同じアカウント・場所でインストーラーを実行します。Android：同じ端末で APK を開き「更新」を選びます。2.9.0 とパッケージ名・開発用署名は同じです。署名不一致、ダウングレード、削除を求める表示が出たら中止してください。2.6.0 以前の試用版では手動でダウンロードしてください。互換性があれば中間版は不要です。
3. バージョン、応募先、最新のメモ、添付、AI 設定を確認します。空に見える場合は、フィルター、アーカイブ、端末のアカウントを確認し、旧バックアップを上書きしないでください。

更新後はタスク別のモデル、検索、自動調査設定を確認してください。確認のために初期設定を再適用する必要はありません。2.9.1 は GitHub からダウンロードしてください。百度網盤は旧版 2.9.0 のみです。

<a id="updates"></a>

### 候補版の更新を確認する

Windows 2.5.4 以降と Android 試用版 2.6.1 以降では、「ヘルプ・アプリ情報 → アプリの更新」で「試用版の通知も受け取る」をオンにし、「更新を確認」を選びます。無視した場合は通知を復元してください。この項目がなければ上のリンクから手動でダウンロードできます。自動確認は使用中に 24 時間あたり最大 1 回です。通知から公式ページを開くだけで、自動ダウンロードや自動インストールは行いません。Latest は以前の安定版を指すことがあります。

[更新画面の例（中国語）](https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/42-update.png)

## ファイルを照合する

ダウンロード先のフォルダーで、該当する PowerShell コマンドを実行します。証明書ではなく EXE または APK のハッシュと全桁を比較してください。一致はファイルの同一性を示すもので、安全性の保証ではありません。

**Windows EXE · SHA-256**

`c6255c19ffd096d792b308482ef7ec3758f20a7a5224b1ab6e5b98661d1c4ce9`

**Android APK · SHA-256**

`62252d51b21fe942692f8794f0936e9fb6b0eea5616b01bffedd320801ab1e3d`

**Android 署名証明書 · SHA-256**

`fde52feb5504b0aae58de3856dc6902d6fa52b75af26f00ec0fe20cd347520ae`

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-Setup-2.9.1.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-2.9.1-android-trial.apk"
```

[SHA256SUMS.txt](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/SHA256SUMS.txt) · [TEST-RESULTS.md](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/TEST-RESULTS.md) · [TEST-RESULTS.json](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/TEST-RESULTS.json)
