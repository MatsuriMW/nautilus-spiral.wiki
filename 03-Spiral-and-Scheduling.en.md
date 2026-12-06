# Spiral Dial, Scheduling & Capacity

[简体中文](03-Spiral-and-Scheduling) · **English**

This page covers the 12-hour spiral dial layers, automatic scheduling algorithm, capacity and dual-budget calculations, 4-state outer callout labels, schedule bounds, 6-second day playback, and embedded daily spirals.

---

## 1. Reading the 12-Hour Spiral Dial

The spiral starts at your **day start hour** on the outermost ring and winds clockwise toward the inner **day end hour** (12 hours per turn):

| Visual Layer | Meaning |
|---|---|
| **Outer hour numbers & tick notches** | 12-hour clock ticks; active on-the-hour marks inside the base rail show subtle notches |
| **Warm amber arcs** | Fixed events (typed time ranges, pinned to-dos, or read-only calendar events) |
| **Green arcs** | `[#A]` mainline tasks (active or scheduled) |
| **Blue / status-tinted arcs** | Regular to-dos (solid = upcoming; translucent = elapsed work; pulsing = `DOING`; muted = `DONE`) |
| **Red arcs** | Tasks carrying `⭐`, `‼️`, or custom important markers |
| **Hatched segments** | Past stretches with no logged tasks, events, Agent sessions, or gaming activity |
| **Outer rail thin arcs** | Lightweight Pomodoro rail (solid = elapsed; dashed + hollow dot = unrealized reservation; faint arc = finished rounds) |
| **Inner colored rings** | Outer set shows brand-colored AI Agent activity spans; innermost tracks show 🎮 gaming and review sessions |
| **Now pointer & hollow end handles** | Gray pointer marks the current time; drag either hollow endpoint handle along the spiral to adjust today's start/end in 5-minute steps (double-click to reset) |

> **Hover linking & click navigation**: Hovering any arc, hatched stretch, or list row highlights all linked spans and displays exact start/end times and duration in the top inspection bar. Clicking opens the corresponding line in your note (or calendar app for calendar events).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-hover-highlight.png" width="520" alt="Hovering a spiral segment highlights its arc and solid leader line while displaying details in the top bar" />
</p>
<p align="center"><sub>Hovering any spiral arc highlights linked segments and leader lines with full span details at the top</sub></p>

---

## 2. Auto-Scheduling Rules

1. **Scheduling window**: Today schedules from **now** to **day end**; future dates schedule from **day start** to **day end**; past dates leave open items in **Unfinished**.
2. **Events reserve first**: Fixed events and pinned to-dos carve out the remaining free gaps.
3. **Priority queue order**:
   - Active `DOING` tasks (top-level/human items before indented `🤖` children)
   - `[#A]` mainline tasks (non-`DOING`)
   - Remaining open human tasks in daily-note order
   - Non-active indented `🤖` sub-items
4. **Parallel `DOING`**: With **Schedule DOING tasks in parallel** enabled (default), concurrent `DOING` tasks start side by side at "now" in staggered lanes, reserving the duration of the longest active item.
5. **Split-chunk vs whole-task placement**:
   - **Allow splitting long tasks across gaps** enabled (default): tasks longer than **Min split chunk** (default `25m`) split across free gaps; shorter tasks that do not fit jump to the next large-enough gap so smaller tasks behind them can fill tight slots first.
   - Disabled: all non-`DOING` tasks require a single contiguous gap large enough for their full remaining duration.
6. **Optional event-order barrier**: Enabling **Keep tasks after fixed events in note order** in **Review & timing** ensures tasks written beneath a fixed event in your note never schedule earlier than that event's end time.

---

## 3. Capacity Bar & Dual Budgets

The top capacity area (mirrored in the status bar and **How's today going** modal) uses one consistent formula:

- **Top summary line**: `📋 Planned Xh · Spare Yh · Z% left`
  - Turns red **`Overload`** when total open demand exceeds remaining available time;
  - Shows **`Too fragmented`** when total spare minutes suffice overall but no single gap fits a whole-placement task;
  - Once 10+ comparable tasks exist in the past 30 days and historical bias exceeds 15%, hovering appends an adjusted estimate (`~Xh by history`).
- **Live dual budget line**: `Available a / b · Events c / d`
  - `a / b`: remaining schedulable minutes from now to day end / total schedulable minutes after subtracting fixed events;
  - `c / d`: upcoming fixed-event minutes / total day fixed-event minutes (overlapping events counted once via union);
  - **`🔥` indicator** sits beside whichever budget is actively draining right now.
- **Won't-fit summary**: Overflowed items collect under **🚫 Won't fit · total deficit · N** (or **Unfinished · N** on past days).

---

## 4. Outer Callout Labels, Schedule Presets, Playback & Embeds

### Outer Callout Labels (4 Modes)
Left-click the header `🏷` button to cycle modes, or right-click to jump straight to a mode:

| Mode | Behavior |
|---|---|
| **Auto** (default) | Shows all labels on wide panes; narrows to open tasks and events in slim sidebars (past days show all) |
| **Open only** | Hides completed-task labels |
| **All** | Displays all labels including completed tasks (struck through) |
| **Off** | Renders the spiral dial without outer callouts |

Supports both **two-line detail cards** and **contour-aligned compact labels**, with collision-free stacking on dense multi-agent days and downward callouts for lower-arc segments.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-labels-cards.png" width="420" alt="Two-line outer spiral label cards with color bars, AI icons, time spans, and durations" />
      <br />
      <sub><b>Two-line detail cards</b> — status color, AI icon, span, and duration</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-contour-labels.png" width="420" alt="Contour-aligned compact labels stacked cleanly alongside multi-ring AI arcs" />
      <br />
      <sub><b>Contour-aligned compact labels</b> — collision-free stacking on busy days</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-unrecorded-bottom-label.png" width="420" alt="Unrecorded gap inspection at the top and adaptive bottom callout placement below the dial" />
</p>
<p align="center"><sub>Unrecorded-gap inspection &amp; adaptive bottom callout placement</sub></p>

### Schedule Presets, 2.5D Main Spiral, 6s Playback & Embeds
- **Header toggles**: `👁` hides or shows completed blocks without altering your note; the **layers toggle (`2.5D`)** (Pro · 14-day free trial; right-click switches **Isometric / High-Angle**) opens the 2.5D workload relief view; `▾` collapses or expands the spiral SVG.
- **2.5D Main Spiral Workload Relief (Pro · 14-day free trial)**: Extrudes instantaneous concurrent load (human work + parallel AI sessions + Pomodoro + note pulses) along the two spiral turns with a `1×–3×` ruler at bottom-left, while gaming and upcoming scheduled items stay flat. Supports 360° drag rotation (pan when zoomed; hold `Shift` to keep rotating), wheel zoom, `Shift+wheel` yaw, double-click reset, and a `?` reading guide; exiting back to 2D flattens smoothly while retaining your current yaw until refresh or date change.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/spiral-25d.png" width="420" alt="Main Spiral 2.5D workload relief view with 1×–3× ruler and extruded concurrent human + AI workload" />
</p>
<p align="center"><sub>Main Spiral 2.5D Workload Relief (Pro): inspect concurrent human + AI workload peaks and active Pomodoros in 3D</sub></p>
- **Sun/Moon schedule bounds**: Click the header schedule icon (or run **Set today's start / end time**) to override today's start/end (`10:30`, `1030`, `next day 02:30`), switch between built-in presets (**Regular 07–24**, **Late sleeper 08–28**, **Night owl 08–32**), or save custom presets. **Presets act only as defaults**: earlier or later entries automatically expand the spiral.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/schedule-bounds-popover.png" width="480" alt="Today's wake/end time override modal" />
</p>
<p align="center"><sub>Today's start/end override modal with one-click Now and Default buttons</sub></p>

- **▷ 6-second day playback**: Replays events, completions, unrecorded stretches, and task flow across the entire day in 6 seconds with a live clock caption—completely read-only.
- **Embedded daily spirals**: Insert an empty ```` ```nautilus-spiral ``` ```` code block (or run **Insert spiral into daily note**) to render that note's read-only spiral inside Reading View and Live Preview, complete with hover controls to toggle completed items or jump to the sidebar.

---

- Previous: [02 · Daily Note Syntax & Priorities](02-Daily-Note-Syntax.en) · Next: [04 · Execution, Timing & Pomodoro](04-Execution-Timing-and-Pomodoro.en)
