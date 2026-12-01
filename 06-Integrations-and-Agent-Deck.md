# 第 6 课：Agent Deck、日历、游戏与小组件联动

> **本课目标**：了解螺旋日程如何与周边插件、系统日历、游戏日志和桌面小组件协同工作，以及不同平台的兼容范围。

---

## 1. 与 Agent Deck 深度联动

单装螺旋日程是一套完整的个人日程与番茄钟工具；同时安装 **[Agent Deck](https://github.com/MatsuriMW/obsidian-agent-deck)** 后，两者会无缝分工：

- **职责划分**：Agent Deck 独占日记里 AI 会话的写入与更新（自动建项、状态切换、`🔗` 会话链接、`💬` 轮次结论、`<!-- ad-clock:... -->` 用时写回与跨天续聊标记）；螺旋日程负责读取并把这些会话呈现在螺旋内圈、状态色、容量汇总与六维复盘里。
- **共享同一数据源**：共存时螺旋直接消费 Agent Deck 的统计（覆盖 21+ 种 Agent），跳过自身的磁盘扫描，并自动折叠重叠的底栏 7 日柱状图和任务行 `🤖N` 徽章，避免界面重复。
- **共享日界与缺日记策略**：修改螺旋的「日记日期分界」或日记创建规则（`journalPolicy`）时，Agent Deck 会实时同步遵循同一规则。
- **多条 `⏱` 互不覆盖**：当你在人工任务下既跑了番茄钟又调用了 Agent，人工 `- ⏱` 与 Agent Deck 的 `- ⏱ ... <!-- ad-clock:... -->` 会各自独立并存并在螺旋与复盘里自动合并算总时长。

### 独立运行回退（未装 Agent Deck 时）
未安装 Agent Deck 时，螺旋在桌面端仍支持内置扫描以下 5 家本地 AI 客户端日志并显示内圈与底部 7 日柱状图：
- **Claude**（`~/.claude/projects`）
- **Codex**（`~/.codex/sessions`，支持桌面端、CLI 与归档会话）
- **WorkBuddy**（`~/.workbuddy/projects`）
- **DeepSeek Harness**（`~/.dsh/sessions` + 本机端口用量接口）
- **Antigravity**（`~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`）

> 主力 Agent 全量追踪历史，其余已勾选 Agent 仅追踪当天有动静的会话以降低扫描开销。

---

## 2. 只读日历同步（macOS 日历 & Google 日历）

两者均为**只读**，不会修改你的日历也不会把日历写死进日记正文，支持同时开启并自动去重：

- **macOS 日历**：在「日历与提醒」开启「读 macOS 日历」。首次使用需已安装 Xcode 命令行工具（`xcode-select --install`）并授予 Obsidian 日历权限。
- **Google 日历**：在 Google Cloud Console 创建「桌面应用」OAuth 客户端（仅需 `calendar.readonly` 权限），填入客户端 ID 与密钥后点「连接」。密钥与令牌保存在系统钥匙串（`secretStorage`），不写进 `data.json`。
- **过滤与去重**：可用「不读这些日历」胶囊标签排除特定日历；全天事件不占螺旋弧段只列在固定事件表里；日记里手写了同名同时段事件时自动去重。

---

## 3. 游戏时间追踪（默认关闭）

在「**设置 → Agent 与活动 → 记录游戏时间**」开启（支持 macOS / Windows 桌面端）：

- **Steam 主源零轮询**：默认仅监听 Steam 官方 `gameprocess_log.txt`（结合 `libraryfolders.vdf` 与 `appmanifest_*.acf` 自动读取游戏名），闲时不轮询系统进程；
- **可选非 Steam 兜底**：如需要追踪非 Steam 游戏，可在下方展开开启「追踪非 Steam 游戏进程」并填写进程关键词与前台 App 限制；
- **自动写回与防双算**：默认会把已结束的 Steam 游戏时段（默认至少 5 分钟）幂等追加到今天或昨天已存在的日记中（`- DONE HH:MM-HH:MM 🎮 游戏名`），在螺旋最里圈展示；游戏条目不参与任务预估偏差统计，复盘时对日志与日记取并集防双算。

---

## 4. 🗓 macOS 桌面小组件

仓库 `widgets/` 目录自带原生 macOS 小组件源码（`NautilusWidgets.app`）：

- 包含 **今天的主线**、**在做**、**全库待办**、**计划甘特图** 4 个小组件，支持从桌面直接勾选/完成并双向同步回 Obsidian；
- 仅当检测到你真正启用并摆放了桌面小组件时，插件才会导出 `widgets.json` 并按需为主线/在做任务行尾追加 `^nw-xxxxxx` 块 ID（块 ID 在编辑与阅读视图中会自动视觉隐藏）。

---

## 5. 📱 Telegram Companion 与 Discord Webhook

- **Telegram Companion**：配合同作者的 [Telegram Companion](https://github.com/MatsuriMW/telegram-companion) 插件，可在手机上发 `?` / `/now` 查看今日螺旋图、发「起了 / 睡了」记录作息、直接完成或新建任务。
- **Discord Webhook 提醒**：在「日历与提醒 → 提醒的高级选项」填入频道 Webhook URL（同样存进系统钥匙串），即可把自动暂停与主线提醒推送到 Discord。

---

## 6. 跨平台能力矩阵

| 能力 | macOS 桌面 | Windows 桌面 | Obsidian 移动端 |
|---|---|---|---|
| 螺旋图、排程、计时、复盘、番茄钟 | ✅ 完整支持 | ✅ 完整支持（保留 `\r\n`） | ✅ 完整支持 |
| 局部 AI 扫描（5 家） & 终端续聊 | ✅ Terminal | ✅ Windows Terminal / cmd | ⚠️ 仅读取已有日记 / 复制命令 |
| Steam / 进程游戏追踪 | ✅ 完整支持 | ✅ 完整支持 | ❌ 自动降级关闭 |
| macOS 日历（EventKit） | ✅ 支持 | ❌ — | ❌ — |
| Google 日历（只读 OAuth） | ✅ 支持 | ✅ 支持 | ❌ 需桌面端授权 |
| 提示音 | ✅ WebAudio + `afplay` | ✅ WebAudio + `SoundPlayer` | ✅ WebAudio |
| macOS 桌面小组件 | ✅ 支持 | ❌ — | ❌ — |
