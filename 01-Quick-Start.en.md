# Install & Quick Start

[简体中文](01-Quick-Start) · **English**

This page covers installation methods, first-run initialization, daily-note path detection, missing-note handling policies, basic note syntax, and experience presets.

---

## 1. Installation

Install via any of the following options:

- **Obsidian Community Plugins**: Open **Settings → Community plugins → Browse**, search for **Nautilus Spiral**, install, and enable.
- **BRAT**: Add the repository `MatsuriMW/nautilus-spiral` in BRAT.
- **Manual**: Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/MatsuriMW/nautilus-spiral/releases/latest), place them in `<vault>/.obsidian/plugins/nautilus-spiral/`, and enable the plugin in Settings.

---

## 2. First-Run Initialization

1. **Left sidebar placement**: On first activation, Nautilus Spiral opens and expands in the left sidebar. If you drag it to the right sidebar or a split pane afterward, your layout preference is preserved.
2. **Bilingual guide & example note**: On first install or feature upgrade, the plugin creates and opens `Nautilus Spiral/螺旋日程示例 - Nautilus Spiral Guide.md`. Stored outside your daily notes folder with example schedules wrapped inside code blocks, it never pollutes real statistics or widget counts. Reopen it anytime via **Open Nautilus Spiral guide & example note**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/guide-example-note.png" width="760" alt="Built-in bilingual example and guide note showing copyable syntax, priority badges, and embedded spiral block" />
</p>
<p align="center"><sub>Built-in bilingual guide &amp; example note with copyable schedule snippets and quick-reference table</sub></p>

3. **Automatic daily-note detection**: With **Auto-detect today's note** enabled (default), the plugin resolves your daily notes folder and date format in order:
   - Obsidian core **Daily Notes** plugin configuration;
   - **Periodic Notes** daily settings if Daily Notes is disabled;
   - Vault scan inferring the folder and format from date-named notes and recent activity;
   - Fallback to vault root + `YYYY-MM-DD`.

---

## 3. Missing Daily Note Policy

When opening the spiral or switching back to Today before today's daily note exists, a one-time setup prompt appears (shared with Agent Deck via `journalPolicy` so you are never prompted twice):

- **Auto-create**: Choose Obsidian's core Daily Notes template, a specific vault template file, custom template text, or default properties. Expands `{{date}}`, `{{date:YYYY-MM-DD}}`, `{{time}}`, and `{{title}}`.
- **Manual create**: Waits silently for you (or plugins such as Templater) to create today's file without overwriting your template. Clicking **Open today's note** or writing a review triggers creation later if needed.

---

## 4. Basic Daily Note Example

Write standard Markdown bullet items in today's daily note and the spiral updates live:

```markdown
- 14:00-15:00 Team sync
- TODO [#A] Draft proposal 45m
- TODO Reply to emails 15m
- DOING Organize spec notes 30m
```

| Syntax | Rendering in Nautilus Spiral |
|---|---|
| `14:00-15:00 Team sync` | Warm amber fixed event pinned at 14:00–15:00 |
| `TODO [#A] Draft proposal 45m` | Green mainline task scheduled right after `DOING` and before regular to-dos |
| `TODO Reply to emails 15m` | Blue open to-do placed into the next available gap |
| `DOING Organize spec notes 30m` | Active task drawn from "now" with subtle pulse animation |

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/whats-new-full-panel.png" width="420" alt="Live Nautilus Spiral sidebar rendering" />
</p>
<p align="center"><sub>Live sidebar: header toggles, capacity bar, Pomodoro presets, outer labels, and Up Next list</sub></p>

---

## 5. Experience Presets: Light vs Full Execution

Two quick presets appear at the top of **Settings → Display & appearance** (changing any individual toggle afterward detaches the preset without locking your settings):

- **Estimate-first (light)**: Focuses purely on capacity calculation and schedule visualization. Hides the top Pomodoro bar and daily review by default, and skips the mainline goal prompt.
- **Full execution & review**: Enables the Pomodoro bar, mainline goal prompt, Day review, 30-day calibration, and `- ⏱` actual-time writeback.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/settings-tabs.png" width="680" alt="Display & appearance settings tab with experience preset buttons" />
</p>
<p align="center"><sub>Top of Display &amp; appearance settings with experience presets and toggle controls</sub></p>

---

- Next: [02 · Daily Note Syntax & Priorities](02-Daily-Note-Syntax.en) · [Back to Home](Home.en)
