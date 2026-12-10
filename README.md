# To-Do

A single-file to-do app. All HTML, CSS and JavaScript live in `index.html`. There is no build step, install or server: open the file in a browser and it works, offline. Data is saved in your browser's `localStorage`.

## Features

- **Tasks** with a priority (Low / Mid / High), a status (To do / In progress / Done), an optional **planned date/time** and an optional **comment**
- **Delayed** flag: a task that is not done and whose planned time has passed gets a red badge. The header shows how many are delayed
- **Sections**: Active (sorted by priority, then planned time), Completed, **Archived** (completed tasks move there automatically after a set time) and a permanent **History** of every task ever added, including deleted ones
- **Search and filters**: text (task and comment), priority, "Delayed only"
- **Reminders**: opt-in browser notifications shortly before a task is due and when it becomes delayed (only while the page is open)
- **Undo** for deletes, a tick box to complete tasks, and inline editing
- **Settings**: light / dark / auto theme (by time of day), dark-mode hours, accent color, text size, compact rows, archive period and reminder lead time

## Run it

Open `index.html` in any modern browser. Or serve the folder with any static server.

## Data

Everything is stored locally in your browser (per browser, per device) under these `localStorage` keys:

| Key | Holds |
| --- | --- |
| `todo.tasks.v1` | the task list |
| `todo.history.v1` | append-only record of every task added |
| `todo.settings.v1` | your preferences |

Clearing site data for the page erases them. There is no sync, export or import.

## Project files

- `index.html`: the whole app
- `PLAN.md`: the spec, including what is deliberately out of scope
- `CLAUDE.md`: notes for working on the code with Claude Code
- `PLAN_v1.docx`: an older version of the plan
