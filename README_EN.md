<!-- markdownlint-disable -->

<div align="center">

<img src="./src-tauri/icons/icon.png" width="120" alt="LiteNote Icon">

# LiteNote

Lightweight, customizable local to-do desktop widget<br>
Built with Tauri 2 + React

[Issues](https://github.com/SeaZhusp/LiteNote/issues) · [Upstream releases](https://github.com/SeaZhusp/LiteNote/releases) · [简体中文](README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![React 19](https://img.shields.io/badge/React-19-blue?logo=react)
![Tauri v2](https://img.shields.io/badge/Tauri-v2-%2324C8D8?logo=tauri)
![Rust Edition 2021](https://img.shields.io/badge/Rust-2021-%23000000?logo=rust)

</div>

---

## The `codex/local-main` branch

[`codex/local-main`](https://github.com/morty6688/LiteNote/tree/codex/local-main) is the maintenance branch of `morty6688/LiteNote`, based on [upstream `main`](https://github.com/SeaZhusp/LiteNote/tree/main).

Open **About LiteNote** to see who maintains this build and visit the maintenance branch or the upstream project.

[Version history and upstream merge status](CHANGELOG_EN.md)

## Why LiteNote

Most to-do apps pile on features and grow heavy — not ideal for a sticky-on-desktop widget where you just want to jot something down. LiteNote keeps it simple and local.

- Your tasks live in a local SQLite database by default — no sign-in, no cloud dependency
- A borderless transparent panel that stays on your desktop and toggles with one hotkey
- System tray resident with multiple named lists and restored window positions
- Optional WebDAV sync when you need it; fully offline when you don't

## Features

### Task management

- **Local to-dos** — SQLite storage with create, edit, complete, delete and clear-completed; destructive actions ask for confirmation
- **Priority & pinning** — Four importance levels (Normal / Attention / Important / Urgent, with Normal having no accent color), plus pinning for key tasks
- **Due dates & recurrence** — Quick due dates like Today, Tomorrow and This weekend; daily, weekly (multiple weekdays) and monthly (multiple dates) repeats with a custom time; recurring tasks auto-advance to the next cycle
- **Reminders** — Lead time from 1 to 1440 minutes (15 by default); choose a non-intrusive top-right popup or a system notification. The popup offers "Got it" and snooze presets of 5 / 10 / 15 / 30 minutes plus a custom value
- **Notes and deletion** — Hover over a task to reveal both buttons. Task text uses the full available width when the buttons are hidden.
- **Progress** — Use the slider at the top of the context menu or in the notes panel to set progress in 5% steps. Both normal and focus modes show a fill and underline. In Settings → General → Progress bar, choose a custom color or use priority colors and adjust fill opacity from 0 to 100%.

### Views & efficiency

- Group completed tasks by week is enabled by default. Weeks run Monday through Sunday, newest first. With priority sorting on, each week is sorted by priority, then by most recent completion. With it off, completion time alone determines the order within each week. Turn weekly grouping off in Settings → General to restore Today, last 3 days, last 7 days, last 30 days and older.
- The weekly grouping switch explains how completed tasks are sorted by week or by day. The priority sorting switch explains how to reorder active tasks.
- **Week calendar** — A Monday–Sunday bar with week navigation and click-to-filter. Red dots mark due tasks; orange dots mark overdue ones
- **Drag & drop** — Reorder tasks, or drag a task onto a calendar day to set its due date (recurring tasks cannot be dropped onto the calendar)
- **Copy & move** — Copy a task to a specific date or move it to another list from the context menu. On Windows, drag an active or completed task from a Full mode window and release it over the highlighted list window. Press `Esc` or release outside the list windows to cancel.
- **Window snapping on Windows** — When two lists are within 128 logical pixels, drag an edge within 16 logical pixels of the corresponding edge of the other list. The edges align on screen even if the windows have different sizes. A guide spans both windows until you release or drag away. Corners snap on each axis independently. Focus mode skips resize snapping. Dragging the title bar keeps the original size. Within 5 logical pixels, blue guides align edges or centers independently on each axis. Pink labels show nearby gaps up to 128 logical pixels throughout the drag. Drag a list between two others to see both gaps. The list snaps lightly when the gaps are nearly equal. Labels disappear on release. Hold Alt for free movement.
- **Focus mode** — A minimal floating window showing only active tasks, with automatic height adjustment; switch back to full mode anytime

### Lists & windows

- **Multiple desktop lists** — Click the list name at the top left to open a dropdown: switch lists, rename inline, or delete. Deleting an empty list only needs confirmation; deleting a list with tasks asks for a destination list. The tray's **Manage lists** menu can also create, show and delete lists. When you restore a hidden list from either menu, LiteNote looks for a nearby position if another list covers its title.
- **Window restore** — LiteNote remembers visibility for each list and saves window positions and sizes on normal exit. On restart, it restores visible lists and moves off-screen windows back into view.
- **System tray** — Single or double click the tray icon to show windows. The tray menu offers show windows, list management, Focus / Full mode, always-on-top and quit. On macOS, reopening the app also restores windows
- **Desktop widget experience** — Borderless transparent panel with frosted glass, adjustable opacity, always-on-top, window lock to prevent accidental dragging, and hide-to-tray on close
- **Clock & lunar date** — Large clock with lunar date, date and weekday; collapsed by default, enabled in Settings

### Data & sync

- **WebDAV sync** — Built-in Jianguoyun preset. Sync runs automatically every five minutes when enabled and can also be started manually. Both merge lists, tasks and deletions. Each device publishes its own snapshot. See [Set up WebDAV sync](#set-up-webdav-sync) for backup import and Android configuration.
- **Export** — Export the current list to a txt file, split into pending and completed sections

### Personalization

- **Themes & appearance** — Glass, Dark and Light themes; custom background image and panel opacity from 15% to 100%
- **Shortcuts** — Rebind or clear shortcuts for showing/hiding windows, Focus mode, and always on top. On Windows, only showing/hiding windows works globally
- **Inline settings** — General, Shortcuts and Sync tabs live inside the main window; language (system / Simplified Chinese / English) and autostart are also configurable
- **Cross-platform** — Windows (NSIS installer + portable build) and macOS (`.app` / `.dmg`)

## Quick start

1. Click **Add** at the bottom to create a task; right-click a task for color, due date, recurrence, notes & progress, copy or move
2. Click the list name at the top left to switch, create, rename or delete lists
3. Click the tray icon to show windows; use the tray menu to switch modes and lists
4. Open Settings to adjust theme, background, opacity, reminders, language and hotkeys

Defaults: Glass theme, 88% panel opacity, popup reminders 15 minutes ahead, clock and week calendar collapsed, autostart enabled, and language following the system.

### Default hotkeys

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Show / hide window | `Ctrl+Shift+L` | `⌘+Shift+L` |
| Focus / Full mode | `Ctrl+Shift+F` | `⌘+Shift+F` |
| Always on top | `Ctrl+Shift+P` | `⌘+Shift+P` |

<p align="center">
  <img src="docs/images/main.png" width="32%" alt="Main window">&nbsp;
  <img src="docs/images/maoboli.png" width="32%" alt="Glass effect">&nbsp;
  <img src="docs/images/qianse.png" width="32%" alt="Light theme">&nbsp;
</p>

## Set up WebDAV sync

1. Open **Settings → Sync**, enable WebDAV sync, and enter the server URL, account, password, and remote file path. Jianguoyun users can select the built-in preset.
2. Use the same server URL, account, and remote file path on each device. To sync with Android, use a version that supports per-device snapshots. With the default path `/LiteNote/litenote.json`, LiteNote stores device snapshots in `/LiteNote/litenote.sync/`.
3. Click **Test connection**. When the test succeeds, click **Sync now** to merge local and remote data.

On the first sync after a Windows upgrade, LiteNote merges in any existing `.v2.json` backup for the configured path. **Restore pre-migration backup** replaces local lists and tasks with the pre-migration data. If only an older backup is available, restoring it replaces the tasks in the default list.

## Use cases

- A lightweight to-do list that lives on your desktop
- Quick capture while gaming, watching videos or working, or stay focused with Focus mode
- Periodic reminders (drink water, weekly meetings, monthly bills, etc.)
- Time-sensitive task reminders via popup or system notification
- Multi-device task sync through Jianguoyun (WebDAV)

## Installation

Download official installers from [upstream GitHub Releases](https://github.com/SeaZhusp/LiteNote/releases).

The Windows x64 maintenance release provides a standalone executable. [Maintenance releases](https://github.com/morty6688/LiteNote/releases)

GitHub Actions builds the Windows x64 executable on every push to `codex/local-main` and supports manual runs. Open a successful run, download `LiteNote-Windows-x64-<commit SHA>` from Artifacts, and extract it to run `LiteNote.exe`. [Windows workflow runs](https://github.com/morty6688/LiteNote/actions/workflows/windows.yml)

> **Windows users:** Some enterprise/LTSC editions of Windows 10 may lack WebView2 Runtime. The installer does not install it automatically; if the app fails to start, install [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) manually.

## Building from Source

### Prerequisites

- [Node.js](https://nodejs.org/) 20.19+ or 22.12+, and [pnpm](https://pnpm.io/)
- [Rust](https://www.rust-lang.org/tools/install) stable
- Tauri CLI 2 (invoked via `pnpm tauri`; no separate install needed)

**Windows additional:** Microsoft C++ Build Tools (MSVC) + Windows SDK

**macOS additional:** Xcode Command Line Tools

### Steps

```bash
git clone --branch codex/local-main https://github.com/morty6688/LiteNote.git
cd LiteNote

pnpm install

# Development (Tauri + hot reload)
pnpm tauri dev

# Frontend only (no Tauri APIs)
pnpm dev

# Build installers
pnpm tauri build
```

Build artifacts are written to `src-tauri/target/release/bundle/`.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=SeaZhusp/LiteNote&type=Date&legend=top-left)](https://star-history.com/#SeaZhusp/LiteNote&Date)

## Contributing

Issues and pull requests are welcome! Please submit via [GitHub Issues](https://github.com/SeaZhusp/LiteNote/issues).

## License

This project is licensed under the [MIT License](LICENSE).
