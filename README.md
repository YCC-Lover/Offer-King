<div align="center">

<img src="docs/images/00-brand.png" alt="Offer King 皇冠标志" width="84" height="84">

# Offer King

**今天该跟进谁，面试后记什么，拿到 Offer 怎么选。**

一款本机保存的个人求职助手。把正在投的岗位、下一次面试和要回复的 Offer 放在一起。

[简体中文](README.md) · [English](docs/i18n/en/README.md) · [日本語](docs/i18n/ja/README.md) · [한국어](docs/i18n/ko/README.md)

**[Windows x64 下载](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-Setup-2.7.0.exe)**　·　**[安卓 APK 下载](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/Offer-King-2.7.0-android-trial.apk)**

[2.7.0 候选试用版](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.7.0) · [下载与校验](docs/DOWNLOAD.md) · [第一次使用](docs/QUICKSTART.md) · [升级保留数据](docs/DOWNLOAD.md#upgrade) · [AI 配置](docs/AI-SETUP.md)

</div>

> [!IMPORTANT]
> **2.7.0 为候选试用版**，请用上方直达链接，右侧 Latest 指向旧稳定版。Windows 安装包未正式签名，安卓为开发测试签名。Windows 真实首装、覆盖、卸载和安卓真机首装、覆盖、升级后 AI 配置可用性均**尚未验收**。旧用户先导出 JSON，保留附件原件；不要先卸载或清除数据。[已测与未测](docs/RELEASE-2.7.0.md#checks)

[![Offer King 首页：下一场复试、七日安排和逾期、今天、未来七天待办](docs/images/23-today.png)](docs/QUICKSTART.md)

无需注册 Offer King 账号，也不必配置 AI。每台设备从自己的空记录开始，不做云同步。截图使用虚构资料。

## 试试这三个新入口

| 你现在遇到的事 | 打开这里 | 可以直接做什么 |
| --- | --- | --- |
| 投了十几家公司，表格不想重抄 | [批量录入](docs/QUICKSTART.md#paste) | 从表格复制，最少只要公司、岗位两列。先预览查重，再勾选保存，最多 100 条。 |
| 刚收到笔试通知，怕撞上另一场面试 | [求职日程](docs/QUICKSTART.md#schedule) | 按日期看待办和 Offer 回复截止，同一分钟的安排有提示。没定时间的事项也能找回来。 |
| 复试前忘了上次聊了什么 | [准备与复盘](docs/QUICKSTART.md#review) | 回看上一轮、核对准备清单。面试后记下问题、改进和结果，同时安排下一步。 |

这些操作都在本机完成。批量录入不触发自动调研；保存复盘不会替你更改求职阶段或接受 Offer。

<details>
<summary><strong>从表格开始：复制这三行，先看预览</strong></summary>

在首页点「批量录入」，粘贴后选择「预览与查重」。只想体验就取消，不需要保存示例。

```text
公司 | 岗位 | 城市 | 阶段 | 下一事项
松屿科技 | 产品设计师 | 杭州 | 复试 | 准备作品集
北辰创想 | 交互设计师 | 上海 | 笔试 | 提交笔试方案
```

[如何同时带上提醒时间、来源和自定义阶段](docs/QUICKSTART.md#paste)

</details>

## 手机上也能接着跟进

<p align="center">
  <img src="docs/images/29-phone-home.png" width="30%" alt="手机首页与七日安排">
  <img src="docs/images/30-phone-schedule.png" width="30%" alt="手机日程，按日期查看待办">
  <img src="docs/images/31-phone-board.png" width="30%" alt="手机看板的阶段切换与快速操作">
</p>

手机底部可直接进「日程」「看板」和「Offer」。「更多」里有完整导航。以上为移动界面浏览器模拟，非安卓真机截图。电脑和手机各自保存，不会自动同步；要迁移，请看[备份范围](docs/PRIVACY.md#backup)。

## 拿到两个 Offer，怎么选？

- **先看收入。** 对比常态年包和含签字费的首年总包，按自己的缴费基数、比例和扣除参数试算到手工资。
- **再看生活。** 填入真实的住房和通勤预算，比较不同城市的结余。用公司排行、风险资料和双 Offer PK 辅助取舍。
- **最后核实。** 工资结果是输入条件下的估算；风险信息与 AI 建议需要核实。重要条件以书面文件为准。

[跟着示例比较两份 Offer](docs/COMPARE.md) · [看完整功能和界面](docs/FEATURES.md) · [查看更新内容](CHANGELOG.md) · [后续计划](ROADMAP.md)

## 少手填，不一定要用 AI

如果只有一份招聘简章，在「新增投递」里粘贴招聘文字，先用**本机识别字段**。已有表格用批量录入。希望自动调研公司、联网补全岗位或提取长段原文时，再按[AI 配置指南](docs/AI-SETUP.md)选择服务。

安装包不附带共享密钥。云端模型与搜索需要你自己的配置，可能消耗额度或收费。联网能力、费用与隐私边界见[数据与隐私](docs/PRIVACY.md)。

## 下载、更新与反馈

- [Windows 10/11 x64 与安卓下载中心](docs/DOWNLOAD.md) · [本版校验文件](https://github.com/YCC-Lover/Offer-King/releases/download/v2.7.0/SHA256SUMS.txt) · [历史版本](https://github.com/YCC-Lover/Offer-King/releases)
- 发布页里的 `Source code` 是公开说明仓库的快照，不是安装包。当前没有 macOS、iPhone、iPad 或 Linux 安装包。
- Windows 2.6.0 和安卓 2.6.1 可检查后续候选版；安卓 2.6.0 及更早的试用用户请手动覆盖到本版。提醒只打开官方发布页，不会静默安装。
- [常见问题](docs/FAQ.md) · [报告问题](https://github.com/YCC-Lover/Offer-King/issues/new?template=bug_report.yml) · [提功能建议](https://github.com/YCC-Lover/Offer-King/issues/new?template=feature_request.yml) · [文档中心](docs/README.md)

**反馈请用虚构资料。** 不要公开上传备份、密钥、联系人、简历或未打码截图。安全问题请走[私密报告](SECURITY.md)。

---

[试用与反馈约定](CONTRIBUTING.md) · [使用许可](LICENSE.md) · [第三方许可](THIRD-PARTY-NOTICES.txt) · [演示图说明](docs/images/README.md)
