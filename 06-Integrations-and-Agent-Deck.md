# Agent Deck、日历、游戏与小组件联动

**简体中文** · [English](06-Integrations-and-Agent-Deck.en)

本页说明螺旋日程与外部数据源及客户端的集成方式：Agent Deck、独立 AI 会话扫描、只读日历同步、游戏时间追踪、macOS 桌面小组件、Telegram Companion，以及各平台能力支持矩阵。

---

## 1. 与 Agent Deck 协同

单独启用螺旋日程即可独立完成个人计划与计时；与 **[Agent Deck](https://github.com/MatsuriMW/obsidian-agent-deck)** 共存时，两者按职责边界分工协同：

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/spiral-agent-outline.png" width="820" alt="左侧螺旋日程与右侧日记大纲联动展示 Agent 任务状态、轮次与消耗" />
</p>
<p align="center"><sub>螺旋日程侧栏与日记大纲联动展示多 Agent 活跃弧段、实时状态与 Token 消耗</sub></p>

- **写入与展示分离**：Agent Deck 独占日记里 AI 会话的写入与状态维护（自动建项、状态更新、`🔗` 会话链接、`💬` 轮次摘要、`<!-- ad-clock:... -->` 用时写回与跨天续聊标记）；螺旋日程只读消费这些条目，负责内圈可视化、状态色同步、容量汇总与六维复盘诊断。
- **共享单一数据源**：共存时螺旋直接读取 Agent Deck 汇总的 21+ 种 Agent 统计，自动跳过自身的本地日志扫盘，并自动收起重叠的底栏 7 日柱状图与 `🤖N` 徽章。
- **共享日界与日记策略**：修改螺旋的「日记日期分界」或缺日记创建规则（`journalPolicy`）时，Agent Deck 实时同步遵循。
- **人机 `⏱` 分块共存**：人工任务下同时存在手动番茄钟与 Agent 协助时，人工 `- ⏱` 与 Agent Deck 的 `- ⏱ ... <!-- ad-clock:... -->` 各自独立保存，在螺旋和复盘中自动合并算总时长。
- **跨天续聊按日追踪（v2.11.2+）**：当 Agent Deck 在当日日记写入跨天续聊引用（`📎 [[...#^block-id]] <!-- ad-cont:... -->`）时，螺旋日程按原块 ID 关联会话并归入独立的 **「跨天续聊」** 分组，在螺旋内圈与列表展示当日实际活跃区间、实时轮次与状态——既不会把跨天续聊重新排入人类待办、也不计入人类容量预算，同时在螺旋复盘与长程纵览中将跨天时钟准确折算到对应日期。

### 独立运行回退（未安装 Agent Deck）
未安装 Agent Deck 时，桌面端仍内置扫描以下 5 家本地 AI 客户端日志，在内圈绘制活跃时段并展示底栏 7 日柱状图：
- **Claude**（`~/.claude/projects`）
- **Codex**（`~/.codex/sessions`，覆盖桌面端、CLI 与归档会话）
- **WorkBuddy**（`~/.workbuddy/projects`）
- **DeepSeek Harness**（`~/.dsh/sessions` + 本地端口用量接口）
- **Antigravity**（`~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`）

> 主力 Agent 默认追踪全量历史，其余勾选 Agent 仅扫描当天活跃会话以控制磁盘开销。

---

## 2. 只读日历同步（macOS 日历、Google 日历与 iCal 订阅）

三条日历通道均为**只读拉取**，不回写外部日历也不修改日记正文；支持同时启用并自动去重（Google 日历 OAuth 与 iCal 订阅均要求 **Obsidian 1.11.5 及以上版本** 的加密 `secretStorage`，旧版本明文凭证会自动迁移至钥匙串并清除）：

- **macOS 日历**：在「日历与提醒」开启「读 macOS 日历」。首次使用需已安装 Xcode 命令行工具（`xcode-select --install`）并向 Obsidian 授予系统日历读取权限。
- **Google 日历（OAuth 客户端）**：需使用你自己的 Google Cloud 桌面 OAuth 客户端（插件不内置公共密钥，一次配置约 5 分钟）：
  1. 在 [Google Cloud Console](https://console.cloud.google.com/) 新建项目；
  2. 在「API 和服务 → 库」启用 **Google Calendar API**；
  3. 在「OAuth 权限请求页面」选「外部」，填写应用名与邮箱，并在「测试用户」中加入你的 Google 账号（保持「测试」状态时授权每 7 天过期一次，可在该页点击「发布」避免频繁过期）；
  4. 在「凭据 → 创建凭据 → OAuth 客户端 ID」选择**桌面应用**，获取客户端 ID 与密钥；
  5. 在螺旋日程「日历与提醒」页开启「读 Google 日历」，填入 ID 与密钥后点「连接」。密钥与令牌均存放在系统钥匙串（`secretStorage`），不写进 `data.json`。
- **iCal 订阅（Google 私密地址等，v2.10.0+）**：不想折腾 Google Cloud 客户端时，可直接在 Google 日历「设置和共享 → 集成日历」复制「**iCal 格式的私密地址**」，在插件设置「日历与提醒 → 读 iCal 订阅」每行粘入一个 `https://`（或 `webcal://`）地址，**最多支持 10 个订阅**。插件内置 10 分钟缓存、跨日事件拆分与常见 `RRULE` 重复日程展开（遇到暂不支持的复杂规则会提示跳过数量）；订阅地址等同密码，仅加密保存在系统钥匙串中，不在设置界面或错误提示里回显。
- **过滤与去重**：支持通过「不读这些日历」胶囊列表排除特定日历；全天事件不占用螺旋时间弧段，仅列在固定事件列表中；日记内已手写同名同时段事件时自动去重。

---

## 3. 游戏时间追踪（默认关闭）

在「**设置 → Agent 与活动 → 记录游戏时间**」启用（支持 macOS / Windows 桌面端）：

- **Steam 零轮询监听**：默认仅监听 Steam 官方 `gameprocess_log.txt`（结合 `libraryfolders.vdf` 与 `appmanifest_*.acf` 解析游戏名称），闲置时不轮询系统进程。
- **可选非 Steam 进程追踪**：如需统计非 Steam 游戏，可在下方展开启用「追踪非 Steam 游戏进程」，配置进程关键词与前台 App 限制。
- **幂等写回与防双算**：默认将已结束且达到最短时长（默认 5 分钟）的游戏时段幂等追加到当日或昨日已存在日记中（`- DONE HH:MM-HH:MM 🎮 游戏名`），并在螺旋最内圈展示；游戏条目不纳入个人任务预估偏差校准，复盘统计对日志与日记取并集防止双算。

---

## 4. 🗓 macOS 桌面小组件

仓库 `widgets/` 目录提供原生 macOS WidgetKit 小组件工程源码（`NautilusWidgets.app`）：

- 提供 **今天的主线**、**在做**、**全库待办**、**计划甘特图** 4 款小组件，支持从桌面直接勾选完成并双向同步回 Obsidian；
- 仅在检测到桌面小组件已实际安装并启用时，插件才导出 `widgets.json` 并按需为主线/进行中任务行尾追加 `^nw-xxxxxx` 块 ID（编辑与阅读视图中视觉隐藏）。

---

## 5. 📱 Telegram Companion 与 Discord Webhook

- **Telegram Companion**：配合 [Telegram Companion](https://github.com/MatsuriMW/telegram-companion) 插件，可在 Telegram 发送 `?` / `/now` 获取今日螺旋渲染图，发送「起了 / 睡了」更新作息，或远程完成、新建任务。
- **Discord Webhook 提醒**：在「日历与提醒 → 提醒的高级选项」填入频道 Webhook URL（同样保存于系统钥匙串），即可将闲置自动暂停与主线提醒推送至指定频道。

---

## 6. 跨平台能力矩阵

| 功能模块 | macOS 桌面 | Windows 桌面 | Obsidian 移动端 |
|---|---|---|---|
| 螺旋盘面、排程、计时、复盘、番茄钟 | ✅ 完整支持 | ✅ 完整支持（保留 `\r\n`） | ✅ 完整支持 |
| 本地 AI 日志扫描（5 家）与终端续聊 | ✅ Terminal | ✅ Windows Terminal / cmd | ⚠️ 仅读取已有日记 / 复制命令 |
| Steam / 进程游戏时间追踪 | ✅ 完整支持 | ✅ 完整支持 | ❌ 自动降级关闭 |
| macOS 日历（EventKit） | ✅ 支持 | ❌ — | ❌ — |
| Google 日历（只读 OAuth） | ✅ 支持（需 Obsidian ≥ 1.11.5） | ✅ 支持（需 Obsidian ≥ 1.11.5） | ❌ 需桌面端授权 |
| iCal 订阅（私密 HTTPS 地址） | ✅ 支持（需 Obsidian ≥ 1.11.5） | ✅ 支持（需 Obsidian ≥ 1.11.5） | ⚠️ 需 Obsidian ≥ 1.11.5 加密存储 |
| 界面与提醒音效 | ✅ WebAudio + `afplay` | ✅ WebAudio + `SoundPlayer` | ✅ WebAudio |
| macOS 桌面小组件 | ✅ 支持 | ❌ — | ❌ — |

---

- 上一篇：[05 · 当日复盘、六维复盘与长程纵览](05-Review-and-Calibration) · 下一篇：[07 · 设置项、命令面板与常见问题](07-Settings-Commands-and-FAQ)
