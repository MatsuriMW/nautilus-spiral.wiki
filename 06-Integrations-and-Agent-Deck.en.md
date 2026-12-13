# Agent Deck, Calendars, Gaming & Widgets

[简体中文](06-Integrations-and-Agent-Deck) · **English**

This page explains how Nautilus Spiral integrates with Agent Deck, standalone local AI session logs, read-only calendars, desktop gaming trackers, macOS WidgetKit widgets, Telegram Companion, and Discord webhooks, along with the cross-platform capability matrix.

---

## 1. Pairing with Agent Deck

On its own, Nautilus Spiral is a complete daily planner and Pomodoro timer. Alongside **[Agent Deck](https://github.com/MatsuriMW/obsidian-agent-deck)**, the two plugins split responsibilities cleanly:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MatsuriMW/nautilus-spiral/images/spiral-agent-outline.png" width="820" alt="Nautilus Spiral sidebar alongside a daily note outline with live Agent Deck statuses, rounds, and token totals" />
</p>
<p align="center"><sub>Nautilus Spiral inner-ring AI activity paired with Agent Deck's live daily-note status tracking</sub></p>

- **Read vs write separation**: Agent Deck owns writing and updating AI session items in your daily note (auto-creation, status updates, `🔗` session links, `💬` round summaries, `<!-- ad-clock:... -->` spans, and cross-day continuation markers). Nautilus Spiral reads those entries to render inner rings, sync status colors, summarize collaboration totals, and power 6D diagnostics.
- **Shared single data source**: When coexisting, Nautilus Spiral consumes Agent Deck's unified 21+ agent store, skips its own disk log scan, and hides duplicate bottom 7-day bars and `🤖N` badges.
- **Shared day cutoff & missing-note policy**: Updating **Day start cutoff** or `journalPolicy` in Nautilus Spiral propagates immediately to Agent Deck.
- **Independent `⏱` logs**: Manual Pomodoro/work `- ⏱` bullets and Agent Deck `- ⏱ ... <!-- ad-clock:... -->` bullets coexist under the same task without overwriting each other and merge cleanly in timelines and reviews.
- **Cross-day continuation tracking (v2.11.2+)**: When Agent Deck logs a cross-day continuation reference (`📎 [[...#^block-id]] <!-- ad-cont:... -->`) in today's daily note, Nautilus Spiral joins it by origin block ID into a dedicated **Continued sessions** group showing today's worked intervals, live round, and activity status—without rescheduling it as an open human to-do or counting it toward human capacity—while normalizing cross-day clocks cleanly across Overview and Review.

### Standalone Fallback (Without Agent Deck)
When Agent Deck is absent, desktop builds automatically scan local session logs from 5 AI clients for inner-ring rendering and 7-day bars:
- **Claude** (`~/.claude/projects`)
- **Codex** (`~/.codex/sessions`, covering Desktop, CLI, and archived sessions)
- **WorkBuddy** (`~/.workbuddy/projects`)
- **DeepSeek Harness** (`~/.dsh/sessions` + local port usage endpoint)
- **Antigravity** (`~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`)

> Your primary Agent tracks full history; additional checked Agents scan today's active sessions to minimize disk I/O.

---

## 2. Read-Only Calendar Sync (macOS Calendar, Google Calendar & iCal Subscriptions)

All three calendar channels are **strictly read-only**—they never modify external calendars or hardcode events into your notes, and automatically deduplicate overlapping items. Both **Google Calendar OAuth** and **iCal subscriptions** require **Obsidian 1.11.5 or later** for encrypted `secretStorage` (legacy plaintext entries are migrated to the system keychain and removed automatically):

- **macOS Calendar**: Enable **Read macOS Calendar** in **Calendar & reminders**. Requires Xcode Command Line Tools (`xcode-select --install`) and granting Obsidian calendar access on first prompt. Displays all calendars visible in Apple Calendar (iCloud, Exchange, subscribed, etc.) and clicks through to the Calendar app.
- **Google Calendar (OAuth client)**: Uses your own Google Cloud Desktop OAuth client (never embeds a shared plugin secret). One-time setup:
  1. Create a project in [Google Cloud Console](https://console.cloud.google.com/).
  2. In **APIs & Services → Library**, search for and enable **Google Calendar API**.
  3. Under **OAuth consent screen**, choose **External**, fill in app name/email, and add your own Google account under **Test users** (note: apps left in *Testing* expire tokens every 7 days; publish the app if you want long-lived tokens).
  4. Under **Credentials → Create Credentials → OAuth client ID**, choose **Desktop app** to obtain your Client ID and Client Secret.
  5. In Nautilus Spiral's **Calendar & reminders** tab, enable **Read Google Calendar**, paste the ID and Secret, and click **Connect**. Credentials and tokens are stored in system keychain (`secretStorage`), never inside `data.json`.
- **iCal Subscriptions (Google secret address, v2.10.0+)**: If you prefer not to set up a Google Cloud OAuth client, open a calendar's **Settings and sharing → Integrate calendar** in Google Calendar, copy the **Secret address in iCal format**, and paste up to **10** `https://` (or `webcal://`) URLs one per line under **Calendar & reminders → Read iCal subscriptions**. Includes a 10-minute cache, multi-day splitting, and common `RRULE` recurrence expansion (with a count notice for unsupported rules); URLs act like calendar passwords, stay encrypted in system keychain, and are never echoed back in the UI or error messages.
- **Filtering & deduplication**: Exclude specific calendars via **Ignore these calendars** pills; all-day events stay listed under Fixed events without occupying spiral arcs; events already written in your note with the same title and span are deduplicated.

---

## 3. Gaming Time Tracking (Off by Default)

Enable under **Settings → Agents & activity → Track gaming time** (macOS & Windows desktop):

- **Zero-polling Steam watcher**: Watches Steam's `gameprocess_log.txt` (resolving titles via `libraryfolders.vdf` and `appmanifest_*.acf`) with zero idle process polling.
- **Optional non-Steam fallback**: Expand below to enable non-Steam process matching by executable keywords and optional foreground-app filtering.
- **Idempotent note writeback & dedup**: Appends completed sessions meeting the minimum threshold (default `5m`) to today's or yesterday's existing note (`- DONE HH:MM-HH:MM 🎮 Game Title`), displayed on the innermost spiral ring and excluded from personal estimation calibration.

---

## 4. 🗓 macOS Desktop Widgets

The repository's `widgets/` folder includes native macOS WidgetKit source (`NautilusWidgets.app`):

- Ships **Mainline**, **Doing**, **All To-dos**, and **Schedule Gantt** widgets supporting two-way completion sync back to Obsidian;
- Only exports `widgets.json` and appends visually hidden `^nw-xxxxxx` block IDs when installed and mounted widgets are detected.

---

## 5. 📱 Telegram Companion & Discord Webhook

- **Telegram Companion**: Pair with [Telegram Companion](https://github.com/MatsuriMW/telegram-companion) to request today's spiral image (`?` / `/now`), log wake/sleep boundaries, or complete and add tasks from mobile.
- **Discord Webhook reminders**: Add a channel Webhook URL (stored in system keychain) under **Calendar & reminders → Advanced reminder options** to push idle auto-pause alerts and mainline nudges to Discord.

---

## 6. Cross-Platform Capability Matrix

| Capability | macOS Desktop | Windows Desktop | Obsidian Mobile |
|---|---|---|---|
| Spiral dial, scheduling, timing, reviews, Pomodoro | ✅ Full | ✅ Full (preserves `\r\n`) | ✅ Full |
| Local AI scan (5 clients) & terminal resume | ✅ Terminal | ✅ Windows Terminal / cmd | ⚠️ Read note / copy command only |
| Steam / process gaming tracker | ✅ Full | ✅ Full | ❌ Gracefully disabled |
| macOS Calendar (EventKit) | ✅ Supported | ❌ — | ❌ — |
| Google Calendar (read-only OAuth) | ✅ Supported (Obsidian ≥ 1.11.5) | ✅ Supported (Obsidian ≥ 1.11.5) | ❌ Authorize on desktop |
| iCal subscriptions (secret HTTPS feeds) | ✅ Supported (Obsidian ≥ 1.11.5) | ✅ Supported (Obsidian ≥ 1.11.5) | ⚠️ Requires Obsidian ≥ 1.11.5 encrypted storage |
| Sound cues | ✅ WebAudio + `afplay` | ✅ WebAudio + `SoundPlayer` | ✅ WebAudio |
| macOS Desktop Widgets | ✅ Supported | ❌ — | ❌ — |

---

- Previous: [05 · Day Review, 6D Analytics & Overview](05-Review-and-Calibration.en) · Next: [07 · Settings, Commands & FAQ](07-Settings-Commands-and-FAQ.en)
