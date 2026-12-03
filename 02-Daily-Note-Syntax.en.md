# Daily Note Syntax & Priorities

[简体中文](02-Daily-Note-Syntax) · **English**

This page specifies all supported Markdown line formats, task status keywords, time/duration/progress parsing rules, `[#A]` mainline & priority badges, `todos:` batch blocks, parent-child rules, and cross-note mirror embeds.

---

## 1. Line Recognition Rules

| Line Format | Parsed Kind | Examples |
|---|---|---|
| Bullet with start–end time range | **Fixed event** (amber) | `- 14:00-15:30 Meeting`, `- 9:30am to 11:00am Sync` |
| Bullet with status keyword or checkbox | **Task / To-do** | `- TODO Reply to mail 20m`, `- [ ] Reply to mail 20m` |
| Status keyword + single timestamp | **Pinned to-do** (blocks slot like an event) | `- TODO 16:00 Call client 15m` |
| Starts with `**HH:MM**` and no keyword | **Timestamp marker** (drawn as a small dot) | `- **07:37** Woke up` |
| Numbers inside code blocks or URLs | **Ignored** (false-positive guard) | `10:00-11:00` in fenced code or `[link](https://.../10:00)` |
| Metadata child bullets (`🔗` / `💬` / `📋` / `❓` / `🎯` / `⏱`) | **Metadata / clock log**, excluded from scheduling | `- ⏱ 14:00–14:25 · total 25m` |

> **Cross-platform line endings**: Parsing and writeback preserve the file's original `\r\n` (Windows) or `\n` (macOS/Linux) line endings.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/guide-example-note.png" width="760" alt="Editor rendering of task syntax, priority badges, progress bars, and metadata child lines" />
</p>
<p align="center"><sub>Task syntax, `[#A]`/`[#B]` priority badges, inline progress bar, and metadata child bullets in the editor</sub></p>

---

## 2. Status Keywords & Checkboxes

| Semantic Status | Accepted Tokens (case-insensitive) | Scheduling & Review Behavior |
|---|---|---|
| Open / To-do | `TODO`, `LATER`, `[ ]` | Automatically scheduled into free gaps in priority and list order |
| In progress | `DOING`, `NOW`, `IN-PROGRESS`, `[/]` | Scheduled first from "now" and starts automatic timing |
| Paused | `PAUSED` | Remains schedulable for its remaining duration after subtracting logged spans |
| Agent intermediate states | `TOREVIEW`, `NEEDOK`, `ERRORED`, `HITLIMIT`, `QUEUED`, `DELEGATED` | Syncs with live Agent state; stalled states do not count against human `DOING` limits |
| Parked / Waiting | `SUSPENDED`, `WAITING`, `WAIT`, `MAYBE` | Excluded from scheduling and capacity; listed under **Parked** |
| Completed | `DONE`, `YES`, `[x]`, `[X]` | Moves to **Done N** and feeds Day & periodic reviews |
| Cancelled / Failed | `CANCELLED`, `CANCELED`, `FAILED`, `NO`, `[-]` | Ignored for scheduling and capacity (retains `🤖`, mainline, and clock-settlement semantics) |

### Batch To-do Container: `todos:`
Start a parent bullet with `- todos:` (colon in English or Chinese) to treat its direct children as in-memory `TODO` items without rewriting your note until you interact with a task's state. Deeper grandchildren remain regular sub-notes:

```markdown
- todos:
	1. Draft spec 2h
	2. Edit demo video 1.5h
		- Trim intro first 10 min (note only, not a standalone task)
	3. DOING 10:20 Reply to emails
```

---

## 3. Time, Duration & Progress Parsing

- **Time ranges**: Supports 24-hour (`09:00-10:30`, `10-12`, `22:30-next day 01:00`), 12-hour AM/PM (`2:30pm-4pm`, `9:30am to 11:00am`), and Chinese time phrases. Non-clock quantifiers are ignored automatically.
- **Day cutoff & late sleep**: Times earlier than the configured **Day start cutoff** roll onto that logical day's late night (`+1440` min). Under late-sleeper presets, fixed events titled Sleep / 睡觉 starting before `04:00` and ending after `04:00` map to that day's early-morning stretch.
- **Timestamp immediately after a keyword**:
  - `DOING 14:05 Write doc`: started working at `14:05`;
  - `DONE 18:02 Write doc`: completed at `18:02`;
  - `DONE 14:00-15:30 Write doc`: actual span `14:00–15:30` (overridden by explicit `- ⏱` sub-bullets unless rolled over from yesterday with `←`).
- **Duration estimates**: Place after the keyword or at the end (`30m`, `45min`, `1.5h`, `2h30m`, `25-30m` using upper bound). Tasks without an estimate fall back to **Default task duration** (default `15m`).
  > `🤖` AI-logged entries require no estimate; phrases like `20m` inside a `DONE 🤖` title are never parsed as your personal estimate.
- **Progress markers**: `40%`, `1/3`, or `half`. The spiral schedules `estimate × (1 - progress)` and overlays a progress pattern on the arc.

---

## 4. Mainline `[#A]` & Priority Badges

Tasks support `[#A]`, `[#B]`, and `[#C]` priorities. Mainline `[#A]` tasks (and their human subtasks) render in green on the spiral, schedule immediately after `DOING` items and ahead of normal to-dos, and report completion progress in the capacity header (e.g., `🎯 ●◐○ Mainline 1/3`).

- **Shorthand auto-normalization**: Typing `todo a Draft plan`, `todoa Draft plan`, `[ ] b Email`, `DOING 14:05 a`, `TODO 🤖 a`, `[#a]`, or `- a ...` under `todos:` automatically normalizes to `[#A]` / `[#B]` / `[#C]` when the cursor leaves the line, rendering as colored square badges (`A` red / `B` amber / `C` blue) in both the editor and sidebar.
- **False-positive guard**: Phrases such as `todo a book`, `TODO A quick call`, or plain bullets `- a ...` are never expanded.
- **Important markers**: Beyond `[#A/B/C]`, tasks containing `⭐` or `‼️` (customizable via marker pills in Settings) highlight in red on the spiral.
- **Mainline goal prompt (optional)**: With **Ask for a goal when starting a mainline task** enabled, switching a `[#A]` task to `DOING` without an existing `🎯 Goal:` child opens a quick modal to record acceptance criteria before starting; cancelling returns the task to `TODO`.

---

## 5. Parent-Child Inheritance & Budget Deduplication

1. **Status inheritance**:
   - Statusless parent bullets or `TODO` parents never override child task statuses;
   - When a parent enters `DOING`, `PAUSED`, `SUSPENDED`, `WAITING`, `DONE`, or `CANCELLED`, human child tasks inherit that state (`CANCELLED` / `FAILED` suppresses children too);
   - **`🤖` AI child isolation**: Indented `🤖` child entries are never overwritten or dropped by a parent's `DOING` / `PAUSED` / `CANCELLED` state; only marking the parent `DONE` closes open `🤖` children, and `🤖` children never hijack a parent's `[#A]` mainline identity.
2. **Parent-child budget deduplication**:
   - If an **untimed** human parent has **human subtasks**, the parent becomes a container whose budget comes from its children (`🤖`-only children do not demote a human parent into a container);
   - If a **timed** human parent has untimed human sub-checklists (`- [ ]` / `- [x]`), those sub-steps fold into parent progress without double-counting capacity or appearing separately in Done/Review;
   - Enabling **Schedule top-level human tasks only** limits scheduling and budgets strictly to top-level human tasks.

---

## 6. Cross-Note Mirror Embeds (`![[Source Note#^block-id]]`)

Reference tasks stored in project notes inside today's daily note without duplicating text:

```markdown
- ![[Project Plan#^abc123]]
```

Nautilus Spiral reads the status and duration directly from the source line, and **status cycles, progress steps, or `- ⏱` writebacks from the sidebar update the source note line in place**.

---

- Previous: [01 · Install & Quick Start](01-Quick-Start.en) · Next: [03 · Spiral Dial, Scheduling & Capacity](03-Spiral-and-Scheduling.en)
