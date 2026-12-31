# CUTROOM｜用文案和本地素材制作短视频

**[下载旧版专用在线升级工具](https://github.com/qnwhageqlavs-jpg/cutroom-releases/releases/download/v1.0.0-beta.18/CUTROOM-Upgrade-Beta18.bat)**　·　[首次安装，下载 Windows 64 位程序](https://github.com/qnwhageqlavs-jpg/cutroom-releases/releases/download/v1.0.0-beta.18/CUTROOM-v1.0.0-beta.18-windows-x64.zip)

v1.0.0-beta.18 预发布版 · Windows 10 / 11

[发行说明与附件](https://github.com/qnwhageqlavs-jpg/cutroom-releases/releases/tag/v1.0.0-beta.18) · [安装包 SHA-256](https://github.com/qnwhageqlavs-jpg/cutroom-releases/releases/download/v1.0.0-beta.18/CUTROOM-v1.0.0-beta.18-windows-x64.zip.sha256) · [操作手册](docs/user-guide/cutroom-user-guide.md) · [常见问题](docs/user-guide/cutroom-user-guide.md#troubleshooting)

| 你的情况 | 怎么开始 |
| --- | --- |
| 旧版首次升级到 Beta18 | [下载旧版专用在线升级工具](https://github.com/qnwhageqlavs-jpg/cutroom-releases/releases/download/v1.0.0-beta.18/CUTROOM-Upgrade-Beta18.bat)，保存到本机并双击一次，不用手动下载 ZIP。[升级说明](docs/user-guide/cutroom-user-guide.md#upgrade) |
| 已装 Beta18，以后更新 | 双击原安装目录中的 `产品更新升级.bat`。有兼容新版时自动下载、校验、备份并升级。 |
| 第一次安装 | 下载[程序 ZIP](https://github.com/qnwhageqlavs-jpg/cutroom-releases/releases/download/v1.0.0-beta.18/CUTROOM-v1.0.0-beta.18-windows-x64.zip)，完整解压到可写的固定位置，双击 `安装CUTROOM.bat`。完成后用桌面图标启动。 |

> 升级前保存草稿，等待任务结束，退出已连接的助手和预览播放器，备份重要素材与配置。请保留原安装目录和素材位置。若提示助手占用，请保存工作，断开提示中的 CUTROOM 连接，或从托盘退出对应助手。程序会自动复查，超时后可再次双击。无需批量关闭 Python 进程。 不要用解压文件覆盖原目录。绿色 Code 按钮及 Source code 归档只含公开文档。

## 选一条路线开始

| 手头的材料 | 选择路线 | 制作目标 |
| --- | --- | --- |
| 竖屏口播 MP4 和对应文案 | 口播混剪 | 保留数字人或真人原声，增加字幕、重点词和补充镜头 |
| 文案、本地素材和可用的配音服务 | 实拍混剪 | 用实拍镜头、配音和字幕制作横屏或竖屏短片 |

## 四步做出第一条短片

首次使用建议先做 15 到 30 秒，选快速包装熟悉流程。

1. **文案与声音**　核对原稿。口播检查原声，实拍混剪选择音色并试听。
2. **定分镜**　检查每句旁白和画面是否对应，必要时换镜头或调整片段。
3. **调包装**　从 8 套风格中选一套，选择快速包装或智能包装，生成整片预览。完整播放预览，确认字幕、音乐和前后镜头后，点「生成成片，去审片与导出 →」。
4. **审片与导出**　等成片和技术检查完成，在工作台播放当前版本，按提示确认审片。点「导出 MP4 发布包」，等到「交付包已导出」，再打开视频核对画面和声音。也可以[导出剪映工程](docs/user-guide/cutroom-user-guide.md#checklist)。

智能包装可能产生模型费用。口播混剪的画面留在本机，原稿文字仍会发送给模型。点击前请核对[发送范围和费用](docs/user-guide/cutroom-user-guide.md#packaging)。

## 帮助与反馈

- 工作台右上角的「帮助与反馈」提供使用手册和报错日志。网页无法打开时，可运行安装目录的 `导出报错日志.bat`。
- 直接使用工作台无需安装 Skill。需要连接 AI 助手时，请按[助手接入说明](docs/user-guide/cutroom-user-guide.md#agent-mode)下载配套 Skill 并配置 MCP。
- [更新记录](CHANGELOG.md) · [管理员维护说明](docs/operations/cutroom-maintenance.md) · [历史版本](https://github.com/qnwhageqlavs-jpg/cutroom-releases/releases)

本仓库用于程序发行，公开下载不等于开源授权。请勿在公开 Issues 上传原片、任务备份、报错日志或账号信息。
