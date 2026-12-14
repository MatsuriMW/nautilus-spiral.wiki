# Settings, Commands & FAQ

[简体中文](07-Settings-Commands-and-FAQ) · **English**

Reference for all 6 settings tabs, Command Palette entries, the quick status modal, and frequently asked troubleshooting questions.

---

## 1. Six-Tab Settings Overview

Open **Settings → Nautilus Spiral** in Obsidian to browse all 6 tabs and their per-page jump pills:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/settings-tabs.png" width="680" alt="Six-tab Nautilus Spiral settings header, page jump pills, and experience presets" />
</p>
<p align="center"><sub>Six-tab settings navigation, section jump pills, and experience presets</sub></p>

| Tab | Configuration Scope |
|---|---|
| **1. Schedule & journal** | Schedule presets (Regular / Late sleeper / Night owl / Custom), default start/end hours, day start cutoff, auto-detect daily-note folder & format or manual override, missing-note policy (auto/manual template). |
| **2. Calendar & reminders** | macOS Calendar toggle, Google Calendar OAuth setup, **iCal subscriptions (up to 10 secret HTTPS feeds; Google / iCal both require Obsidian 1.11.5+ encrypted storage)**, excluded calendar pills, max concurrent `DOING` limit, idle auto-pause hours, mainline nudge times, system sound cues, and Discord Webhook (advanced). |
| **3. Display & appearance** | Top experience presets (**Estimate-first (light)** / **Full execution & review**), mainline toggles & goal prompt, top Pomodoro bar toggle, split-chunk scheduling & min chunk size, **Schedule top-level human tasks only**, event-order barrier, status bar, UI audio, unrecorded hatching, custom status palette, and important marker pills. |
| **4. Review & timing** | Write actual time spans back to note, Day review toggle, N-day estimate calibration & range, default Full Review period (Day/Week/Month), trend/rhythm/agent-card toggles, custom deviation reason chips, and AI review prompt template. |
| **5. Agents & activity** | Unified source card with deep link when paired with Agent Deck; standalone 5-agent toggles and primary Agent selector; gaming time tracking (Steam watcher, optional non-Steam process matching, note writeback). |
| **6. About** | Pinned **Version & support** card: current version, automatic GitHub Releases update check (once per day max), Wiki documentation link, GitHub repo, Issue tracker, Roadmap, and one-click **Copy redacted debug info**, plus feature overview and **Open guide & example note** button. |

---

## 2. Command Palette Reference

Nautilus Spiral binds **zero default global hotkeys**; bind any command in **Settings → Hotkeys** by searching `Nautilus Spiral`, or run **How's today going: doing, capacity, up next** for a quick status modal:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/quick-panel-modal.png" width="440" alt="How's today going quick status modal showing clock, capacity breakdown, active timers, and up next items" />
</p>
<p align="center"><sub>"How's today going" status modal: live clock, capacity budget, active timers, and upcoming tasks</sub></p>

| Command | Action |
|---|---|
| **Open Nautilus Spiral** | Open or focus the Nautilus Spiral sidebar view |
| **Toggle Focus Now view** | Switch between the full-day spiral and the 1h Focus Now timeline; exits single-task focus if active |
| **How's today going: doing, capacity, up next** | Pop up live status summary modal with active timer and capacity |
| **Estimate vs actual (review)** | Open the full Day / Week / Month 6-dimensional Spiral Review tab |
| **Open long-term history overview (dial / cycle spiral)** | Open the Long-Range Overview multi-day history workspace (Dial, Cycle, Streamgraph & Compare) |
| **Copy AI daily planning prompt for today (with time profile)** | Copy AI planning prompt with 30-day time-consumption profile and today's schedule/capacity |
| **Copy AI daily planning prompt for tomorrow (with time profile)** | Copy AI planning prompt with historical time profile and tomorrow's schedule/capacity |
| **Copy AI daily planner Skill (SKILL.md for local agents)** | Copy the `SKILL.md` specification for local coding/knowledge agents |
| **Start Pomodoro / Stop current Pomodoro** | Bind to active human `DOING` task or start/stop a standalone Pomodoro |
| **Start Pomodoro for task at cursor** | Mark the open human task under cursor `DOING` and start a Pomodoro |
| **Set today's start / end time** | Open today's actual wake/end override modal |
| **Open today's daily note** | Open (or create per policy) today's daily note using your day cutoff |
| **Insert spiral into daily note** | Insert a read-only ```` ```nautilus-spiral ``` ```` code block at cursor |
| **Agent sessions for what I'm doing** | List AI sessions linked to your active `DOING` task or running now |
| **Reload calendars (macOS Calendar / Google Calendar)** | Immediately reload macOS / Google / iCal calendar caches and history view |
| **Open Nautilus Spiral guide & example note** | Open or recreate the built-in bilingual example note |
| **Check for Nautilus Spiral updates** | Manually check GitHub Releases for a newer version |

---

## 3. Troubleshooting FAQ

### Q1: Why do some completed tasks show "Untimed" instead of `15m`?
When a task is marked `DONE` without a time range (e.g., `DONE 14:00-14:25`), prior `DOING` tracking, or a `- ⏱` child line, its real duration is unknown. Showing the default `15m` estimate would misreport it as actual time spent. Right-click the row in **Done** or **Day review** → **Log actual time…**: entering a duration (`25m`) writes `- ⏱ total 25m` without faking timestamps; entering a range (`14:00-14:25`) also plots it on today's spiral.

### Q2: Why do `🤖` AI-logged entries have no estimates and skip variance checks in Day review?
`🤖` entries represent automated background session outputs rather than human-estimated work; comparing them against a default `15m` would create noisy false variances. If you lead a human parent task with `🤖` subtasks underneath, the subtasks' `- ⏱` spans automatically roll up into the parent task's actual time.

### Q3: Why did `01:30-02:00` appear on yesterday's spiral instead of today's?
Check **Settings → Schedule & journal → Day start cutoff**. With a cutoff like `04:00` or `08:00`, times before the cutoff belong to the previous logical day. Set the cutoff to `00:00` for strict midnight switching.

### Q4: Why does the spiral follow `- ⏱` instead of a time range in the task title?
For non-rollover tasks, explicit `- ⏱` child spans take precedence over a coarse range in the title line so a task spanning hours on paper but worked for two short bursts renders accurately. Rollover tasks carrying `← YYYY-MM-DD` preserve the new day's title semantics.

### Q5: How do I submit a redacted bug report?
Open **Settings → Nautilus Spiral → About → Version & support**, click **Copy redacted debug info** (automatically strips vault paths, usernames, credentials, and private note content), and attach it with reproduction steps in [GitHub Issues](https://github.com/MatsuriMW/nautilus-spiral/issues).

---

- Previous: [06 · Agent Deck, Calendars & Widgets](06-Integrations-and-Agent-Deck.en) · [Back to Home](Home.en)
