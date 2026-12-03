# 🌀 Nautilus Spiral Documentation

[简体中文](Home) · **English**

<div align="center">

<img src="https://raw.githubusercontent.com/MatsuriMW/nautilus-spiral/main/assets/hero-banner.en.svg" width="100%" alt="Nautilus Spiral — Daily-note-driven spiral day planner for Obsidian" />

<br />

<img src="https://raw.githubusercontent.com/MatsuriMW/nautilus-spiral/main/assets/demo.gif" width="380" alt="Nautilus Spiral live demo: spiral day dial, Pomodoro timer, and Up next task list" />

</div>

> **Render today's daily note events, to-dos, Pomodoro reservations, and AI session spans into a live 12-hour spiral timeline.**
>
> Complete feature reference for **Nautilus Spiral (v2.8.0+)** covering data model, daily-note syntax, auto-scheduling, automatic timing & Pomodoro, Day/6D/Long-Range Overview analytics, and external integrations.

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
| [03 · Spiral Dial, Scheduling & Capacity](03-Spiral-and-Scheduling.en) | Spiral track layers, auto-scheduling queue (split-chunk / whole-task / parallel / event order barrier), capacity & dual budgets, 4-state outer labels, schedule presets, 6s playback & embedded spirals |
| [04 · Execution, Timing & Pomodoro](04-Execution-Timing-and-Pomodoro.en) | Sidebar quick actions, task pinning (v2.7.11+), cascading right-click submenus & blank-slot creation (v2.7.12+), `DOING` auto-timing & `- ⏱` writeback, concurrency/idle guards, Pomodoro & untimed backfill |
| [05 · Day Review, 6D Analytics & Overview](05-Review-and-Calibration.en) | Day review states, 30-day category calibration, 6-dimensional Spiral Review dashboard (Day/Week/Month), and v2.8.0 Long-Range Overview multi-day workspace |
| [06 · Agent Deck, Calendars & Widgets](06-Integrations-and-Agent-Deck.en) | Agent Deck integration, standalone 5-agent fallback, read-only macOS & Google Calendar (with OAuth setup), gaming time tracking, macOS widgets, Telegram Companion & cross-platform matrix |
| [07 · Settings, Commands & FAQ](07-Settings-Commands-and-FAQ.en) | 6-tab settings reference, Command Palette directory, live status modal, and troubleshooting FAQ |

---

## Links

- **Repository**: [MatsuriMW/nautilus-spiral](https://github.com/MatsuriMW/nautilus-spiral)
- **Releases**: [GitHub Releases](https://github.com/MatsuriMW/nautilus-spiral/releases/latest)
- **Bug Reports**: [GitHub Issues](https://github.com/MatsuriMW/nautilus-spiral/issues)
- **Roadmap**: [Roadmap](https://matsuri.site/portfolio/journal-workflow/#wishlist)
- **Discord Community**: [Join Discord](https://discord.gg/hVPpAnChv7)
