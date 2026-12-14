# 🌀 螺旋日程（Nautilus Spiral）功能文档

**简体中文** · [English](Home.en)

<div align="center">

<img src="https://raw.githubusercontent.com/MatsuriMW/nautilus-spiral/main/assets/hero-banner.svg" width="100%" alt="螺旋日程 Nautilus Spiral — 由日记驱动的 Obsidian 螺旋日计划" />

<br />

<img src="https://raw.githubusercontent.com/MatsuriMW/nautilus-spiral/main/assets/demo.gif" width="380" alt="螺旋日程动态演示：螺旋时间盘、番茄钟与「接下来」任务列表" />

</div>

> **将当日 Markdown 日记里的固定事件、待办事项、番茄钟预订与 AI 会话轨迹实时渲染为 12 小时螺旋时间盘。**
>
> 本文档为 **Nautilus Spiral（v2.11+）** 的完整功能参考，按模块说明插件的数据模型、日记语法、自动排程算法、计时与番茄钟、当日与多日复盘体系，以及外部生态集成能力。

---

## 核心设计原则

与传统要求维护独立任务数据库的工具不同，螺旋日程以**当日 Markdown 日记作为唯一事实来源（SSOT）**：

1. **固定时间锚定**：日记中带起止时段的行（如 `14:00-15:00 周会`）以及只读日历事件固定在螺旋对应时刻，不可被待办挤占。
2. **动态空档排程**：带 `TODO` 与预计时长（如 `30m`）的待办从「当前时刻」起按优先级与文本顺序自动填入空闲区间；时间推移时未完成任务顺延后移，总容量不足时实时计算缺口。
3. **执行计时与实际写回**：任务切入 `DOING` 或使用番茄钟后自动记录分段实际用时（`- ⏱`）；未计时直接标 `DONE` 的任务在「已完成」与「今日复盘」中标记为「未计时」，支持通过右键菜单补充实际用时或时段。
4. **AI 记录隔离与免预估**：由 Agent Deck 写入或本地日志扫描到的 `🤖` 条目不需要人工预估时间，按实际起止与会话时长展示，不计入个人预估偏差校准。

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-full-panel.png" width="420" alt="螺旋日程完整侧栏：紧凑顶栏、容量与 AI 协作汇总、番茄钟、外圈标签与「接下来」任务列表" />
</p>
<p align="center"><sub>主侧栏全景：顶栏作息/标签开关、容量预算、番茄钟、12 小时螺旋盘面与「接下来」列表</sub></p>

---

## 功能文档目录

| 模块文档 | 覆盖功能范围 |
|---|---|
| [01 · 安装与快速开始](01-Quick-Start) | 安装途径、首次启动行为、日记自动识别、缺日记创建策略、基础写法与体验预设 |
| [02 · 日记语法与任务优先级](02-Daily-Note-Syntax) | 行类型识别规则、状态关键词与复选框、`todos:` 批量待办、时间/时长/进度语法、主线 `[#A]` 与优先方块、母子任务继承与消重、镜像块嵌入 |
| [03 · 螺旋表盘、自动排程与容量预算](03-Spiral-and-Scheduling) | 螺旋轨道图层图例、自动排程规则（切块/整块/并行/顺序屏障）、容量与双预算口径、4 态外圈标签、**主螺旋 2.5D 立体视图（Pro）**、作息预设、6 秒回放与日记内嵌图、**聚焦视图（此刻 1h / 单任务聚焦）** |
| [04 · 任务执行、自动计时与番茄钟](04-Execution-Timing-and-Pomodoro) | 侧栏快切状态、任务置顶、级联右键菜单与空白时间块建项、`DOING` 自动计时与 `- ⏱` 写回规则、防并发/防久置机制、轻量化番茄钟与「未计时」补填 |
| [05 · 当日复盘、六维复盘与长程纵览](05-Review-and-Calibration) | 「📋 今日复盘」六种对比状态、近 30 天分类校准、日/周/月六维螺旋复盘看板、长程纵览多日历史工作台（钟盘 & 周期螺旋 **2.5D** / **流向图 Streamgraph · 星流 & 壳纹** / 对比 / 发现与洞见），以及 **一键 AI 日规划提示词** |
| [06 · Agent Deck、日历、游戏与小组件联动](06-Integrations-and-Agent-Deck) | Agent Deck 协同分工与 **跨天续聊按日追踪**、独立 5 家 AI 日志扫描、macOS / Google / **iCal 私密地址**只读日历、Steam / 进程游戏追踪、macOS 桌面小组件、Telegram Companion 与跨端能力矩阵 |
| [07 · 设置项、命令面板与常见问题](07-Settings-Commands-and-FAQ) | 6 页设置面板全表、命令面板完整清单、状态总览弹窗与常见故障排查 |

---

## Nautilus Spiral Pro（买断制 + 后续免费更新）

日常 2D 螺旋排程**永久免费**；把碎片日志炼成长期节律洞察的深度复盘与 **2.5D 工作量立体视图**，纳入 **Nautilus Spiral Pro**（从第 **2** 次开启复盘面板或主螺旋 2.5D 视图起享 **14 天全功能免费试用**）。

- **永久免费**：
  - 日常 2D 螺旋排程
  - 日记解析
  - 外沿番茄钟
  - 日历只读同步与侧栏「今日复盘」
  - ……
- **Pro 专属能力**：
  - **主螺旋 2.5D 工作量立体视图**（等轴/高俯视、360° 旋转、1×–3× 并发负荷高度、旋转缩放出入过渡）
  - **7–400 天长程纵览**（含 **多日钟盘 2.5D**、**周期螺旋 2.5D** 立体浮雕视图，以及 **流向图 Streamgraph 星流 Galaxy / 壳纹 Ink 双皮肤**：追踪项目投入时间、模型 Token、AI 助手与精力演变）
  - 六维螺旋复盘（日 / 周 / 月）
  - 一键 AI 日规划画像
  - 完整清晰的长期日记复盘
  - 对作息节律、精力高峰的洞察
  - ……
- **买断制早鸟权益**：**¥48（国内）/$9（国外）** 一次买断永久可用，含半年内全部版本免费更新（无订阅续费；第 2 次开启 Pro 功能起享 14 天免费试用，支持离线 License Key 与在线兑换码两台设备激活、不上传任何日记数据），**可同时解锁桌面插件版与后续推出的独立 iOS 版**。
- **我们重视付费用户的意见**：欢迎在 [Roadmap](https://matsuri.site/portfolio/journal-workflow/#wishlist) 提建议享优先考虑，或前往 [Nautilus Spiral Pro](https://matsuri.site/portfolio/journal-workflow/#pro) 购买早鸟激活码。

---

## 相关链接

- **Nautilus Spiral Pro（买断制 + 后续免费更新）**：[了解权益与购买激活码](https://matsuri.site/portfolio/journal-workflow/#pro)
- **插件仓库**：[MatsuriMW/nautilus-spiral](https://github.com/MatsuriMW/nautilus-spiral)
- **最新版本与更新日志**：[GitHub Releases](https://github.com/MatsuriMW/nautilus-spiral/releases/latest)
- **问题反馈**：[GitHub Issues](https://github.com/MatsuriMW/nautilus-spiral/issues)
- **功能规划与投票**：[Roadmap](https://matsuri.site/portfolio/journal-workflow/#wishlist)
- **用户交流群（Discord）**：[加入 Discord](https://discord.gg/hVPpAnChv7)
