# Day Review, 6D Analytics & Long-Range Overview

[简体中文](05-Review-and-Calibration) · **English**

This page covers Nautilus Spiral's review and long-range insight system: the sidebar **Day review**, 30-day **Estimate vs actual** calibration, the **6-dimensional Spiral Review** dashboard (Day / Week / Month), the **Long-Range Overview** multi-day workspace (with **v2.11+ Streamgraph**), and the **one-click AI daily planning prompt**.

> **Pro License**: Daily 2D spiral scheduling, journal logging, Pomodoro, and sidebar **Day review** stay **free forever**. The **2.5D Main Spiral view**, full **6-dimensional Spiral Review**, **Long-Range Overview** (with **2.5D Dial & Cycle relief** and **Streamgraph** in Galaxy / Ink skins), and **AI planning profile export** include a **14-day full-featured free trial** starting on your **2nd open of Review or 2.5D**, unlocking permanently via License Key (**$9** early-bird one-time perpetual purchase including 6 months of all version updates—owned versions remain usable forever with no forced renewal, supporting offline Keys and online 2-device activation).

---

## 1. 📋 Day Review: Plan vs Actual

Located at the bottom of the sidebar list (collapsible with live summary header such as `▸ 📋 Day review · Done 5/8 · +18m`), listing items in daily-note order:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/daily-review-section.png" width="420" alt="Done list showing Untimed badge and Day review section comparing estimates with actuals" />
</p>
<p align="center"><sub>Untimed marker in the Done group and per-task comparison in Day review</sub></p>

| Status Badge | Meaning | Included in Header Variance? |
|---|---|---|
| **Compared** | Completed with recorded actual time; displays `actual − estimate` (amber when over) | ✅ Yes |
| **Untimed** | Completed without logged actual duration (right-click to backfill) | ❌ No |
| **In progress** | Currently `DOING`, showing elapsed time so far | ❌ No |
| **Paused** | Open task with partial prior work logged | ❌ No |
| **Not started** | Open to-do with no timing recorded yet | ❌ No |
| **Unestimated** | Completed with actual time logged directly (e.g., `DONE 18:02 Draft 2h`) without prior estimate | ❌ No |

### `🤖` AI-Logged Entries in Reviews
- Standalone `🤖` entries **require no duration estimate**, display actual completion time and session duration directly, and **are excluded from personal variance comparisons and "Unestimated" labels**.
- When a **human parent task** has `🤖` child subtasks with `- ⏱` spans, those child durations automatically **roll up into the parent's actual total** for comparison against the parent's estimate.

---

## 2. 📏 30-Day Calibration & Schedule Feedback

Configured in **Review & timing** (default `30` days, up to `365` days), aggregating completed human tasks that carry both an estimate and actual duration:

- **Overall accuracy**: total variance percentage, count of underestimated / overestimated / accurate (`±20%`) items, and median actual-to-estimate ratio;
- **Category multipliers**: grouped by `#tag` and `[[WikiLink]]` project (e.g., `×1.6 #video`);
- **Extreme outliers**: lists top underestimated and overestimated tasks with one-click jump back to the source journal line;
- **Live scheduling feedback**: once a `#tag` or `[[project]]` reaches `≥ 2` samples with `≥ 15%` bias, hovering a matching open task suggests its historical expectation; at `≥ 10` total samples, the capacity header surfaces overall calibration hints.

---

## 3. 📊 6-Dimensional Spiral Review Dashboard (Day / Week / Month)

Click **📏 Open full Day / Week / Month review ↗** at the bottom of the sidebar or run **Estimate vs actual (review)** to open the full dashboard tab:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-review-dashboard.png" width="840" alt="6-dimensional Spiral Review dashboard with Day/Week/Month switcher, KPIs, time bill, 8-week trend, 24-hour rhythm, and rollover list" />
</p>
<p align="center"><sub>6-dimensional Spiral Review: time bills, 8-week calibration trend, 24-hour rhythm, human-AI leverage, and rollover diagnostics</sub></p>

1. **Core KPI cards**: Estimation accuracy (ratio, within-`±20%` hit count, median), Mainline & plan fulfillment (including tasks stuck `≥ 3` days), Human-AI parallel leverage (ratio & tokens), and Focus integrity (mean block length, Pomodoro completion/interruption rate, daily events).
2. **Time bill & daily stacked bars**: Breaks every day into **Mainline, Regular tasks, Fixed events, AI collaboration, Gaming (if enabled), and Unrecorded**.
3. **8-week calibration trend**: Line chart tracking convergence toward `1.0×`.
4. **24-hour rhythm heatmap & fragmentation diagnostics**: Hourly human focus, AI activity (including peak concurrency), and unrecorded gaps.
5. **Agent Deck human-AI diagnostics (when paired)**: Mainline/plan alignment vs unplanned drift, AI-assisted vs solo estimation accuracy, and high-turn/unlinked rework session inspection.
6. **Category calibration, top-5 bias lists, reason chips & export**:
   - Tag high-variance items with preset or custom reason chips (stored locally for 180 days);
   - Top-right buttons for **Write to today's note**, **Copy Markdown**, and **Delegate review to primary Agent** (using your customizable prompt template).

---

## 4. 🧭 Long-Range Overview: Multi-Day History Workspace (v2.8.0+ / v2.11+ Streamgraph)

Switch to **Overview** in the Spiral Review header or run **Open long-term history overview (dial / cycle spiral)** to analyze 90–400 days of journals, Pomodoro logs, AI sessions, gaming logs, and annotations in one view (backed by incremental `overview-cache.json` v4 pre-aggregating `aiModels` / `aiAgents` for instant 90-day startup and background 400-day backfill):

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-dial.png" width="840" alt="Long-Range Overview workspace showing multi-day phase timeline, Key Findings sparklines, 30-day concentric dial, and Selected Day inspector" />
</p>
<p align="center"><sub>Long-Range Overview workspace: phase timeline, Key Findings strip, 30-day concentric dial, and Selected Day card</sub></p>

### 4.1 Toolbar & Multi-Day Timeline
- **Range & month shortcuts**: Opens to the last 7 days by default; switch `7 / 30 / 60` days or enter a **Custom** day count (`1–400` days), or click any month tick to focus that full calendar month; scrub days via pointer drag or `←` / `→` keys.
- **Human vs AI bars & coverage**: Upward bars reflect daily human work, inverted orange bars reflect AI runtime, and the bottom track distinguishes timed spans, completion-only inferred days, and missing notes.
- **Automatic rhythm phases**: Segments rhythm shifts (`≥ 90m` start-time median shifts and `≥ 10d` missing gaps)—left-click to scope a phase, double-click or right-click to rename, with context bands and anomaly/note/rating/experiment markers overlaid.

### 4.2 Multi-Day Concentric Dial
- **Granularity & zoom controls**: Toggle **1 day** or **1 week** per ring (`90d` suggests week rings automatically); zoom and pan with scroll wheel, buttons, `+` / `-` / `0` keys, double-click, or full-width toggle (`⤢`).
- **Draggable Time Window**: Enable **Time window** to drag-rotate or resize a radial window on the outer rim while the inner 48-bin half-hour frequency petals highlight matching output density.
- **Median curves, filters & goals**: Renders smoothed start/end median curves (dotted ticks for inferred-only days), category & AI-line filters, optional calm rhythm goal guides, and subtle orange dots for outlier days.
- **Core rhythm gravity ring & day-focus dimming (v2.8.2+)**: Inside the center bezel, a **rhythm gravity offset ring** shifts away from a centered dashed reference circle—its needle angle marks the active peak hour and its offset reflects routine concentration (toggling **Show AI lines** overlays a dashed AI gravity ring); hover or click a gravity ring to accentuate it and light up matching inner frequency petals, and click any outer day ring to highlight that day while gently dimming all others (click again or blank space to restore).

- **2.5D Workload Relief View**: Switch `2D` → **`2.5D`** in the dial toolbar (with Isometric / High-Angle camera, 360° drag rotation, wheel zoom, zoomed pan, and a `?` reading guide) to stack human effort at the base and concurrent AI workload on top (`1×–3×` ruler), colored by top AI projects (`Top 6 + Other`) with multi-day playback support.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-dial-25d.png" width="520" alt="Multi-Day Concentric Dial 2.5D view with stacked human + concurrent AI height, 1×–3× ruler, frequency petals, and AI project chips" />
</p>
<p align="center"><sub>Multi-Day Concentric Dial 2.5D view: stacked human + concurrent AI height, <code>1×–3×</code> workload scale &amp; AI project filter chips</sub></p>

> Live demo scrubbing the timeline in 30-day mode, updating the concentric dial, core rhythm gravity ring, and right-hand daily spiral in sync:

https://github.com/user-attachments/assets/75e5259d-0c32-4ec6-b145-afb222ec4667

### 4.3 Cycle Spiral
Wraps **Week / Month / Quarter / Year** into a continuous two-turn spiral matching the daily dial grammar with `‹` / `›` period stepping:
- **Week mode**: Draws individual task arcs, completion dots, and AI rings;
- **Month / Quarter / Year modes**: Colors days by activity intensity for the active filter and hatches missing journal days;
- **2.5D Cycle Relief**: Switch to **`2.5D`** to extrude each day/block by total human + AI volume with a scaled daily-total ruler across weeks, months, quarters, or full years.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-cycle-25d.png" width="520" alt="Cycle Spiral 2.5D view in Quarter mode extruding daily human + AI totals along two continuous turns" />
</p>
<p align="center"><sub>Cycle Spiral 2.5D view (Quarter): two continuous turns extruded by daily human + AI total volume</sub></p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-cycle.png" width="420" alt="Cycle Spiral in Week mode showing task arcs, completion dots, and focused day outline" />
      <br />
      <sub><b>Cycle Spiral (Week)</b> — per-day task arcs and completion dots</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-cycle-month.png" width="420" alt="Cycle Spiral in Month mode shaded by daily intensity with mainline and anomaly markers" />
      <br />
      <sub><b>Cycle Spiral (Month)</b> — intensity shading with mainline and outlier markers</sub>
    </td>
  </tr>
</table>

### 4.4 Streamgraph (Galaxy / Ink · Pro)

Click **`Stream`** in the **Spiral Review → Overview** toolbar (Pro · 14-day free trial) to visualize **how your time invested across projects, AI model token consumption, collaboration hours per AI assistant, and overall energy mix (mainline / planned / unplanned / events / games / AI) evolve and shift over time**:

- **Dual visual skins**: Defaults to **Galaxy** (deep-space particle ribbons with optional **Drift** animation respecting reduced-motion settings); switch anytime to **Ink** (low-saturation paper ink with Nautilus shell striations adapting to Obsidian's light/dark theme).
- **Four facets & three baselines**: Switch across **AI projects / Models / Agents / Energy**, and toggle **Stream (Wiggle) / 100% share / Stacked** baselines to compare flow shifts, proportional mix, and total daily volume.
- **Smoothing, single-line readout & interactive focus**: Adjust the `1d–14d` Gaussian smoothing slider, expand to full width (`⤢`), or **Export PNG**. Hovering updates the single-line daily readout bar above the chart; **click a legend chip or double-click a ribbon to solo** (click/double-click again to clear), and **click the canvas to sync and inspect that day in the right-hand card**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-stream-showcase-1.png" width="840" alt="Long-Range Overview Streamgraph (Galaxy skin): AI Projects time investment (left) and AI Models token consumption (right) over time" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-stream-showcase-2.png" width="840" alt="Long-Range Overview Streamgraph (Galaxy skin): AI Agents collaboration hours (left) and Energy Mix breakdown (right) over time" />
</p>
<p align="center"><sub>Streamgraph (Galaxy default skin): tracking AI Projects, AI Models (Tokens), AI Agents (Hours), and Energy Mix over time</sub></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-stream-ink.png" width="640" alt="Streamgraph Ink skin (AI projects) showing low-saturation paper-ink ribbons and Nautilus shell growth lines" />
</p>
<p align="center"><sub>Streamgraph · Ink Skin: low-saturation paper-ink ribbons and Nautilus shell striations matching Obsidian's theme</sub></p>

> Interactive Streamgraph demo — hover single-line daily readouts, focus ribbons, and switch across Projects, Models & Energy (24s, silent):

https://github.com/user-attachments/assets/1c323258-badd-45c2-83dc-0858cc415ec2

### 4.5 Compare View
Compare **Current vs Previous**, **Weekdays vs Weekends**, **Two Rhythm Phases** (arbitrary dropdown selection), **Before vs After Change**, or **Context vs Normal** side by side with two mini concentric dials, a 48-bin polar time-of-day delta radar (green outward = more, orange inward = less), and a multi-metric table with signed `Δ` columns.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-compare.png" width="520" alt="Compare View showing dual 30-day concentric dials, 48-bin polar delta chart, and delta metric table" />
</p>
<p align="center"><sub>Compare View: dual concentric dials, 48-bin hourly delta radar, and signed Δ metric table</sub></p>

### 4.6 Selected Day & Time-Window Cards
- **Mini spiral & timeline**: Displays the focused day's mini spiral (layered over a faint recent-baseline ring), itemized spans and completion points (including elapsed timed work on open tasks), and one-click **Open note / Open in spiral** or line jumps.
- **Plan fulfillment, focus, rating & notes**: Reports completion rate, rollover streak, focus fragmentation, 1–5 self-rating, and review note (saved locally in Overview with one-click append to that day's journal).
- **Time-window stats card**: When **Time window** is active, displays 6 window metrics with period-over-period delta arrows.

### 4.7 Key Findings, Advanced Insights & Persistence
- **Key Findings strip**: Surfaces outlier days, phase shifts, rollover streaks, strongest all-history habit correlation, and goal attainment with inline sparklines and one-click focus/compare/highlight buttons (plus **Restore range**).
- **Show advanced & Action Suggestions**: **Show advanced** reveals **Habit Correlations** (400-day median comparisons with small-sample tags), **Rhythm Experiments**, **Special Contexts**, and **Rhythm Goals**; **Action Suggestions** can select peak windows on the dial, apply updated mainline nudges directly, log experiments, switch to AI-only lines, or append markdown summaries to today's review. All annotations persist in `overview-meta.json` inside the plugin folder.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/overview-advanced.png" width="840" alt="Long-Range Overview advanced insight cards and Action Suggestions" />
</p>
<p align="center"><sub>Advanced insight cards and Action Suggestions: habit correlations, experiments, special contexts, rhythm goals, and direct actions</sub></p>

---

## 5. 🗓 One-Click AI Daily Planning Prompt & Companion Agent Skill

Click **`🗓 Copy AI Plan Prompt`** in Spiral Review or **`🗓 AI Plan`** in Long-Range Overview—or run **Copy AI daily planning prompt for today (with time profile)** (or tomorrow) from the Command Palette—to package your real history and target-day context in one click:

- **Personal time-consumption profile**: 30-day wake/wrap-up medians, peak 3-hour focus window, category estimate multipliers by `#tag` / `[[project]]`, multi-day rollovers, and AI parallelism baseline;
- **Target-day schedule constraints**: Today's or tomorrow's fixed events, read-only calendar events, open to-dos, and remaining schedulable capacity;
- **Syntax-ready output rules**: Paste into any chat AI (ChatGPT, Claude, DeepSeek, etc.) to receive copy-ready Nautilus Spiral Markdown blocks.

Local coding/knowledge agent users (Claude Code, Codex, OpenClaw, etc.) can run **Copy AI daily planner Skill (SKILL.md for local agents)** or read the standalone template and Skill spec in [AI Daily Planning Prompt & Companion Agent Skill](https://github.com/MatsuriMW/nautilus-spiral/blob/main/docs/ai-planner-prompt.md).

---

- Previous: [04 · Execution, Timing & Pomodoro](04-Execution-Timing-and-Pomodoro.en) · Next: [06 · Agent Deck, Calendars & Widgets](06-Integrations-and-Agent-Deck.en)
