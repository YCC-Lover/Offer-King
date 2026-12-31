# 下载与升级 · Offer King 2.9.1

[简体中文](DOWNLOAD.md) · [English](i18n/en/DOWNLOAD.md) · [日本語](i18n/ja/DOWNLOAD.md) · [한국어](i18n/ko/DOWNLOAD.md)

[官网](https://offerking.actualelephant1.chatgpt.site/#download) · [项目首页](../README.md) · [第一次安装](#first) · [保留数据升级](#upgrade) · [检查更新](#notice) · [核对文件](#verify) · [AI 设置](AI-SETUP.md)

**2026-12-31 · 候选试用版（Pre-release）**。无需登录 GitHub 或注册应用账号，不需要 Node、JDK 或 AI 密钥。一个设备选一个包。**2.9.1 的下载入口是 GitHub。官网折叠区的百度网盘仅有 2.9.0 旧包，请勿用它升级或降级。**

**下载到一半断开？** 先在系统浏览器中打开本页，换用能稳定访问 GitHub 的网络，在下载管理器里继续下载，完成后[比对文件大小与 SHA-256](#verify)。官网能打开，不代表当前网络也能下载 GitHub 的大文件。

### [Windows x64 · 下载 EXE](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-Setup-2.9.1.exe)

Windows 10 / 11 x64 · 约 107 MiB · NSIS 安装包，未正式签名。

### [安卓 · 下载 APK](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-android-trial.apk)

最低 SDK 24，目标 36 · 约 32 MiB · 通用 APK，沿用 2.9.0 开发测试签名。

[官方发布页与全部文件](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1) · [2.9.0 操作演示 MP4](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.0/Offer-King-2.9.0-Demo.mp4) · [离线 AI 图文指南 ZIP](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-AI-Guide.zip) · [入门说明](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/START-HERE.md) · [SHA-256 清单](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/SHA256SUMS.txt) · [验证报告](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/TEST-RESULTS.md) · [报告 JSON](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/TEST-RESULTS.json)

> [!WARNING]
> 真实 Windows 首装、覆盖安装及卸载，安卓真机首装、覆盖、文件授权和更新后 AI 配置可用性均未验收。不要把候选包当成重要资料的唯一副本。[验证范围与限制](RELEASE-2.9.1.md#checks)

<a id="first"></a>

## 第一次安装

1. 用上方直达链接，或进入 [v2.9.1](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1) 的 **Assets**，选以 `.exe` 或 `-android-trial.apk` 结尾的文件。**Latest 可能是更早的稳定版**。不要下载 `Source code`：那是公开说明仓库的快照。暂不提供 macOS、iOS 或 Linux 安装包。
2. 核对文件名和[校验值](#verify)。Windows 可能显示未知发布者，安卓可能提示安装来源或开发签名。不能确认来源或系统阻止时请停止，不要关闭安全防护。
3. Windows 运行 EXE 按向导安装；安卓在手机上打开 APK，由系统安装界面确认。首次使用从空记录开始。先用[虚构示例](QUICKSTART.md#paste)试一次，保存后关闭重开，确认记录可见。AI 可稍后[自行配置](AI-SETUP.md)。

<a id="upgrade"></a>

## 已有记录：先备份，再原位升级

**不卸载，不清除应用数据。** 在旧版保存所有修改，打开「设置与备份 → 数据备份」，手动导出 JSON 到应用目录以外的安全位置。安卓使用分享面板时确认文件已实际保存。附件原件另存，提前确认自己可以重新获取或更换密钥。**JSON 不含 API Key、模型配置或附件文件。**

### Windows

1. [检查更新](#notice)或[直接下载 2.9.1 EXE](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-Setup-2.9.1.exe)。保存并正常退出旧版。
2. 在**同一 Windows 账户**中运行安装包，沿用原安装位置，拒绝清空用户数据的选项。
3. 打开「帮助与关于」确认版本号。已用 10 个旧版的解包程序和合成资料检查直接升级路径，不用逐个安装中间版本。[哪些版本已检查？](RELEASE-2.9.1.md#checks) **未实测安装向导覆盖，务必先备份。**

### 安卓

1. **2.6.1、2.7.0、2.8.0 和 2.9.0** 可用候选版提醒进入发布页；**2.6.0 及更早的试用版**不能识别试用 APK，请[手动下载新版](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-android-trial.apk)。原安装兼容时不需要中间版本。
2. 在原设备、原用户空间打开 APK。只有系统提示对原应用进行 **「更新」** 时才继续。已核对 2.5.4、2.6.0、2.6.1、2.7.0、2.8.0、2.9.0 的官方试用 APK：包名与开发测试证书和 2.9.1 一致，版本号均更低。**这不等于已做真机更新测试。**
3. 若提示签名不一致、降级、需要先卸载或清空数据，**停止并保留旧版**。不要通过关闭系统防护或卸载来绕过提示。

### 升级后用这份清单复核

- [ ] 「帮助与关于」显示 2.9.1，旧公司、岗位阶段、复盘、下一事项和个人评分还在。
- [ ] 抽查附件是否能打开。文件移动或安卓文档权限变化后可能需要重新关联。
- [ ] 「设置与备份 → AI 调研」核对四张任务卡里的生效模型、搜索配置与自动调研开关。不必为了验证升级付费测试，也不用重新提交整套起步配置。**正常原位升级的设计是保留本机记录和 AI 配置**，不是靠 JSON 恢复密钥。无需为升级而重置或公开密钥。

看起来空白时先核对系统账户、设备、搜索、筛选和归档。不要立刻导入、覆盖旧备份或清除数据。确需恢复时先读[合并导入说明](QUICKSTART.md#backup)。

<a id="notice"></a>

## 为什么还没收到更新提醒？

1. 支持候选检查的旧版（Windows 2.5.4 起、安卓试用版 2.6.1 起）打开 **帮助与关于 → 应用更新**。手机从「更多」进入。没有此入口就直接下载。
2. 勾选 **同时接收候选试用版提醒**，点击 **检查更新**。如果以前忽略过这个版本，先恢复提醒。关闭自动检查时也可手动检查。
3. 提示发现新版后，点「查看新版」→「打开官方发布页」，选择对应平台的安装包。旧版可能需要在帮助页向下滚动；2.8.0 起，「查看新版」会直接定位到更新面板。

**前台检查不等于已安装。** 升级提示应指向 [v2.9.1 候选发布页](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1)，Windows 文件名为 `Offer-King-Setup-2.9.1.exe`，安卓为 `Offer-King-2.9.1-android-trial.apk`。

![Windows 2.9.0 收到 2.9.1 提醒：可查看新版、打开官方发布页或忽略此版本](images/65-update-from-290.png)

上图为 **Windows 2.9.0 联网检查实拍**。左边「当前版本」仍显示 2.9.0 是正常的，安装新版后才会变化。安卓旧版已用同一份公开清单验证版本匹配，未做真机测试。

**注意安装来源。** 若你装的是独立试装包或另一个签名的版本，它可能与原应用并存，不能以该包的数据目录或密钥状态判断升级是否成功。请保留原应用，核对资料后再决定下一步。

这是**前台查询，不是即时系统推送**。启用自动检查后，使用应用时最多每 24 小时自动检查一次。只访问官方仓库的公开版本信息，不发送求职记录、不调用 AI、不自动下载或安装。已经是 2.9.1、只看正式版、忽略该版本或 GitHub 网络不可用时可能没有提示。网络恢复后可以再试，或打开[指定发布页](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1)。

<a id="verify"></a>

## 安装前先核对

文件大小：Windows EXE 为 112,185,277 字节，Android APK 为 33,866,703 字节。下载到 Windows 后，在文件所在文件夹打开 PowerShell，按实际下载的文件任选一行：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-Setup-2.9.1.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-2.9.1-android-trial.apk"
```

逐字符比较，大小写不影响结果。手机也可以用可信的本地校验工具，或将安装包传到电脑校验。任何不匹配都请停止使用。文件哈希一致只说明文件匹配，不代表系统认证或真实安装验收。

```text
c6255c19ffd096d792b308482ef7ec3758f20a7a5224b1ab6e5b98661d1c4ce9  Offer-King-Setup-2.9.1.exe
62252d51b21fe942692f8794f0936e9fb6b0eea5616b01bffedd320801ab1e3d  Offer-King-2.9.1-android-trial.apk
```

<details>
<summary>进阶核对：安卓开发签名，不是 APK 文件哈希</summary>

包名 `com.offerflow.mobile`，versionCode `2009001`。证书 SHA-256 与 2.9.0 匹配：`fde52feb5504b0aae58de3856dc6902d6fa52b75af26f00ec0fe20cd347520ae`。这不是正式商店签名，不承诺将来能直接跨证书覆盖。

</details>

[所有历史发布](https://github.com/YCC-Lover/Offer-King/releases) · [隐私与数据边界](PRIVACY.md) · [反馈试用问题](https://github.com/YCC-Lover/Offer-King/issues/new?template=bug_report.yml)
