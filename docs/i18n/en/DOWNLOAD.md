# Download and upgrade · Offer King 2.7.0

[简体中文](../../DOWNLOAD.md) · [English](DOWNLOAD.md) · [日本語](../ja/DOWNLOAD.md) · [한국어](../ko/DOWNLOAD.md)

[Get started](README.md) · [AI setup](AI-SETUP.md) · [Official pre-release](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.7.0)

## Choose one file

- **Windows 10/11 x64**: [Offer-King-Setup-2.7.0.exe](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-Setup-2.7.0.exe) · 112,141,897 bytes · unsigned NSIS installer.
- **Android** (min SDK 24, target 36): [Offer-King-2.7.0-android-trial.apk](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-2.7.0-android-trial.apk) · 33,762,711 bytes · development certificate.

No account or developer tools needed. Use the linked files, not GitHub's Source code ZIP or the Latest label. Verify the file below before opening it. Follow your system installer. If unsure about a warning, stop; do not disable security protections. No macOS, iOS or Linux installer.

**Trial limits:** Real Windows installs, in-place upgrades and uninstall have not been tested. Android installs, upgrades, file permissions and access to saved AI keys after an upgrade have not been verified on a physical device. Packaged desktop tests and APK signing checks do not replace those tests. Start with fictional entries.

## Keep your records

1. Export a JSON backup in **Settings & backup** before upgrading. Save it away from the app. Keep original attachments separately. Keys, AI settings and attachment contents are not in that backup. Keep access to your provider accounts. **Do not uninstall or clear storage.**
2. Windows: save edits and quit, then run the installer in the same account and location. Android: open the APK on the same device and choose **Update**. This APK shares the 2.6.1 package ID and test signer. Stop on signature, downgrade or data removal warnings. Android 2.6.0 and earlier trial users need a manual download; no intermediate version is required if the existing installation is compatible.
3. Check the version, jobs, recent notes, attachments and AI configuration. If a list looks empty, check filters, archives and device account before making changes. Preserve the old backup.

**Help & about** lets you check manually on supported versions (including Windows 2.6.0 and Android 2.6.1). Allow pre-releases and check ignored versions. Optional foreground checks run at most once per 24 hours. A notice opens GitHub; it never installs an update.

## Verify the download

In the download folder, run the PowerShell line for your file. Compare the entire value with the EXE or APK digest, not the Android signing certificate. A matching digest identifies the file; it isn't an independent security guarantee.

**Windows EXE · SHA-256**

`f8708eec0280af44f5df5668231186945f4938c59361c9094edb24bc22c3f7ba`

**Android APK · SHA-256**

`3a9d2e43d12e4339a4276a127a201d64ce9cdea3a6d9ce1cd76e9729ac9c66d6`

**Android certificate · SHA-256**

`fde52feb5504b0aae58de3856dc6902d6fa52b75af26f00ec0fe20cd347520ae`

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-Setup-2.7.0.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-2.7.0-android-trial.apk"
```

[SHA256SUMS.txt](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/SHA256SUMS.txt) · [TEST-RESULTS.md](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/TEST-RESULTS.md) · [TEST-RESULTS.json](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/TEST-RESULTS.json)
