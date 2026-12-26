# Offer King 2.8.0 · 候选试用版

2026-12-26 · [Windows x64](https://github.com/YCC-Lover/Offer-King/releases/download/v2.8.0/Offer-King-Setup-2.8.0.exe) · [安卓 APK](https://github.com/YCC-Lover/Offer-King/releases/download/v2.8.0/Offer-King-2.8.0-android-trial.apk) · [操作实录 MP4](https://github.com/YCC-Lover/Offer-King/releases/download/v2.8.0/Offer-King-2.8.0-Demo.mp4) · [发布页](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.8.0)

**已有记录请先读[原位升级指南](DOWNLOAD.md#upgrade)。** 先导出 JSON，保留原件与密钥，不卸载，不清除数据。Windows 未正式签名，安卓使用原开发测试签名。真实安装与安卓真机未验收。

## 一天的求职安排，从首页开始

有记录时，下一项和接下来七天的日期在最上方。点具体日期只看那一天，点「七日安排」标题看从今天开始的七天。待办列表可以单独看逾期、今天或未来七天。第一次打开则从创建、批量录入或导入备份开始。

![新版首页：下一件事、七日安排、待办筛选和投递总览](https://raw.githubusercontent.com/YCC-Lover/Offer-King/41d797dc83e0f7ae1b099100ac2130682dea920b/docs/images/33-today.png)

## 从跟进到比较

- **桌面**：侧栏可收起，短窗口把筛选收进工具区。每一列独立滚动，在岗位卡片上选阶段、跟进或进入详情。
- **手机**：常用页面在底栏，用「更多」进入其他工具。看板按阶段切换，弹窗把底部操作留在可见区域。
- **对比**：在双 Offer PK 和表格之间切换。表头和首列保持可见，调整个人偏好后明确保存。城市生活、薪资分析和到手工资的数字各有用途，[示例演练](COMPARE.md)会带你逐项核对。
- **可读性**：浅色、深色、跟随系统，90%–125% 字号和中英日韩界面。切换语言不改个人记录。交互反馈遵循系统减少动态效果设置。

![看板上的笔试、初面和复试列](https://raw.githubusercontent.com/YCC-Lover/Offer-King/41d797dc83e0f7ae1b099100ac2130682dea920b/docs/images/39-board.png)

[图解与分段时间点](QUICKSTART.md#video) · [深色和手机预览](images/README.md) · [AI 配置与费用](AI-SETUP.md)

## 老用户怎样收到提醒？

Windows 2.5.4 起、安卓试用版 2.6.1 起，打开「帮助与关于 → 应用更新」，允许候选版并点「检查更新」。旧版无此入口或安卓不高于 2.6.0 时，直接下载对应包。2.8.0 改进了更新面板定位、忽略恢复和渠道说明，不会替你更改更新偏好。开启自动检查后仅在使用期间查询，每 24 小时最多自动一次。没有后台推送或自动安装。[排查提醒](DOWNLOAD.md#notice)

<a id="checks"></a>

## 已验证与未验证

| 范围 | 实际验证 |
| --- | --- |
| 构建与测试 | 桌面与移动生产构建、类型和静态检查通过。1,330 项单元与组件测试通过。Node 测试 315 通过、4 项按环境跳过。安卓原生更新模块 110 个 JVM 检查通过。 |
| Windows | 开发版桌面 6 项、打包版 29 项通过，覆盖多语言、字号、布局、滚动、筛选、复盘和保存。使用合成数据做 2.7.0 → 2.8.0 解包程序同目录重启测试，检查记录、附件路径及两套模拟加密配置。不是运行安装向导的验收。 |
| 安卓 | APK 构建、版本、包名、开发证书、对齐和资源核对；与 2.7.0 比对签名。手机样式的触控、复盘和重载为浏览器模拟。 |
| 素材 | 25 张新版截图、短动图与约 29 秒操作实录。只用虚构资料。教程里的五个表格示例已用实际导入逻辑核对。 |

**未验收：** Windows 安装器真实首次安装、覆盖安装、卸载；安卓真机首装、升级、授权、返回键、前后台切换、外部浏览器交接及升级后 AI 配置解密；真实付费 AI 调用。不要求关闭系统防护。此次仅发布 Windows x64 与 Android。

[下载与校验](DOWNLOAD.md#verify) · [验证报告](https://github.com/YCC-Lover/Offer-King/releases/download/v2.8.0/TEST-RESULTS.md) · [报告 JSON](https://github.com/YCC-Lover/Offer-King/releases/download/v2.8.0/TEST-RESULTS.json) · [反馈指南](../CONTRIBUTING.md) · [历史版本](../CHANGELOG.md)
