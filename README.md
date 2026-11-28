# TaskManager-V2

A small, fast task manager and day planner that runs entirely in your browser. No accounts, no server, no build step — open `index.html` and start. Everything you enter is saved in the browser's `localStorage`, and you can export/import it as JSON at any time.

Two sections, switched from the header:

- **Tasks** — the to-do list: categories, priorities, due dates, overdue tracking.
- **Schedule** — time blocks for your day (e.g. *Homework 15:00–20:00*) with reminders before each switch.

## Running it

- **Just open it:** double-click `index.html` (works from the file system).
- **Or serve it** (useful on phones on the same network):
  ```sh
  python3 -m http.server 8000
  # then open http://localhost:8000
  ```

There are no dependencies and nothing to install.

## Tasks

**Tasks**
- Title, notes, category, priority and due date.
- **Repeating tasks**: daily, weekly (on the weekdays you pick), monthly or yearly, or every *N* of those. Ticking one off files a completed copy (so the *Completed* view and counter stay honest) and moves the task itself to its next date — never earlier than today, so an overdue repeat doesn't come straight back as overdue. The next date counts from the due date, or from the day you complete it (handy for "every 3 days" chores). Undo from the toast.
- A quick-add bar with inline syntax (`Pay rent #Home !high @tomorrow every month`) exists but is hidden for now — remove the two `hidden` attributes on it in `index.html` to bring it back.
- **Calendar is the main view** (the List / Calendar switch in the toolbar, or `C`): a **five-week** grid that starts with the current week (no past weeks; ‹ › move by five weeks) or a single week, with every task on its due date — overdue ones in red, completed ones struck through when *Show completed* is on — plus a dashed entry for tasks on a day's "To work on" list. Click a task to edit it, a day's empty space (or its +) to add a task due that day, and a day number or "+N more" to zoom into that week. The sidebar views don't apply in the calendar; category switches, the priority filter and search do. Repeating tasks show only their current date.
- Click the flag on a task to cycle its priority; click the title to edit.
- Complete / un-complete, delete with **Undo**. Completed tasks are **deleted automatically 30 days after completion** (`COMPLETED_KEEP_DAYS` in `js/app.js`) — export a JSON backup if you want a longer record.
- Search across titles, notes and category names.
- Sort by due date, priority, newest or title. Completed tasks always sink to the bottom.

**Categories**
- Create as many as you like, each with a colour.
- A **toggle switch per category** shows or hides its tasks, plus a *No category* toggle that only appears while some task has no category. *All* / *None* buttons flip every switch at once.
- When exactly one category is switched on, new tasks default to it.
- Deleting a category keeps its tasks and moves them to "No category".

**Importance**
- Four levels: Low, Normal, High, Urgent — shown as a coloured flag on every task.
- Filter the list by priority; sort by priority.

**Overdue tracking**
- An **overdue counter** in the header (red badge) and next to the *Overdue* view in the sidebar. The browser tab title shows the count too, e.g. `(3) Tasks`.
- Overdue tasks are marked with a red stripe and "N days overdue"; tasks due today get an amber stripe.
- The counter rolls over correctly at midnight, even if the tab stays open.

**Views**
- *All tasks*, *Today* (due today + overdue), *Upcoming*, *Overdue*, *Completed*.
- Optional "Show completed" toggle for the All / Today / Upcoming views.

## Schedule

**Time blocks**
- Each block has a title, start and end time, a colour and optional notes.
- A block belongs to **one day** (by default the day you are looking at). Blocks don't repeat; plan each day as it comes.
- Blocks are **deleted automatically 24 hours after they end** (`BLOCK_KEEP_HOURS` in `js/app.js`), so the schedule only ever holds what is current or ahead. The "To work on" entries of past days stay.
- On a wide screen the block editor opens as a **side drawer**, so the whole day stays visible while you fill it in, and the block you are editing is drawn on the timeline as a dashed preview that follows the times and colour you pick. On narrow screens it is a normal dialog.

**To work on (day plans)**
- Under each day's blocks is a **To work on** list: tasks you mean to get to that day without fixing a time. *Add a task* picks an open task or creates a new one. Tasks keep their own due date; the Tasks list shows a "today's plan" tag on them.
- Tick a planned task off there (or anywhere) and it is marked done for the day. *Not done* records that you didn't get to it; past days offer *Move to today*.
- **At the end of the day** — the *Day review at* time in the sidebar, 21:00 by default — the app asks "How did it go?" with a notification and a toast, and whenever you open the app with unreviewed days a review card appears in the Schedule. The review lists each planned task with *Done*, *Move to today* and *Not done*.
- Blocks on the same day can't overlap — you get a clear message naming the clash.
- Optionally give a block a **category** — the "Work on a task" list then only offers open tasks from that category (and picking a task first fills in its category). Switch **Schedule → Tasks** (the switch or `T`) while such a block is running and Tasks shows **only that category** — a banner says so, and *Show everything again* restores exactly the category switches you had before. Flipping any category switch yourself also ends the focus.
- Optionally **link a task** to a block ("work on …"). Linking never completes the task: it's only completed when you tick it off in Tasks. The *Now* card offers a "Mark done" shortcut and a link to open the task. From a task's editor, "Schedule time" creates a block for it.

**Day view**
- **Now card**: the current block with a progress bar and "ends in …", what's up next, and the linked task.
- ‹ › step a day at a time and *Today* brings you back.
- A 24-hour timeline bar with the blocks drawn to scale and a red "now" marker; click a segment to edit.
- The list of blocks for that day — the current one is highlighted, past ones dimmed.

**Reminders**
- Fire *X minutes before* each switch: before a block starts, before it ends, or "A → B" when one block runs straight into the next.
- **Each block has its own lead time.** The *Reminder* field in the block editor offers *Default*, *Off*, *at the switch*, or 5, 10, 15, 30 or 60 minutes before. The sidebar's *By default* setting is what blocks on *Default* use, so you can set 10 minutes once and give a single block 5. When one block runs straight into the next, the incoming block's lead decides when the "A → B" reminder fires. Blocks with their own lead show a bell with it in the list; muted blocks show "muted".
- Delivered as a **system notification** (after you allow them with *Enable notifications*), an **in-page toast**, and an optional **sound**. "Send a test reminder" checks everything is working.
- With sound on, the alarm **rings until you stop it** — click *Stop* on the toast, click the notification, or press `Esc`. As a safety net it stops by itself after 10 minutes (`ALARM_MAX_MS` in `js/app.js`). Browsers only allow sound after you've interacted with the page once, so open the app and click anything before relying on it.
- **Reminders only fire while the page is open in a tab.** There's no server behind this app, so nothing can wake it when it's closed. Keep the tab open (it can be in the background) and the app polls every 20 seconds.
- A reminder is delivered once per day per moment, even if you reload the page, and it is skipped (not fired late) if the moment is more than two minutes past — for example after the laptop wakes from sleep.

## Data (lives in the browser)

- The **Data & backup** section sits collapsed at the bottom of the sidebar — click it to open.
- Saved automatically to `localStorage`; changes sync across open tabs.
- **Export JSON** (full backup, re-importable, includes tasks, categories and time blocks) and **Export CSV** (tasks, for spreadsheets).
- **Import JSON** via the sidebar button or by dragging a file anywhere onto the page.
  - *Merge*: adds new tasks/categories/blocks; an item that already exists (same ID) is updated when the imported copy is newer. Categories are matched by ID, then by name.
  - *Replace*: wipes the browser's data and loads the file instead.
  - Imports and "Clear all data" can be undone for a few seconds.
- "Load sample tasks" on the empty first screen fills in a few tasks and a sample schedule.

## Nice to have

- Light / dark theme (follows the OS until you pick one).
- Responsive layout — the sidebar becomes a drawer on small screens.
- Keyboard shortcuts (press `?` in the app).

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `T` / `S` | Switch to Tasks / Schedule |
| `C` | Toggle the calendar layout of Tasks |
| `N` | New task (or new block, in Schedule) |
| `A` | New task (same as `N`) |
| `/` | Search |
| `Esc` | Stop a ringing alarm / clear search / close dialogs |
| `Ctrl`/`⌘` + `Enter` | Save the task, category or block you are editing |
| `?` | Show shortcuts & tips |

## Quick-add syntax

| Token | Effect |
| --- | --- |
| `#Work` | Put the task in an existing category (case-insensitive, spaces ignored: `#sideprojects` matches "Side Projects") |
| `!low` `!normal` `!high` `!urgent` | Priority (`!1`–`!4` also work, 1 = urgent, `!!` = urgent) |
| `@today` `@tomorrow` | Due date |
| `@mon` … `@sun` / `@monday` … | Next occurrence of that weekday |
| `@+3` | Due in 3 days |
| `@2026-12-31` | Exact date |
| `every day` `every 2 weeks` `every month` `every mon, thu` `every weekday` `daily` `monthly` … | Repeat. Without a date the task starts today (or on the next of the weekdays named) |

Tokens that don't match anything stay in the title.

## Data format

Exports look like this (the same shape is used in `localStorage` under the key `taskmanager-v2`, plus a `settings` object):

```json
{
  "app": "TaskManager-V2",
  "version": 2,
  "exportedAt": "2026-10-13T09:30:00.000Z",
  "categories": [
    { "id": "c_abc123", "name": "Work", "color": "#3b82f6", "enabled": true, "createdAt": "…" }
  ],
  "tasks": [
    {
      "id": "t_def456",
      "title": "Send the quarterly report",
      "notes": "",
      "categoryId": "c_abc123",
      "priority": "high",
      "dueDate": "2026-10-15",
      "repeat": { "every": 1, "unit": "week", "days": [1, 4], "from": "due" },
      "seriesId": null,
      "completed": false,
      "completedAt": null,
      "createdAt": "…",
      "updatedAt": "…"
    }
  ],
  "blocks": [
    {
      "id": "b_ghi789",
      "title": "Homework",
      "start": "15:00",
      "end": "20:00",
      "date": "2026-10-15",
      "color": "#8b5cf6",
      "taskId": "t_def456",
      "categoryId": "c_abc123",
      "notes": "",
      "notify": true,
      "remindMinutes": 15,
      "createdAt": "…",
      "updatedAt": "…"
    }
  ],
  "plans": [
    { "id": "p_jkl012", "date": "2026-10-15", "taskId": "t_def456", "status": "open", "createdAt": "…", "updatedAt": "…" }
  ]
}
```

- `priority` is one of `low`, `normal`, `high`, `urgent`.
- `dueDate` is a plain `YYYY-MM-DD` (no time zone surprises); `null` means no date.
- `repeat` is `null` or `{ every, unit, days, from }`: `unit` is `day`, `week`, `month` or `year`; `every` is 1–99; `days` (weekly only, `0` = Sunday) defaults to the due date's weekday; `from` is `due` or `done`. A repeating task always has a `dueDate` (today is filled in if missing). Completed copies carry `seriesId`, the id of the repeating task they came from.
- Block `start`/`end` are `HH:MM` (24-hour, end after start, same day); `date` is the day it happens. Older exports could have repeating blocks (`days`, `date: null`); on import each becomes a one-off on the next day it would have run.
- `plans` are the "To work on" entries: one task on one day, `status` is `open`, `done` or `skipped`. Entries for missing tasks are dropped.
- Block reminders: `notify: false` mutes the block; `remindMinutes` is the block's own lead in minutes (0–1440) and `null` means "use the default from settings".
- Imports are validated and cleaned: unknown fields are dropped, bad values fall back to defaults, and references to missing categories or tasks are cleared. Hand-edited files are fine.

## Project layout

```
index.html      markup for the app shell and the dialogs
css/styles.css  all styling; design tokens (colours, radii…) at the top, dark theme in [data-theme="dark"]
js/app.js       all behaviour: storage & validation, derived data, rendering, actions, dialogs, import/export, schedule & reminders
```

`app.js` is organised top-to-bottom as: constants → helpers → persistence/normalisation → derived data → rendering → actions → dialogs → import/export → schedule (blocks, day view, reminders) → toasts → events → init. Rendering is a straightforward "state → HTML" re-render, so most tweaks are a one-place change.

## Ideas for later

Sub-tasks, recurring tasks, drag-to-reorder, tags, a weekly calendar grid for the schedule, PWA/offline install with service-worker notifications that work while the tab is closed.
