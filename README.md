<div align="center">

<img src="docs/images/00-brand.png" width="76" height="76" alt="Offer King 皇冠标志">

# Offer King

**每次投递，都有下一步。**

[逛官网 · 求职特刊](https://offerking.actualelephant1.chatgpt.site/) · [用示例表格试一遍](https://offerking.actualelephant1.chatgpt.site/#quickstart) · [看新版截图](docs/images/README.md)

[简体中文](README.md) · [English](docs/i18n/en/README.md) · [日本語](docs/i18n/ja/README.md) · [한국어](docs/i18n/ko/README.md)

**[Windows x64 ↓](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-Setup-2.9.1.exe)　·　[安卓 APK ↓](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-android-trial.apk)**

[2.9.1 候选试用版](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1) · [29 秒日常操作演示 · 2.9.0](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.0/Offer-King-2.9.0-Demo.mp4)

[新版 AI 图解](docs/AI-SETUP.md) · [下载与校验](docs/DOWNLOAD.md#verify) · [保留数据升级](docs/DOWNLOAD.md#upgrade) · [更新提醒](docs/DOWNLOAD.md#notice)

</div>

<p align="center">
  <a href="https://offerking.actualelephant1.chatgpt.site/#download"><img src="docs/images/60-offer-king-qr.png" width="180" height="180" alt="扫码打开 Offer King 官网，选择 Windows 或安卓试用版"></a><br>
  扫码访问官网 · <a href="https://offerking.actualelephant1.chatgpt.site/#download">手机点此下载试用版</a>
</p>

面试通知散在聊天记录里，哪一场要先准备？把表格粘进来，点日期看当天的安排，面试后顺手约好下一次跟进。拿到多个 Offer，再把收入、房租和个人偏好放在一起比。

**不用注册，AI 可选。** 岗位、日程和对比可以离线使用。每台设备独立保存，电脑和手机不会自动同步。

> [!IMPORTANT]
> **这是候选试用版，不是 Latest 稳定版。** Windows 未正式签名，安卓为开发测试签名。真实首装、覆盖安装和安卓真机尚未验收。升级前先导出 JSON，保留附件原件和自己的密钥，不要先卸载。[已测与未测](docs/RELEASE-2.9.1.md#checks)

[![求职特刊首页：下一场复试、七日安排、待办分组和投递总览。点击看图文教程。](https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/33-today.png)](docs/QUICKSTART.md)

<details>
<summary><strong>展开 10 秒动图｜从今天的待办，跳到指定日期和看板</strong></summary>

![操作演示：筛选今天或未来七天，点击日历日期进入日程，再打开求职看板](https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/50-workflow.gif)

[下载完整演示 · 29 秒 / 约 2.3 MiB / 中文字幕、无声](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.0/Offer-King-2.9.0-Demo.mp4) · [看带时间点的图解](docs/QUICKSTART.md#video)

</details>

## 2.9.1 · AI 配置增强

不必为了摘出岗位要求，先配齐一整套联网服务。打开 **设置与备份 → AI 调研**，根据手里的资料选择：

| 你手里有 | 如何开始 |
| --- | --- |
| 表格或一小段招聘信息 | [本机识别与批量录入](docs/AI-SETUP.md#local)，不用密钥。 |
| 一份长招聘原文 | [只提取原文](docs/AI-SETUP.md#one-key)，用自己的 OpenRouter 密钥即可，不需要搜索密钥。 |
| 公司和岗位名，想找公开来源 | [配置联网调研](docs/AI-SETUP.md#start)，查看搜索服务与模型，再决定是否开启自动调研。 |
| 自己的模型或已有密钥 | [选择服务模板](docs/AI-SETUP.md#models)，筛选模型、单独测试并分配用途。原有 DeepSeek 与百炼配置可以保留。 |

[![AI 调研：有招聘原文、需要搜索、使用自己的模型。点击查看图文步骤。](docs/images/61-ai-start.png)](docs/AI-SETUP.md)

**已经在用旧版？** 先导出 JSON，单独保留附件及密钥获取方式。Windows 使用原账户和安装位置；安卓只在系统提示更新原应用时继续。正常原位升级沿用本机数据和加密配置，JSON 不含密钥、模型设置或附件原件。**不要先卸载或清除数据。** [分平台核对清单](docs/DOWNLOAD.md#upgrade)

[三种配置图解](https://offerking.actualelephant1.chatgpt.site/#ai) · [离线中文指南 ZIP](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-AI-Guide.zip) · [切换任务与费用提示](docs/AI-SETUP.md#legacy)

## 继续用熟悉的求职特刊

| 想做的事 | 在 2.9.1 里这样做 |
| --- | --- |
| 今天先做哪件事？ | 首页置顶下一项，点「今天」看待办；点「七日安排」里的某一天，直接进入[当天日程](docs/QUICKSTART.md#schedule)。 |
| 怎么在小窗口里看更多岗位？ | 收起桌面侧栏，横向浏览[求职看板](docs/FEATURES.md#board)，每一列都能独立滚动。手机直接切换阶段。 |
| 这两份 Offer 到底差在哪？ | 从[双 Offer PK](docs/COMPARE.md#pk)切到对比表格。先核对常态年包与首年收入，再看[到手工资](docs/COMPARE.md#net)和[城市预算](docs/COMPARE.md#city)。 |
| 旧版怎么找到更新？ | 在「帮助与关于 → 应用更新」启用候选提醒，点「检查更新」。从 2.8.0 起，「查看新版」直接定位到更新面板。[看截图和版本范围](docs/DOWNLOAD.md#notice) |

[2.9.1 功能说明](docs/RELEASE-2.9.1.md) · [深色模式与四语界面](docs/images/README.md) · [历次更新](CHANGELOG.md)

## 第一次试，先花一分钟

1. 在首页点 **批量录入**，粘贴下面的表头和两行岗位。也可以用 Excel 直接复制单元格，最少只要公司和岗位两列。
2. 点 **预览与查重**。只想看看就取消；要继续体验，勾选两条示例后确认。批量录入不会调用 AI。
3. 打开岗位，给下一事项加一个提醒时间并保存。去首页点那一天，试试 **准备与复盘**。

```text
公司 | 岗位 | 城市 | 阶段 | 下一事项
松屿科技 | 产品设计师 | 杭州 | 复试 | 准备作品集
北辰创想 | 交互设计师 | 上海 | 笔试 | 提交笔试方案
```

[带日期和重复项的示例](docs/QUICKSTART.md#paste) · [从招聘文字提取字段](docs/AI-SETUP.md#local) · [备份与恢复](docs/QUICKSTART.md#backup)

## 手机上的同一套操作

<p align="center">
  <img src="https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/47-phone-home.png" width="30%" alt="手机首页：准备与复盘、七日安排">
  <img src="https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/48-phone-schedule.png" width="30%" alt="手机求职日程：按日期看面试和截止">
  <img src="https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/49-phone-board.png" width="30%" alt="手机看板：切换阶段、快速跟进">
</p>

手机底部直达日程、看板和 Offer，其他页面从「更多」进入。图为 **2.9.0 移动界面的触控模拟，2.9.1 沿用该布局**，不是安卓真机截图。截图和视频里的公司、岗位与金额均为虚构示例。

## 下载、隐私与反馈

- **安装与更新：** [选安装包、核对 SHA-256](docs/DOWNLOAD.md#verify) · [下载校验清单](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/SHA256SUMS.txt) · [历史发布](https://github.com/YCC-Lover/Offer-King/releases)。发布页的 `Source code` 是说明仓库的快照，不能安装。暂不提供 macOS、iOS 和 Linux 版。
- **AI 按需使用：** [配置自己的模型与搜索](docs/AI-SETUP.md)。安装包不含共享密钥，联网模型可能收费。了解[何时联网、哪些数据不会备份](docs/PRIVACY.md)。
- **试用反馈：** [常见问题](docs/FAQ.md) · [报告故障](https://github.com/YCC-Lover/Offer-King/issues/new?template=bug_report.yml) · [建议功能](https://github.com/YCC-Lover/Offer-King/issues/new?template=feature_request.yml) · [反馈约定](CONTRIBUTING.md)。请使用虚构资料，不公开密钥、备份、联系方式或未打码的截图。安全问题请走[私密报告](SECURITY.md)。

[使用中心](docs/README.md) · [全部功能](docs/FEATURES.md) · [后续方向](ROADMAP.md) · [使用许可](LICENSE.md) · [第三方许可](THIRD-PARTY-NOTICES.txt)
