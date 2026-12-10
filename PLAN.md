# To-Do App: Plan

## Goal
Track tasks, their status and priority. Nothing else.

## Approach
One `index.html` file (HTML + CSS + vanilla JavaScript). Data saved in the browser's `localStorage`. No install, no server, works offline.

## What it tracks
Each item has:
- **Task**: free text
- **Status**: `To do` / `In progress` / `Done`
- **Priority**: `Low` / `Mid` / `High` (default Mid)
- **Completed at**: date/time stamp, set automatically when status becomes Done

## Layout
Two sections:
- **Active**: tasks that are To do or In progress, sorted High, Mid, Low (newest first within a priority)
- **Completed**: tasks that are Done, newest completion first, each showing its completion date/time

Completed tasks are never removed automatically. Setting a task back to To do / In progress moves it to Active and clears its timestamp.

## Features
- Add a task with a priority (starts as `To do`)
- Change status and priority from dropdowns on each row
- Edit task text (double-click)
- Delete a task
- Auto-save to localStorage

## Planned date, comment, Delayed
- **Planned at**: optional date/time, set when adding or edited on the row (not shown once Done, except as a small note)
- **Comment**: optional free text, editable on every row
- **Delayed**: not a stored status. A task shows a "Delayed" badge and red tint when it is not Done and its planned time has passed. Clears when the time is moved forward or the task is Done.

## Sorting, filters, archive, notifications
- **Active sort**: priority, then planned time (earliest first, so delayed tasks lead), then undated newest first
- **Filters**: text search (task + comment), priority, "Delayed only"; apply to all lists. Header shows how many Active tasks are delayed
- **Archived**: a Done task moves here 24h after completion (derived from `completedAt`, nothing extra stored). Setting it back to To do / In progress returns it to Active
- **Notifications**: opt-in via button; fires 15 min before the planned time and when a task becomes delayed. Only works while the page is open. Tracked per task with `notifiedSoon` / `notifiedLate`

## History
A collapsible **History** section lists every task ever added (newest first) with when it was added, planned time, comment and current state (To do / In progress / Delayed / Completed / Archived / Deleted + time). It is an append-only log under a separate localStorage key `todo.history.v1`, so deleting a task never removes its record. Tasks that existed before history was added are backfilled, with the added time recovered from the task id.

## Look and user control
- Colors come from CSS variables (light and dark sets), so the whole theme changes in one place.
- **Settings** panel (top right), saved under `todo.settings.v1`: theme (Auto by time of day / Light / Dark), dark-mode hours, accent color (5), text size, compact rows, archive period (Never / 1 / 3 / 7 days), reminder lead time (Off / 5 / 15 / 30 / 60 min), reset to defaults.
- The top-right mode pill cycles Auto → Light → Dark and saves the choice.
- Each task has a tick box to complete it, an edit button, and delete with a 7-second **Undo**.

## Not included
Recurring dates, background/push notifications, tags, drag-to-reorder, sync across devices, export/import.

## Data model
```json
{ "id": "string", "text": "string", "status": "todo | doing | done",
  "priority": "low | mid | high", "completedAt": 1700000000000,
  "plannedAt": 1700000000000, "comment": "string" }
```
`completedAt` is `null` unless status is `done`. `plannedAt` is `null` when unset, `comment` is `""` when empty; older tasks load with those defaults. Stored as a JSON array under one localStorage key. Older saved tasks without a priority load as Mid.

## Limitation
localStorage is per browser, per device.
