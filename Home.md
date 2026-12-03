# 🌀 螺旋日程（Nautilus Spiral）学习手册

> **把今天日记里的事件、待办、专注番茄钟与 AI 协作轨迹，实时画成一条 12 小时螺旋时间盘。**
>
> 本 Wiki 按「**由浅入深的学习手册**」编排，涵盖从安装、日记写法、自动排程、番茄钟与实际用时补记，到六维复盘、长程纵览（多日历史工作台）与 Agent Deck / 日历 / 桌面小组件联动的完整工作流（同步适用至 **v2.8.0+**）。

---

## 核心理念：只写日记，不维护第二套看板

绝大多数时间管理工具要求你在日记之外再维护一张单独的任务表；**螺旋日程反过来——你的 Markdown 日记就是唯一事实来源（SSOT）**：

1. **固定时间钉住**：写上时间段（如 `14:00-15:00 周会`）或接入只读日历，就会钉在螺旋对应时刻上。
2. **待办自动填档**：写上 `TODO` 和预计时长（如 `30m`），插件从「现在」起按优先级与顺序把任务填进空档；时间往前走，没做完的顺延后移，排不下的当场提示缺多少。
3. **计时与实际回写**：切到 `DOING` 或开启番茄钟自动记录实际分段（`- ⏱`）；忘了计时直接标 `DONE` 的任务也会留在「已完成」列里显示「未计时」，右键即可补填实际用时或时段。
4. **AI 记录免预估**：由 Agent Deck 自动记录进来的 `🤖` 条目不需要预估时间，直接按实际完成时间与会话时段呈现，不污染你的个人预估偏差统计。

---

## 🧭 三阶学习路径

### 第一阶段：5 分钟跑通闭环（今天就能用）
- [第 1 课：安装与 5 分钟快速上手](01-Quick-Start) — 安装方式、自动定位日记、缺失日记策略、写下前 4 行、选择「轻量预估」或「完整执行」预设。
- [第 2 课：日记语法与主线 / 优先级](02-Daily-Note-Syntax) — 固定事件、任务关键词、简写 `todo a` 彩色小方块、母子任务继承与预算消重、镜像块嵌入。

### 第二阶段：看懂螺旋、管好当下与计时
- [第 3 课：螺旋表盘、自动排程与容量预算](03-Spiral-and-Scheduling) — 排程顺序、切块与整块排程、容量条「可排 / 事件」双预算、4 态外圈标签、6 秒回放与日记内嵌图。
- [第 4 课：执行计时、番茄钟与补填实际用时](04-Execution-Timing-and-Pomodoro) — `DOING` 自动计时、`workLog` 与 `- ⏱` 写回规则、轻量化番茄钟、未计时条目右键补填实际用时。

### 第三阶段：长期校准与生态联动
- [第 5 课：当日复盘、六维螺旋复盘与长程纵览](05-Review-and-Calibration) — 「📋 今日复盘」六种状态、AI 条目免预估规则、近 30 天校准、日/周/月六维复盘，以及长程纵览（多日钟盘、周期螺旋、对比视图、发现与洞见）。
- [第 6 课：Agent Deck、日历、游戏与小组件联动](06-Integrations-and-Agent-Deck) — Agent Deck 双插件协同、独立 5 家 AI 回退、macOS / Google 日历、Steam 游戏记录、macOS 桌面小组件、Telegram Companion 与跨端能力矩阵。
- [第 7 课：六页设置总表、命令与常见问题](07-Settings-Commands-and-FAQ) — 全部设置项、命令面板与快捷键绑定、常见疑难排查与脱敏调试信息。

---

## 📚 章节总览

| 课程 | 解决什么问题 | 预计阅读 |
|---|---|---|
| [01 · 安装与快速上手](01-Quick-Start) | 装上插件、建好第一篇日记、跑通螺旋显示 | 3 分钟 |
| [02 · 日记语法手册](02-Daily-Note-Syntax) | 学会所有时间、关键词、主线 `[#A]`、子清单与镜像写法 | 6 分钟 |
| [03 · 螺旋与排程](03-Spiral-and-Scheduling) | 看懂色块、斜纹、外圈标签、容量预算与排不下 | 5 分钟 |
| [04 · 计时与番茄钟](04-Execution-Timing-and-Pomodoro) | 管好手头 `DOING`、用好番茄钟与右键补填「未计时」用时 | 6 分钟 |
| [05 · 复盘、校准与长程纵览](05-Review-and-Calibration) | 用实际用时反哺预估、多日钟盘/周期螺旋对比与长期节律洞察 | 8 分钟 |
| [06 · 生态与跨端联动](06-Integrations-and-Agent-Deck) | 接通 Agent Deck、日历、Steam、小组件与 Telegram | 6 分钟 |
| [07 · 设置、命令与 FAQ](07-Settings-Commands-and-FAQ) | 查设置默认值、命令面板清单与报错排查 | 随时查阅 |

---

## 🔗 常用链接

- **插件仓库**：[MatsuriMW/nautilus-spiral](https://github.com/MatsuriMW/nautilus-spiral)
- **最新版本与更新日志**：[GitHub Releases](https://github.com/MatsuriMW/nautilus-spiral/releases/latest)
- **Bug 反馈**：[GitHub Issues](https://github.com/MatsuriMW/nautilus-spiral/issues)
- **功能规划与投票**：[Roadmap](https://matsuri.site/portfolio/journal-workflow/#wishlist)
- **双语用户群（Discord）**：[加入 Discord](https://discord.gg/hVPpAnChv7)
