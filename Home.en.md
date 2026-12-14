# 🌀 Nautilus Spiral Documentation

[简体中文](Home) · **English**

<div align="center">

<img src="https://raw.githubusercontent.com/MatsuriMW/nautilus-spiral/main/assets/hero-banner.en.svg" width="100%" alt="Nautilus Spiral — Daily-note-driven spiral day planner for Obsidian" />

<br />

<img src="https://raw.githubusercontent.com/MatsuriMW/nautilus-spiral/main/assets/demo.gif" width="380" alt="Nautilus Spiral live demo: spiral day dial, Pomodoro timer, and Up next task list" />

</div>

> **Render today's daily note events, to-dos, Pomodoro reservations, and AI session spans into a live 12-hour spiral timeline.**
>
> Complete feature reference for **Nautilus Spiral (v2.11+)** covering data model, daily-note syntax, auto-scheduling, automatic timing & Pomodoro, Day/6D/Long-Range Overview analytics, and external integrations.

---

## Core Design Principles

Instead of forcing you to maintain a separate task database, Nautilus Spiral treats your **Markdown daily note as the single source of truth (SSOT)**:

1. **Pinned fixed events**: Time-ranged bullets (such as `14:00-15:00 Team sync`) and read-only calendar events stay pinned to their exact clock spans and cannot be displaced by to-dos.
2. **Dynamic gap scheduling**: To-dos tagged with `TODO` and an estimate (such as `30m`) flow automatically from "now" into free gaps by priority and list order. As time advances, open items shift forward and capacity overflow is calculated live.
3. **Timing & actual writeback**: Switching a task to `DOING` or running a Pomodoro records actual elapsed segments (`- ⏱`). Completed tasks marked `DONE` without timing stay marked **Untimed** in **Done** and **Day review**, where you can backfill actual duration or spans via right-click.
4. **AI session isolation**: `🤖` entries logged by Agent Deck or local AI log scanners never require personal duration estimates; they render using real completion timestamps and session spans without polluting your estimation calibration.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-full-panel.png" width="420" alt="Full Nautilus Spiral sidebar showing compact header toggles, capacity & AI collaboration totals, Pomodoro bar, outer labels, and Up Next list" />
</p>
<p align="center"><sub>Main sidebar: schedule/label toggles, capacity budget, Pomodoro bar, 12-hour spiral dial, and Up Next list</sub></p>

---

## Documentation Modules

| Page | Covered Features |
|---|---|
| [01 · Install & Quick Start](01-Quick-Start.en) | Installation options, first-run behavior, daily-note path detection, missing-note policies, basic syntax, and experience presets |
| [02 · Daily Note Syntax & Priorities](02-Daily-Note-Syntax.en) | Line parsing rules, status keywords & checkboxes, `todos:` batch containers, time/duration/progress syntax, `[#A]` mainline & badges, parent-child inheritance & budget dedup, cross-note mirror blocks |
| [03 · Spiral Dial, Scheduling & Capacity](03-Spiral-and-Scheduling.en) | Spiral track layers, auto-scheduling queue (split-chunk / whole-task / parallel / event order barrier), capacity & dual budgets, 4-state outer labels, **2.5D Main Spiral relief (Pro)**, schedule presets, 6s playback & embedded spirals, **Focus view (1h Focus Now / single-task focus)** |
| [04 · Execution, Timing & Pomodoro](04-Execution-Timing-and-Pomodoro.en) | Sidebar quick actions, task pinning (v2.7.11+), cascading right-click submenus & blank-slot creation (v2.7.12+), `DOING` auto-timing & `- ⏱` writeback, concurrency/idle guards, Pomodoro & untimed backfill |
| [05 · Day Review, 6D Analytics & Overview](05-Review-and-Calibration.en) | Day review states, 30-day category calibration, 6-dimensional Spiral Review dashboard (Day/Week/Month), Long-Range Overview workspace (**2.5D Dial & Cycle relief**, **Streamgraph · Galaxy / Ink**, Compare & Insights), and **one-click AI daily planning prompt** |
| [06 · Agent Deck, Calendars & Widgets](06-Integrations-and-Agent-Deck.en) | Agent Deck integration & **cross-day continuation tracking**, standalone 5-agent fallback, read-only macOS / Google / **iCal subscription** calendars, gaming time tracking, macOS widgets, Telegram Companion & cross-platform matrix |
| [07 · Settings, Commands & FAQ](07-Settings-Commands-and-FAQ.en) | 6-tab settings reference, Command Palette directory, live status modal, and troubleshooting FAQ |

---

## Nautilus Spiral Pro (One-Time Purchase + Free Updates)

Daily 2D spiral scheduling stays **free forever**; deep multi-day analytics and **2.5D Workload Relief Views** belong to **Nautilus Spiral Pro** (**14-day full free trial** starting on your 2nd open of Review or Main Spiral 2.5D).

- **Free Forever**:
  - Daily 2D spiral scheduling
  - Journal parsing
  - Outer-rail Pomodoro
  - Read-only calendar sync & sidebar **Day review**
  - ...
- **Pro Capabilities**:
  - **2.5D Main Spiral workload relief view** (Isometric / High-Angle, 360° turntable, 1×–3× concurrency relief, smooth morph)
  - **7–400d Long-Range Overview** (with **2.5D Multi-Day Dial & Cycle Spiral** relief views plus **Streamgraph** in **Galaxy / Ink** skins tracking project time, model tokens, AI assistants, and energy mix over time)
  - 6-dimensional Spiral Review (Day / Week / Month)
  - One-click AI daily planning profile
  - Clear, complete long-term journal review
  - Insights into daily rhythm & peak energy windows
  - ...
- **One-Time Perpetual License**: Pay **$9** once, own forever with 6 months of free version updates (no subscription; 14-day free trial starting on your 2nd Pro open, supporting both offline Keys and online two-device activation—zero journal data leaves your device), **unlocking both the desktop plugin edition and the upcoming standalone iOS edition**.
- **We value paid users' feedback**: Post ideas on the [Roadmap](https://matsuri.site/portfolio/journal-workflow/#wishlist) for priority consideration, or get your key at [Nautilus Spiral Pro](https://matsuri.site/portfolio/journal-workflow/#pro).

---

## Links

- **Nautilus Spiral Pro (One-Time Purchase + Free Updates)**: [View Benefits & Get License Key](https://matsuri.site/portfolio/journal-workflow/#pro)
- **Repository**: [MatsuriMW/nautilus-spiral](https://github.com/MatsuriMW/nautilus-spiral)
- **Releases**: [GitHub Releases](https://github.com/MatsuriMW/nautilus-spiral/releases/latest)
- **Bug Reports**: [GitHub Issues](https://github.com/MatsuriMW/nautilus-spiral/issues)
- **Roadmap**: [Roadmap](https://matsuri.site/portfolio/journal-workflow/#wishlist)
- **Discord Community**: [Join Discord](https://discord.gg/hVPpAnChv7)
