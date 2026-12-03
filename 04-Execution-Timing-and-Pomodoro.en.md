# Execution, Timing & Pomodoro

[简体中文](04-Execution-Timing-and-Pomodoro) · **English**

This page documents sidebar and dial quick actions, task pinning, cascading context menus, blank-slot creation, automatic `DOING` timing and `- ⏱` writeback rules, concurrency/idle guards, the lightweight Pomodoro timer, and untimed task backfill.

---

## 1. Quick Actions, Pinning & Context Menus

- **One-click status dot cycle**: Click the status dot beside any row in **Up next** to cycle **`original state → DONE → SUSPENDED → original state`** while preserving `DOING HH:MM`, priority badges, and `todos:` formatting without moving editor focus.
- **`Shift + Click` progress stepping**: Hold `Shift` and click any task arc, outer label, or list row to advance progress by the configured step (default `25%`), automatically marking `DONE` at `100%`; `Alt + Shift + Click` steps backward.
- **Task pinning (v2.7.11+)**: Pin or unpin open tasks per day from the context menu so pinned items stay prioritized at the top of the schedule (with one-click unpin-all support).

### Cascading Task Context Menus (v2.7.12+)
Right-click any row in **Mainline**, **Up next**, **Won't fit**, or **Parked**, or right-click an open task arc on the spiral dial, to access:

1. **Pomodoro quick actions** (switches to **⏹ Stop current Pomodoro** when that task is already active);
2. **Advance / step back progress**;
3. **Human status submenu** (safe-triangle protected cascading menu): `TODO`, `DOING`, `DONE`, `PAUSED`, `WAITING`, `SUSPENDED`, `CANCELLED`;
4. **Priority submenu**: `[#A]`, `[#B]`, `[#C]`, or **Clear priority**;
5. **Linked Agent session actions** (when AI sessions are attached);
6. **Pin / Unpin task** and **Show in daily note / source note**.

### Blank-Slot & Unrecorded-Gap Creation (v2.7.12+)
Right-click any **uncolored future free slot** or **hatched unrecorded gap** on the spiral SVG to act directly at the clicked timestamp:

- **Create a scheduled task, fixed event, or flexible to-do** at that time;
- **Backfill a completed task** onto a past unrecorded stretch;
- **Start or fill a Pomodoro** on the current free gap;
- **Set today's start or end bound** to the clicked time.

---

## 2. Automatic Timing & `- ⏱` Writeback Rules

Switching a human task to `DOING`—whether typed in the note, toggled via hotkey, or chosen in the sidebar—starts accumulating segments in `workLog`:

- **Silent states (`DOING ↔ TODO ↔ WAITING`)**: Accumulates elapsed spans in memory without inserting `- ⏱` lines into your note.
- **Writeback states (`DONE` / `PAUSED` / `SUSPENDED` / `FAILED` / `CANCELLED`)**: When **Write actual time spans back to note** is enabled (default), transitioning into these states appends accumulated spans at the **end** of the task's child block:
  ```markdown
  - DONE Weekly report 1h
  	- Working notes
  	- ⏱ 09:10–09:35, 10:00–10:25 · total 50m
  ```
  - Appended at the end of child bullets so notes right beneath the task title stay uninterrupted;
  - Skips redundant `- ⏱` output when a task already records a matching single span like `DONE 09:00-09:30 Task`;
  - Renaming an active `DOING` task automatically migrates its running timer to the new title;
  - `🤖` AI-logged entries are timed exclusively by Agent Deck and skipped by human auto-timing and idle-pause checks.

### Concurrency & Idle Safeguards (Configurable)
- **Max 3 concurrent `DOING` tasks**: Starting a 4th human `DOING` item pauses the oldest one automatically and notifies you (tasks running a Pomodoro or delegated to an Agent are exempt).
- **Auto-pause after 3 hours idle**: If a `DOING` task and its child block receive no edits for 3 hours, it automatically transitions to `PAUSED` to prevent runaway timers.

---

## 3. 🍅 Lightweight Pomodoro

Appears below the capacity bar only when viewing **Today**, reserving focus blocks visually without displacing your schedule:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-full-panel.png" width="420" alt="15m / 25m / Custom Pomodoro bar below the capacity header" />
</p>
<p align="center"><sub>15m / 25m / Custom Pomodoro presets beneath the capacity header on Today's view</sub></p>

- **Three ways to start**:
  1. **Click Play on the Pomodoro bar**: Automatically binds to your current manual `DOING` task, or starts a standalone note-free Pomodoro if none is active.
  2. **Task context menu**: Start with your default preset, **Start with estimate**, or quick `25m` / `15m` presets directly from any list row or open spiral arc.
  3. **Fixed event menu / Cursor command**: Right-click a fixed event for a standalone Pomodoro carrying that event's title, or run **Start Pomodoro for task at cursor** inside the editor.
- **Outer-rail visualization**: Active Pomodoros render along the spiral's outer rail as a **solid elapsed arc + dashed unrealized reservation with a hollow end dot**. Left-click jumps to the bound task; right-click stops the timer; finished rounds leave subtle archival arcs.
- **Completion & writeback**: When a round finishes or stops after `≥ 1 min` (floored), bound human tasks record/merge `- ⏱` even if global writeback is disabled, with a prompt offering **Pause (`PAUSED`) / Another round (or stay `DOING`) / Mark `DONE`**.

> Walkthrough video of Pomodoro timing, multi-segment clock writeback, and daily review (English captions): https://github.com/user-attachments/assets/253781c1-fbfe-43d4-9c41-cc9446c6a369

---

## 4. Untimed Completed Tasks & Actual-Time Backfill

When you check off `- [x] Tidy desk` or write `- DONE Drop off parcel` without running a timer:

- **Single Done list**: All completed tasks remain in **Done N**; items without recorded actual spans clearly display **Untimed** instead of faking the default `15m`.
- **Four right-click backfill entry points**: Right-click any completed non-game, non-review item in **Done N**, **🎯 Mainline**, **📋 Day review**, or directly on the spiral dial/labels to select **⏱ Log actual time…** (or **⏱ Edit actual time…**).
- **Two input modes without faking timestamps**:
  - **Duration only** (`25m`, `1h10m`, `25`, or quick pills `15m` / `30m` / `45m` / `1h`): writes `- ⏱ total 25m`. Never fabricates fake start/end times or fake dial arcs, while immediately updating actual totals and reviews;
  - **Time range** (`14:00-14:25`, `2pm-2:30pm`): writes `- ⏱ 14:00–14:25 · total 25m` and draws the corresponding span on today's spiral and time bill;
  - Preserves any existing Agent Deck `<!-- ad-clock:... -->` child lines alongside manual `- ⏱` entries.

---

- Previous: [03 · Spiral Dial, Scheduling & Capacity](03-Spiral-and-Scheduling.en) · Next: [05 · Day Review, 6D Analytics & Overview](05-Review-and-Calibration.en)
