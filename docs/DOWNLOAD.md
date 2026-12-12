# 下载与升级 · Offer King 2.7.0

[简体中文](DOWNLOAD.md) · [English](i18n/en/DOWNLOAD.md) · [日本語](i18n/ja/DOWNLOAD.md) · [한국어](i18n/ko/DOWNLOAD.md)

[项目首页](../README.md) · [新手上路](QUICKSTART.md) · [保留旧记录](#upgrade) · [没有收到更新](#notice) · [AI 配置](AI-SETUP.md) · [排查问题](FAQ.md)

**候选试用版（Pre-release）**，2026-12-13（北京时间）。不设试用到期时间，不要求 Offer King 账号，基础功能不需要 AI 或开发工具。每台设备独立保存。

| 设备 | 点击下载 | 文件大小 | 发布状态 |
| --- | --- | ---: | --- |
| Windows 10 / 11 x64 | [Offer-King-Setup-2.7.0.exe](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-Setup-2.7.0.exe) | 112,141,897 字节 | NSIS，未正式数字签名 |
| Android | [Offer-King-2.7.0-android-trial.apk](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-2.7.0-android-trial.apk) | 33,762,711 字节 | 开发测试签名，最低 SDK 24，目标 SDK 36 |

**[打开 2.7.0 官方发布页](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.7.0)** · [离线指南](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/START-HERE.md) · [SHA-256 清单](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/SHA256SUMS.txt) · [验证报告](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/TEST-RESULTS.md) · [报告 JSON](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/TEST-RESULTS.json)

> [!WARNING]
> 真实 Windows 首装、覆盖安装和卸载未验收。安卓真机首装、覆盖安装、日常使用、文件授权及更新后 AI 解密未验收。候选包不适合作为重要资料的唯一存放位置。[已测与未测](RELEASE-2.7.0.md#checks)

## 第一次下载

1. 按上表点对应的文件。也可打开发布页，展开 **Assets**，选结尾为 `.exe` 或 `-android-trial.apk` 的文件。无需登录 GitHub。不要用 GitHub 的 `Source code` 压缩包安装，它仅是公开说明仓库的快照。
2. 核对来源、文件名和[校验值](#verify)。Windows 可能显示未知发布者；安卓可能提示来源或开发签名。遇到无法确认的警告请停止，**不要关闭系统安全防护**。
3. Windows 运行 EXE，按向导安装；安卓在手机下载 APK，由系统安装界面确认。若系统不允许，保留原状态并[反馈](../CONTRIBUTING.md)。目前没有 macOS、iPhone、iPad 或 Linux 安装包。
4. 第一次启动先用虚构岗位练习：[复制三行 → 预览 → 保存 → 关掉重开](QUICKSTART.md#paste)。不要一开始就输入敏感信息。想试 AI 时再按[配置指南](AI-SETUP.md)设置自己的服务。

<a id="upgrade"></a>

## 已有记录：先备份再升级

**不要先卸载。** 先在旧版「设置与备份 → 数据备份」手动导出 JSON，确认文件已保存到应用目录以外的安全位置。另存附件原件，确认可从自己的服务商账户重新取得或更换密钥。JSON **不含密钥、模型配置或附件原件**。

| 现有版本 | 怎么升级 | 为什么这样做 |
| --- | --- | --- |
| Windows 2.6.0 或更早 | 保存修改、正常退出，在同一 Windows 账户运行上面的 EXE，保留原安装位置和用户数据。 | 继续沿用原应用身份与存储。已用隔离合成资料验证 2.6.0 打包程序到 2.7.0 的同目录读取，未实测安装向导覆盖。 |
| 安卓 2.6.1 | 从更新提醒或上方链接下载新 APK，在原 App 上选择「更新」。 | 和上版的包名、开发证书一致，设计为原位保留本机数据库和密钥配置。 |
| 安卓 2.6.0 及更早试用版 | 手动下载本版 APK；系统确认能原位「更新」才继续，无需把 2.6.1 当必经步骤。 | 较早版本不能识别试用 APK 更新。只有原安装身份和签名兼容才可能覆盖。 |

若安卓提示签名冲突、版本降级、要求卸载或清除数据，**立即停止并保留旧版**。换手机、换系统账号、清除应用数据或卸载都可能使本机密钥和记录不可用。不要为了升级重填或重置已保存的密钥。

**升级后检查：** 在「帮助与关于」确认版本号；抽查一家公司、岗位阶段、最近流程、复盘、附件关联、评分和 AI 配置状态。若看起来空白，先清除搜索和筛选、查看归档并核对使用的设备和账户。不要覆盖旧备份。确实需要恢复时先看[合并导入说明](QUICKSTART.md#backup)。

<a id="notice"></a>

## 更新会自动发生吗？

- 有「帮助与关于 → 应用更新」的版本可手动检查。要看到本次候选包，请开启「同时接收候选试用版提醒」，确认没有忽略该版本。Windows 2.6.0、安卓 2.6.1 已支持相应提醒；没有入口就直接手动下载。
- 自动检查在使用 App 时进行，最多每 24 小时一次；不是系统推送。只打开匹配的 GitHub 发布页，不会后台下载、静默安装或调用 AI。
- 已在 2.7.0、关闭候选提醒、网络无法访问 GitHub、或忽略了该版时，不一定弹出提示。GitHub 的 **Latest** 可能是旧版，认准 [v2.7.0](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.7.0)。

<a id="verify"></a>

## 安装前先核对

下载到 Windows 后，在文件所在文件夹打开 PowerShell，按实际下载的文件任选一行：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-Setup-2.7.0.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-2.7.0-android-trial.apk"
```

逐字符比较，大小写不影响结果。手机也可以用可信的本地校验工具，或将安装包传到电脑校验。任何不匹配都请停止使用。文件哈希一致只说明文件匹配，不代表系统认证或真实安装验收。

```text
f8708eec0280af44f5df5668231186945f4938c59361c9094edb24bc22c3f7ba  Offer-King-Setup-2.7.0.exe
3a9d2e43d12e4339a4276a127a201d64ce9cdea3a6d9ce1cd76e9729ac9c66d6  Offer-King-2.7.0-android-trial.apk
```

<details>
<summary>进阶核对：安卓开发签名，不是 APK 文件哈希</summary>

包名 `com.offerflow.mobile`，versionCode `2007000`。证书 SHA-256 与 2.6.1 匹配：`fde52feb5504b0aae58de3856dc6902d6fa52b75af26f00ec0fe20cd347520ae`。这不是正式商店签名，不承诺将来能直接跨证书覆盖。

</details>

[所有历史发布](https://github.com/YCC-Lover/Offer-King/releases) · [隐私与数据边界](PRIVACY.md) · [反馈试用问题](https://github.com/YCC-Lover/Offer-King/issues/new?template=bug_report.yml)
