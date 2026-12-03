# 安装与快速开始

**简体中文** · [English](01-Quick-Start.en)

本页说明 Nautilus Spiral 的安装方法、首次启动初始化行为、日记路径解析与缺日记处理策略，以及两种体验预设的功能边界。

---

## 1. 安装方式

插件支持以下三种安装途径：

- **Obsidian 社区插件市场**：在 Obsidian「设置 → 第三方插件 → 浏览」搜索 **Nautilus Spiral**，安装并启用。
- **BRAT 安装**：在 BRAT 中添加仓库 `MatsuriMW/nautilus-spiral`。
- **手动安装**：从 [Releases](https://github.com/MatsuriMW/nautilus-spiral/releases/latest) 下载 `main.js`、`manifest.json`、`styles.css`，放入库目录 `.obsidian/plugins/nautilus-spiral/`，在设置中启用即可。

---

## 2. 首次启动与初始化机制

1. **侧栏视图自动展开**：首次启用插件时，螺旋视图会在左侧栏自动打开并展开侧栏；后续手动拖动至右侧栏或分栏时，插件会保持你的自定义布局。
2. **双语示例与指南笔记**：首次安装或跨版本升级时，插件会在库内生成并打开 `Nautilus Spiral/螺旋日程示例 - Nautilus Spiral Guide.md`。该笔记位于日记目录之外，内部示例包裹在代码块中，不会混入真实统计与小组件待办；随时可通过命令「**打开螺旋日程示例与使用指南**」重新打开。

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/guide-example-note.png" width="760" alt="内置双语示例与指南笔记：可复制日程语法、nautilus-spiral 内嵌块与速查表" />
</p>
<p align="center"><sub>内置双语示例与指南笔记：包含可复制语法模板与操作速查表</sub></p>

3. **日记目录与日期格式自动识别**：开启「自动找今天的日记」（默认开启）时，插件按以下优先级解析日记位置：
   - Obsidian 核心「日记（Daily Notes）」插件配置的目录与日期格式；
   - 未启用核心日记插件时，回退读取 **Periodic Notes** 的每日日记设置；
   - 以上均未配置时，扫描库内以日期命名的笔记数量与近期活跃度进行推断；
   - 仍无匹配时，回退到库根目录 + `YYYY-MM-DD`。

---

## 3. 缺日记创建策略

打开螺旋视图或切换回「今天」且当日日记尚未创建时，插件仅首次弹出配置引导（共存 Agent Deck 时，双方共享同一套 `journalPolicy` 配置，不会重复弹窗）：

- **自动新建**：支持选用 Obsidian 核心日记模板、指定库内任意模板文件、自定义模板文本或默认属性头；自动展开 `{{date}}`、`{{date:YYYY-MM-DD}}`、`{{time}}`、`{{title}}` 等占位符。
- **手动新建**：静默等待用户自行创建或由 Templater 等第三方插件生成今日日记，插件不主动覆盖或抢建空文件；需要时点击面板「打开今日日记」或写入复盘可再次触发建档。

---

## 4. 基础日记示例

在当日日记中以标准 Markdown 无序列表记录事件与待办，侧栏螺旋视图会实时解析并重绘：

```markdown
- 14:00-15:00 团队周会
- TODO [#A] 完成方案初稿 45m
- TODO 回复邮件 15m
- DOING 整理需求文档 30m
```

| 语法片段 | 螺旋视图渲染结果 |
|---|---|
| `14:00-15:00 团队周会` | 暖黄色固定事件块，钉在 14:00–15:00 |
| `TODO [#A] 完成方案初稿 45m` | 绿色主线任务块，优先排在 `DOING` 之后、其余待办之前 |
| `TODO 回复邮件 15m` | 蓝色普通待办块，按顺序填入后续空档 |
| `DOING 整理需求文档 30m` | 进行中任务，从「当前时刻」起绘制并带有呼吸动效 |

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-full-panel.png" width="420" alt="螺旋侧栏实时排程效果" />
</p>
<p align="center"><sub>螺旋侧栏：顶栏开关、容量预算、番茄钟、外圈标注与「接下来」列表</sub></p>

---

## 5. 体验预设：轻量 vs 完整执行

在「**设置 → 显示与外观**」顶部提供两组体验预设，点击即可批量调整开关状态（此后改动任意单项开关会自动解除预设绑定，不锁死个性化配置）：

- **预估优先（轻量）**：仅聚焦容量测算与排程可视化，默认收起顶部番茄钟栏与当日复盘，开始主线时不弹目标确认窗。
- **完整执行与复盘**：默认开启番茄钟栏、主线目标弹窗、当日复盘、近 30 天校准及 `- ⏱` 实际用时写回，覆盖计划、执行与复盘全链路。

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/settings-tabs.png" width="680" alt="显示与外观设置页顶部的体验预设切换按钮与独立开关" />
</p>
<p align="center"><sub>「显示与外观」设置页顶部的体验预设与展示开关</sub></p>

---

- 下一篇：[02 · 日记语法与任务优先级](02-Daily-Note-Syntax) · [返回首页](Home)
