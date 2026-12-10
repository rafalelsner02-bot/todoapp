# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file to-do app: all HTML, CSS and vanilla JavaScript live in `index.html`. There is no build step, package manager, linter or test suite. To run it, open `index.html` in a browser. `PLAN.md` is the spec (`PLAN_v1.docx` is an older version of it). Check it before adding features, because it lists what is deliberately out of scope (due dates, tags, drag-to-reorder, sync, export/import).

## Architecture

- **State**: one in-memory `tasks` array, persisted as JSON under the localStorage key `todo.tasks.v1`. Every mutation (`addTask`, `setStatus`, `setPriority`, `setText`, `remove`) calls `save()` and then `render()`.
- **Rendering**: `render()` rebuilds both lists from scratch with DOM APIs (`textContent`, never `innerHTML`). It splits tasks into Active (status is not `done`) and Completed (status is `done`).
  - Active is sorted by priority rank (high, mid, low). Within a priority it keeps array order, and `addTask` uses `unshift`, so newest comes first.
  - Completed is sorted by `completedAt`, newest first.
- **Task shape**: `{ id, text, status: todo|doing|done, priority: low|mid|high, completedAt: ms|null }`.
  - `completedAt` is set only when status changes to `done`, and cleared on any other status.
  - `load()` validates stored data: it drops malformed entries, defaults a missing or invalid priority to `mid`, and nulls `completedAt` unless the task is done.
- **Inline edit**: `editingId` marks the one row shown as an input. Enter or blur saves, and Escape cancels. A `finished` flag stops blur from saving a second time after Enter or Escape.
- **Settings**: user preferences live in a `settings` object (defaults in `DEFAULTS`), persisted under `todo.settings.v1` and applied by `applySettings()`. Colors are CSS variables on `:root` / `body.dark` / `body[data-accent]`; archive period and reminder lead time read from `settings`.
- **Adding statuses or priorities**: update the `STATUSES` or `PRIORITIES` arrays, the `RANK` map, the `li[data-priority=...]` CSS rules and the add-form `<select>`. If you change the stored data shape, bump the localStorage key version.
