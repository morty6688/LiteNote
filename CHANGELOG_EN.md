# Windows maintenance changelog

[README](README_EN.md) · [简体中文](CHANGELOG.md)

Changes are grouped by release of `codex/local-main`. Upstream status was checked on 2027-01-01. Merged means included in upstream `main` and does not imply an upstream release.

## [v1.6.9](https://github.com/morty6688/LiteNote/releases/tag/v1.6.9) · 2027-01-01

- About LiteNote identifies the maintainer and links to the maintenance branch and upstream project.

[Full Changelog](https://github.com/morty6688/LiteNote/compare/v1.6.8...v1.6.9)

## [v1.6.8](https://github.com/morty6688/LiteNote/releases/tag/v1.6.8) · 2027-01-01

- Dragging now shows blue edge and center guides in real time. Each axis snaps independently within 5 logical pixels. Lists keep their size.
- Pink labels show adjacent gaps within 128 logical pixels. Drag a list between two others to compare both gaps and snap gently near equal spacing. Hold Alt to move freely. [#29](https://github.com/SeaZhusp/LiteNote/issues/29)

Upstream PR [#45](https://github.com/SeaZhusp/LiteNote/pull/45) · [Full Changelog](https://github.com/morty6688/LiteNote/compare/v1.6.7...v1.6.8)

## [v1.6.7](https://github.com/morty6688/LiteNote/releases/tag/v1.6.7) · 2027-01-01

- On Windows, drag a list edge to align it with the corresponding edge of a nearby list. A guide spans both windows. Dragging the title bar only changes position. [#29](https://github.com/SeaZhusp/LiteNote/issues/29)

Upstream PR [#45](https://github.com/SeaZhusp/LiteNote/pull/45) · [Full Changelog](https://github.com/morty6688/LiteNote/compare/v1.6.6...v1.6.7)

## [v1.6.6](https://github.com/morty6688/LiteNote/releases/tag/v1.6.6) · 2027-01-01

- Choose a progress color or follow task priorities, adjust fill opacity, preview changes and restore defaults. The default is blue with 16% fill opacity.
- Task actions take no space until hover or keyboard navigation. Adjust progress from the context menu and see it on the row in both views. [#34](https://github.com/SeaZhusp/LiteNote/issues/34)
- Synced upstream [#43](https://github.com/SeaZhusp/LiteNote/pull/43). Text exports use the last update time to display and sort completed tasks without a recorded completion time.

Upstream PR [#44](https://github.com/SeaZhusp/LiteNote/pull/44) · [Full Changelog](https://github.com/morty6688/LiteNote/compare/v1.6.5...v1.6.6)

## [v1.6.5](https://github.com/morty6688/LiteNote/releases/tag/v1.6.5) · 2026-12-21

- The weekly grouping switch explains how completed tasks are sorted by week or by day. The priority sorting switch explains how to reorder active tasks. [#41](https://github.com/SeaZhusp/LiteNote/pull/41)
- Fixed a possible hang when reopening a hidden list from the top menu after restarting LiteNote. Both the top menu and tray now try to place the restored title bar clear of other lists.
- The tray Quit command now requests shutdown directly without waiting for queued window operations.
- List edits, reminders, pinning and focus mode now access the database in the background. Other windows and the tray remain responsive while a write waits for a lock. Wallpaper file operations and encoding also run in the background.
- Each list handles its own visibility requests with a 15-second wait limit. LiteNote combines repeated tray refreshes and saves window positions and sizes on normal exit.
- The two sorting hints now use the same settings text color in dark and glass themes.

Merged upstream · 2026-12-31 · [#42](https://github.com/SeaZhusp/LiteNote/pull/42) · [Full Changelog](https://github.com/morty6688/LiteNote/compare/v1.6.4...v1.6.5)

## [v1.6.4](https://github.com/morty6688/LiteNote/releases/tag/v1.6.4) · 2026-12-20

- Group completed tasks by week is enabled by default. Weeks run Monday through Sunday, newest first. With priority sorting on, each week is sorted by priority, then by most recent completion. With it off, completion time alone determines the order within each week.

Merged · 2026-12-21 · [#41](https://github.com/SeaZhusp/LiteNote/pull/41)

## [v1.6.3](https://github.com/morty6688/LiteNote/releases/tag/v1.6.3) · 2026-12-20

- Priority sorting now applies to completed tasks. Each group shows the most recent day first, then higher priority within each day, then later completion times. Turn it off to sort by completion time alone.

Merged · 2026-12-21 · [#41](https://github.com/SeaZhusp/LiteNote/pull/41)

## [v1.6.2](https://github.com/morty6688/LiteNote/releases/tag/v1.6.2) · 2026-12-12

| Change | Upstream PR | Status |
| --- | --- | --- |
| Clicking the desktop or switching windows clears the task selection and closes the Note & Progress panel, regardless of how it was opened. | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | Merged · 2026-12-21 |
| List, settings and snooze menus close when their window loses focus. This includes list selectors in move and delete dialogs. Dialogs and reminders stay open. | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | Merged · 2026-12-21 |
| When the window loses focus, the list menu closes after a successful rename or creation, or if the new name is blank. Failed saves retain the draft and error message. | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | Merged · 2026-12-21 |

[Full changelog](https://github.com/morty6688/LiteNote/compare/v1.6.1...v1.6.2)

## [v1.6.1](https://github.com/morty6688/LiteNote/releases/tag/v1.6.1) · 2026-12-11

First Windows maintenance release, compared with upstream v1.6.0.

| Change | Upstream PR | Status |
| --- | --- | --- |
| Drag active or completed tasks from a Full mode window to another list window. | [#36](https://github.com/SeaZhusp/LiteNote/pull/36) | Merged · 2026-12-21 |
| Focus mode and Always on top shortcuts apply only to the focused list window. Clearing the pin shortcut no longer triggers printing. | [#38](https://github.com/SeaZhusp/LiteNote/pull/38) | Merged · 2026-12-21 |
| Adjust ring width and choose preset or custom colors for all four priorities in Settings → General. WebDAV syncs changes and resets. | [#39](https://github.com/SeaZhusp/LiteNote/pull/39) | Merged · 2026-12-21 |
| Settings tabs stay in place. Short windows allow scrolling to the bottom, and dropdowns adapt to available space. | [#39](https://github.com/SeaZhusp/LiteNote/pull/39) | Merged · 2026-12-21 |
| The task context menu closes when its window loses focus. | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | Merged · 2026-12-21 |
| Sort by priority automatically or reorder tasks with the same priority and pin status by dragging. | [#28](https://github.com/SeaZhusp/LiteNote/pull/28) | Merged · 2026-12-07 |
| Restore list positions across monitors and retain manually adjusted window sizes after restarting or leaving Focus mode. | [#30](https://github.com/SeaZhusp/LiteNote/pull/30) | Merged · 2026-12-07 |
| WebDAV merges tasks, lists and deletions using per-device snapshots, including list visibility on compatible Android clients. Saving changes or returning to LiteNote triggers a sync attempt. | [#32](https://github.com/SeaZhusp/LiteNote/pull/32) | Merged · 2026-12-07 |
| New tasks save on Enter or focus loss. Empty drafts are discarded, and choosing an IME candidate keeps the editor open. | [#32](https://github.com/SeaZhusp/LiteNote/pull/32) | Merged · 2026-12-07 |
| The list menu scrolls in short windows and keeps New list visible. | [#33](https://github.com/SeaZhusp/LiteNote/pull/33) | Merged · 2026-12-07 |

The multi-monitor fix first merged in [#21](https://github.com/SeaZhusp/LiteNote/pull/21) was reverted in [#22](https://github.com/SeaZhusp/LiteNote/pull/22). [#30](https://github.com/SeaZhusp/LiteNote/pull/30) restored and extended it.

[Full changelog](https://github.com/SeaZhusp/LiteNote/compare/v1.6.0...morty6688:v1.6.1)

## Upstream baseline · [v1.6.0](https://github.com/SeaZhusp/LiteNote/releases/tag/v1.6.0) · 2026-12-01

| Change | Upstream PR | Status |
| --- | --- | --- |
| Open multiple named lists at once and create, show or delete lists from the system tray. | [#26](https://github.com/SeaZhusp/LiteNote/pull/26) | Merged · 2026-11-30 |
