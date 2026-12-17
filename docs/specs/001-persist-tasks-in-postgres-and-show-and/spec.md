---
spec_id: 001-persist-tasks-in-postgres-and-show-and
title: Persist tasks in Postgres and show and create them in the web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persist tasks in Postgres and show and create them in the web UI

## Problem

The Task API keeps tasks in memory only: every restart or redeploy loses all tasks, and with more than one instance each one holds its own tasks. The web UI has no task view yet, so people can only work with tasks by calling the API directly. Until tasks are stored durably and are visible and creatable in the browser, the task board is not usable by its people.

## Stories

As a task board user, I want the tasks I create to still be there after the system restarts or is redeployed, so that I never lose recorded work.
**Repos:** taskboard50-api, taskboard50-gitops

As a task board user, I want to see all tasks in the web UI, so that I know what needs doing without calling the API.
**Repos:** taskboard50-web, taskboard50-api, taskboard50-gitops

As a task board user, I want to create a task with a title and an optional due date in the web UI, so that I can record work from the browser.
**Repos:** taskboard50-web, taskboard50-api, taskboard50-gitops

## Acceptance criteria

- **AC-001.1** Given tasks were created with `POST /tasks`, when every instance of the Task API is restarted or replaced by a new deployment, then `GET /tasks` returns `200` with the same tasks, with unchanged `id`, `title` and `due_date`, oldest first.
- **AC-001.2** Given the Task API runs with 2 instances, when a task is created through either instance, then `GET /tasks` answered by either instance includes that task.
- **AC-001.3** Given the database cannot be reached, when a client sends `POST /tasks` or `GET /tasks`, then the response is `503` with a message saying tasks are temporarily unavailable, no task is created, and the Task API's readiness check reports not ready until the database is reachable again.
- **AC-001.4** Given tasks "A" (due 2027-01-15), "B" (no due date) and "C" exist, created in that order, when a person opens the web UI's start page, then it shows exactly those three tasks in that order, each with its title and its due date as `2027-01-15` or the text `No due date`.
- **AC-001.5** Given no task exists, when a person opens the web UI's start page, then it shows the text `No tasks yet` and the form to create a task.
- **AC-001.6** Given the start page is open, when a person enters the title "Buy milk", optionally a due date, and submits the form, then the new task appears at the end of the list without a manual page reload, the form fields are empty again, and `GET /tasks` includes the task.
- **AC-001.7** Given the start page is open, when a person submits the form with a title that is empty, only whitespace, or longer than 200 characters, then a message is shown at the title field, no task is created, and the entered values stay in the form.
- **AC-001.8** Given the Task API cannot be reached or answers with an error, when a person opens the start page, then the page loads and shows `Tasks could not be loaded. Try again later.`; and when a person submits the form in that state, then the message `The task could not be saved. Try again.` is shown and the entered values stay in the form.
- **AC-001.9** Given the stored tasks number 10,000, when a client sends a valid `POST /tasks`, then the response is `409` with a message saying the task limit of 10,000 is reached, and `GET /tasks` still returns 10,000 tasks; in the web UI the form shows that message. (guard)

## Non-goals

- Reading, editing, completing or deleting a single task, in the API or the web UI.
- Filtering, search, sorting options or pagination of the list.
- Sign-in, users, ownership of tasks or access control: anyone who can reach the web UI or the Task API may see and create tasks (decided 2026-12-17; authentication is a possible later spec).
- Fields beyond `title` and `due_date`.
- Database backups and restore (a separate spec when wanted).
- Keeping tasks that exist in memory at the moment of the switch: in-memory tasks are lost on every restart today, so none are carried over.
- Live updates of the list when another person creates a task (a page reload shows them).

## Assumptions

- **A1** The system gets one Postgres database, used only by the Task API; the web UI reaches tasks only through the Task API (other option: the web UI reads the database directly; affects AC-001.1, AC-001.4, AC-001.6).
- **A2** The Task API's request and response shapes, validation rules (`422` naming `title` or `due_date`) and ids (integers increasing by 1) stay as they are today; only where tasks are kept changes (other option: a new API version; affects AC-001.1, AC-001.6, AC-001.7).
- **A3** The 10,000-task limit stays, now counted across the database (other option: drop the limit now that memory no longer bounds it; affects AC-001.9).
- **A4** Database unavailable answers `503` and marks the Task API not ready (other option: `500`, readiness unaffected; affects AC-001.3).
- **A5** Tasks are shown on the web UI's start page, oldest first, in the same order as `GET /tasks`, with the due date shown as `YYYY-MM-DD` (other option: a separate tasks page, newest first, a localized date format; affects AC-001.4).
- **A6** The web UI checks the title (not empty, not only whitespace, at most 200 characters) before sending and also shows the Task API's `422` message at the field; the due date is picked with a date input, so an invalid date cannot be entered (other option: server-side check only; affects AC-001.7).
- **A7** The UI texts are English and as written in the criteria (other option: German texts; affects AC-001.4, AC-001.5, AC-001.8).
- **A8** Both components and the database run in every environment the components run in; today that is `dev` (other option: database in dev only; affects AC-001.1).

## Notes for the architect

- The Task API's own spec 001 (in its repo) has AC-001.7 "tasks are gone after a restart"; this system spec's AC-001.1 replaces it. The component spec derived for the Task API should carry `(replaces AC-001.7)` and supersede it there, and update its non-goal "Persistent storage" and assumption A8.
- The database tables need to be created when the Task API starts against an empty database, in every environment.

## Open questions

- ~~Tasks will now be kept permanently and the web UI is exposed in dev: may anyone who can reach the web UI or the Task API see and create tasks without signing in? (suggested: yes, no sign-in in this spec, as already decided for the in-memory API; affects AC-001.4, AC-001.6, AC-001.1)~~ Answered 2026-12-17: yes, no sign-in in this spec; anyone who can reach the web UI or the Task API may see and create tasks; folded into the non-goals.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-17 created
- 2026-12-17 priority P1 proposed: P1: normal bug or feature
- 2026-12-17 open question on sign-in answered (no sign-in in this spec); added to the non-goals
- 2026-12-17 approved
- 2026-12-17 building
- 2026-12-17 done
