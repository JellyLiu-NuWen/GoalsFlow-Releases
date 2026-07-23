# GoalsFlow 版本与发布记录

本仓库只存放 **GoalsFlow 桌面端** 的已签名安装包、更新清单和版本说明，不包含源码。

GoalsFlow 是 Windows 桌面端「磁吸任务贴」：把今日任务、目标、KPI / OKR、工作记录和 AI 用量监控收成一块可吸附的小窗，并支持后台同步、备份与自动更新。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本 | `1.0.0` |
| 发布页 | [GoalsFlow 1.0.0](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/tag/v1.0.0) |
| 更新清单 | [latest.json](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/latest/download/latest.json) |
| 发布日期 | 2026-07-23 |

### 下载

- **推荐安装包（NSIS）**：[GoalsFlow_1.0.0_x64-setup.exe](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/download/v1.0.0/GoalsFlow_1.0.0_x64-setup.exe)
- MSI 安装包：[GoalsFlow_1.0.0_x64_en-US.msi](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/download/v1.0.0/GoalsFlow_1.0.0_x64_en-US.msi)
- 便携版 EXE：[GoalsFlow.exe](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/download/v1.0.0/GoalsFlow.exe)

> 自动更新默认使用 NSIS 安装包。首次从 `0.1.0` 升级到 `1.0.0` 时，请先手动安装一次；之后应用内即可自动检测并更新。

## 界面预览

> 下面三处预留了截图位置。你把图片放进仓库 `screenshots/` 目录后，取消对应 Markdown 注释即可显示。

### 磁吸任务贴

<!--
![GoalsFlow 磁吸任务贴](screenshots/goalsflow-magnetic-panel.png)
-->

适合展示：

- 今日任务列表
- 顶部工具栏 / 设置入口
- 日常、目标、KPI 等分区切换

### 设置页 · 运行环境 / 更新

<!--
![GoalsFlow 设置页更新](screenshots/goalsflow-settings-update.png)
-->

适合展示：

- 当前版本号
- 检查更新
- 下载进度 / 安装重启入口

### 设置页 · 概览

<!--
![GoalsFlow 设置页概览](screenshots/goalsflow-settings-overview.png)
-->

适合展示：

- 账号 / 同步 / 备份状态
- 工作区健康信息
- 诊断入口

## 1.0.0 更新内容

- 接入 GitHub Releases 更新检测
- 安装包签名校验
- 应用内下载更新、安装并自动重启
- 设置页「诊断 → 运行环境」支持手动检查更新
- 统一桌面版本号为 `1.0.0`

## 自动更新说明

GoalsFlow 从 `1.0.0` 起支持：

1. 启动后后台检查更新
2. 设置页手动检查
3. 下载签名安装包
4. 校验通过后安装并重启

更新清单地址：

```text
https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/latest/download/latest.json
```

`latest.json` 会指向当前最新 Windows x64 安装包，并附带签名信息。客户端只会安装通过公钥校验的更新包。

## 版本记录

### v1.0.0 · 2026-07-23

- 首个正式稳定版
- 支持 GitHub 签名更新
- 发布 NSIS / MSI / 便携 EXE

资产：

- `GoalsFlow_1.0.0_x64-setup.exe`
- `GoalsFlow_1.0.0_x64-setup.exe.sig`
- `GoalsFlow_1.0.0_x64_en-US.msi`
- `GoalsFlow_1.0.0_x64_en-US.msi.sig`
- `GoalsFlow.exe`
- `latest.json`

## 安装建议

1. 优先使用 NSIS 安装包
2. 安装完成后从开始菜单或桌面快捷方式启动
3. 打开「设置 → 诊断 → 运行环境」确认版本为 `1.0.0`
4. 后续有新版本时，可在应用内直接更新

## 仓库说明

| 内容 | 是否包含 |
| --- | --- |
| 已签名安装包 | 是 |
| `latest.json` 更新清单 | 是 |
| 版本说明 / 截图 | 是 |
| 应用源码 | 否 |

如需反馈问题或查看源码，请回到 GoalsFlow 主项目仓库。
