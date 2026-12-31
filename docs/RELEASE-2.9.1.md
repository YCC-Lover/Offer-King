# Offer King 2.9.1 · AI 配置增强

2026-12-31 · **候选试用版（Pre-release）** · [官网图解](https://offerking.actualelephant1.chatgpt.site/#ai) · [Windows x64](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-Setup-2.9.1.exe) · [安卓试用 APK](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-android-trial.apk) · [完整发布页](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1)

> [!IMPORTANT]
> 先保存修改，[导出备份](DOWNLOAD.md#upgrade)，另存附件并保留访问服务商账号的方式。**不要先卸载或清除应用数据。** Windows 未正式签名，安卓沿用原开发测试签名。未验收真实安装和安卓真机。

## 这次先决定：要不要查网页？

只想记面试？原来的求职特刊首页、表格导入、本机识别、日程和 Offer 对比都能继续用，无需账号或密钥。想少手填，则在「设置与备份 → AI 调研」选一个起点。

| 场景 | 新版操作 |
| --- | --- |
| 有一份很长的招聘原文 | [用一把模型密钥](AI-SETUP.md#one-key)，不必先开通搜索。粘贴前去掉个人信息，提取后逐项核对，保存才写入。 |
| 只有公司和岗位名 | [添加搜索](AI-SETUP.md#start)后核对来源。已有兼容模型时可以单独配 Tavily，无需重新应用整套预设。 |
| 已经有自己的服务 | [选择服务模板](AI-SETUP.md#models)，按名称筛选可用模型或手动输入 ID。单独测试模型，再分配用途。 |

![三条起步路线](images/61-ai-start.png)

## 先看生效范围，再决定是否保存

- 四张任务卡分别说明原文提取、岗位联网补全、公司综合调研和公司风险调研使用的模型及缺项。原文和岗位联网共用岗位模型。
- 「用于岗位并保存」不替换独立指定的公司和风险模型。修改默认模型只影响跟随默认的任务。改变自动调研偏好是另一项操作。
- 既有官方配置保留。切换服务地址不会把旧密钥带到新地址。原文检查和联网检查分开，检查使用示例文字，不取你的真实岗位。
- 云端提取会发送你提供的原文；模型、搜索和连接检查可能收费。安装包不带共享密钥。[配置与排错](AI-SETUP.md#help) · [隐私边界](PRIVACY.md)

![Windows 打包版：在示例配置中核对实际使用的模型](images/62-ai-tasks.png)

## 更新提醒与数据

Windows 2.5.4 起、安卓试用版 2.6.1 起：在「帮助与关于 → 应用更新」启用候选提醒并检查更新。自动检查在前台运行，受检查间隔、网络、忽略和渠道设置影响，不是即时推送。更早版本可直接下载，安卓 2.6.0 不识别试用 APK。百度网盘目前仅有 2.9.0。

Windows 在原用户下退出旧版后沿用原安装位置；安卓在原设备和用户空间里只选「更新」。备份不含 API Key、模型设置或附件原件。重开后核对岗位、风险、附件、模型及任务分配。若提示卸载、签名冲突或清除资料，请停止。[逐项核对](DOWNLOAD.md#upgrade)

<a id="checks"></a>

## 已测与未测

- Windows 解包程序：使用隔离模拟资料验证 2.1.1、2.2.0、2.6.0、2.7.0、2.8.0 和 2.9.0 直接切换到 2.9.1 的记录与加密配置；另测三种 2.9.0 构建的任务偏好及重启。**不是运行安装向导的覆盖测试。**
- 安卓：`com.offerflow.mobile`、版本代码 `2009001`，已核对与 2.9.0 原试用版签名一致，完成资源、对齐和原生更新解析检查。手机界面为浏览器模拟。
- 未验收：Windows 真实首装、覆盖与卸载，安卓真机首装、覆盖、系统密钥解密、文件授权和浏览器交接。缺少 1.8.0 原程序，未完成其专项测试。未进行真实付费 AI 调用。
- [详细验证记录](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/TEST-RESULTS.md) · [安装包校验](DOWNLOAD.md#verify) · [反馈问题](../CONTRIBUTING.md) · [上一版](RELEASE-2.9.0.md)
