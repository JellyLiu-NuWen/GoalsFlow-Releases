# GoalsFlow

**GoalsFlow** 是一款 Windows 桌面端「磁吸任务贴」。

它不是传统大而全的任务管理后台，而是一块可以贴在屏幕边缘的小窗：把今天的任务、目标和进度放在眼前，让你随时点一下、改一下，不用切来切去找待办。

当前正式版：`1.0.0`

## 它是做什么的

GoalsFlow 面向日常工作和个人目标管理，核心解决这几件事：

1. **把今天要做的事固定在桌面上**
2. **把任务和目标、KPI、OKR 串起来**
3. **把 AI 用量、工作记录、同步备份、软件更新收进同一套桌面工具**

适合这些场景：

- 想让今日待办一直可见，而不是埋在某个网页或 App 里
- 需要同时看任务、月度目标、KPI 和 OKR
- 经常使用多个 AI 站点，想在桌面端统一看余额、Token 和用量趋势
- 希望桌面端本地可用，同时支持同步和备份
- 需要持续迭代时，软件能自动检查并安装更新

## 界面一览

> 配图请放到本仓库 `screenshots/` 目录。路径已经写好，你补图后 GitHub 会自动显示。

### 1. 磁吸任务贴

![GoalsFlow 磁吸任务贴](screenshots/goalsflow-magnetic-panel.png)

这是 GoalsFlow 的主界面。

它像一张贴在桌面边上的任务卡：

- 默认聚焦「今天要做什么」
- 支持日常任务、额外任务、目标相关视图切换
- 可置顶、折叠、吸附屏幕边缘
- 点一下就能完成、跳过、延期或补充任务

如果你只截一张图，优先截这张。

### 2. AI 用量监控

![GoalsFlow AI 用量监控](screenshots/goalsflow-ai-usage.png)

AI 用量是 GoalsFlow 的重要能力之一，入口在磁吸贴「日常」左侧。

你可以在这里集中查看多个 AI 站点的：

- 余额 / 额度
- 请求量
- Token 消耗
- 模型消耗
- 低余额状态
- 余额趋势

也支持：

- 手动刷新
- 后台定时刷新
- 多站点统一管理

它解决的是：你同时用多个 AI 站时，不用反复打开网页查余额和用量。

### 3. 设置与工作台

![GoalsFlow 设置页概览](screenshots/goalsflow-settings-overview.png)

完整设置页负责更重的管理能力：

- 账号与团队空间
- 同步状态与失败队列
- 备份 / 导入 / 恢复
- 工作区健康状态
- 诊断与运行环境

磁吸贴负责「高频操作」，设置页负责「系统配置」。

### 4. 软件更新

![GoalsFlow 软件更新](screenshots/goalsflow-settings-update.png)

从 `1.0.0` 开始，GoalsFlow 支持 GitHub 签名更新：

1. 启动后后台检查是否有新版本
2. 设置页可手动检查更新
3. 下载已签名安装包
4. 校验通过后安装并自动重启

入口：

`设置 → 诊断 → 运行环境 → 软件更新`

## 主要能力

### 任务管理

- 今日任务、固定任务、临时任务、团队任务
- 新增、完成、跳过、延期、软删除
- 固定任务按天自动生成，避免重复创建

### 目标体系

- 月度目标
- KPI 与 KPI 更新历史
- OKR 与 Key Result
- 让任务不只是待办，也能对齐更长周期目标

### AI 用量监控

这是 GoalsFlow 的重点能力，不是附属功能。

#### 能看什么

- 多站点余额
- 请求数
- Token 用量
- 模型消耗分布
- 低余额提醒
- 余额趋势

#### 支持哪些站点类型

- **NewAPI**  
  填写站点地址、账号和密码，由应用登录并保存会话；遇到验证码时可改用网页登录。
- **Sub2API**  
  填写站点地址和邮箱；支持网页登录自动识别，并读取访问令牌与同源会话上下文。
- **DeepSeek**  
  填写 API Key，直接查询余额。
- **高级连接方式**  
  仍可手动填写 Session Cookie、`New-Api-User`、Bearer Token。

#### 额外能力

- 支持后台定时刷新，默认统一按 60 秒节奏更新
- 支持手动刷新
- 站点 `401` 失效时会提示重新登录
- 部分 Sub2API 站点可查看渠道状态、可用率、实时性能和最近探测记录
- 渠道可自由选择、排序，配置只保存在本机

#### 安全设计

- 账号密码只用于本次登录，不落库
- 会话、访问令牌等敏感信息使用当前 Windows 账号 DPAPI 加密保存
- 敏感凭据不返回前端，不进入云同步和普通 JSON 备份
- 网页登录使用独立临时会话，只允许停留在目标站点同源页面

### 桌面体验

- 磁吸小窗，吸附屏幕边缘
- 托盘常驻、开机自启、置顶、透明度调节
- 本地 SQLite，离线也能用

### 同步与备份

- 本地数据优先
- 支持同步到后端 API
- 支持 JSON 备份导出 / 导入
- 大规模导入 / 恢复有影响阈值保护

### 工作记录与报告

- 可记录前台应用使用情况
- 辅助生成日报 / 周报
- 支持基于真实任务、目标、KPI、OKR 生成 Markdown 复盘内容

### 自动更新

- 基于 GitHub Releases
- 安装包签名校验
- 应用内检测、下载、安装、重启

## 下载最新版

| 项目 | 内容 |
| --- | --- |
| 版本 | `1.0.0` |
| 发布日期 | 2026-07-23 |
| 发布页 | [GoalsFlow 1.0.0](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/tag/v1.0.0) |
| 更新清单 | [latest.json](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/latest/download/latest.json) |

### 安装包

- **推荐：NSIS 安装包**  
  [GoalsFlow_1.0.0_x64-setup.exe](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/download/v1.0.0/GoalsFlow_1.0.0_x64-setup.exe)
- MSI 安装包  
  [GoalsFlow_1.0.0_x64_en-US.msi](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/download/v1.0.0/GoalsFlow_1.0.0_x64_en-US.msi)
- 便携版 EXE  
  [GoalsFlow.exe](https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/download/v1.0.0/GoalsFlow.exe)

> 自动更新默认走 NSIS 安装包。  
> 如果你当前还是 `0.1.0`，请先手动安装一次 `1.0.0`；之后就可以应用内自动更新。

## 适合怎么用

### 日常使用

1. 启动后让磁吸贴停在屏幕边缘
2. 先处理「今天」分区里的任务
3. 需要时切换到目标 / KPI / OKR 看进度
4. 在「日常」左侧查看 AI 用量和余额趋势
5. 晚上或周末用报告能力复盘

### 第一次安装

1. 下载 NSIS 安装包并安装
2. 启动 GoalsFlow
3. 打开设置，确认版本为 `1.0.0`
4. 按需配置同步、备份、开机自启
5. 如需监控 AI 用量，添加 NewAPI / Sub2API / DeepSeek 站点

### 后续升级

1. 等启动后自动提示更新  
   或手动进入 `设置 → 诊断 → 运行环境`
2. 检查更新
3. 下载并安装
4. 安装完成后自动重启

## 1.0.0 版本说明

这是 GoalsFlow 的第一个正式稳定版，重点补齐了桌面端发布和更新闭环：

- 统一版本号为 `1.0.0`
- 接入 GitHub Releases 更新检测
- 安装包签名校验
- 支持应用内下载、安装、重启
- 设置页提供手动检查更新入口

同时，正式版也包含已落地的核心能力：

- 磁吸任务贴
- 目标 / KPI / OKR
- **AI 用量监控**
- 同步备份
- 工作记录与报告

### 本版本资产

- `GoalsFlow_1.0.0_x64-setup.exe`
- `GoalsFlow_1.0.0_x64-setup.exe.sig`
- `GoalsFlow_1.0.0_x64_en-US.msi`
- `GoalsFlow_1.0.0_x64_en-US.msi.sig`
- `GoalsFlow.exe`
- `latest.json`

## 这个仓库放什么

本仓库是 **GoalsFlow 的公开发布仓库**，只放：

- 已签名安装包
- 更新清单 `latest.json`
- 版本说明
- 产品截图

不包含应用源码。

更新清单地址：

```text
https://github.com/JellyLiu-NuWen/GoalsFlow-Releases/releases/latest/download/latest.json
```

客户端会读取这份清单，下载对应安装包，并校验签名后再安装。

## 截图怎么补

请在本仓库创建目录：

```text
screenshots/
```

并放入这些文件：

| 文件名 | 建议截什么 |
| --- | --- |
| `goalsflow-magnetic-panel.png` | 磁吸任务贴主界面，优先带今日任务 |
| `goalsflow-ai-usage.png` | AI 用量监控：余额、Token、趋势、站点列表 |
| `goalsflow-settings-overview.png` | 设置页概览 / 工作台状态 |
| `goalsflow-settings-update.png` | 诊断 → 运行环境 → 软件更新 |

建议：

- 尽量用真实数据，不要空白页
- AI 用量图尽量带至少 1 个已连接站点
- 避免出现完整密钥、Cookie、邮箱等隐私信息
- 窗口尽量完整，不要裁太碎

补图后刷新 GitHub 仓库首页，就能直接看到产品介绍配图。
