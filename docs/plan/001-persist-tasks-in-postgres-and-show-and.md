---
plan_id: 001-persist-tasks-in-postgres-and-show-and
spec: 001-persist-tasks-in-postgres-and-show-and
feature: Persist tasks in Postgres and show and create them in the web UI
gitops_app: ika100-demo/taskboard50-gitops
status: draft
repos:
  - id: taskboard50-gitops
    shape: gitops-app
    summary: Declare the postgres database, wire the Task API to it with 2 dev instances, and point the web UI at the Task API
    acs: [AC-001.1, AC-001.2, AC-001.4, AC-001.6]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard50-api}
      - {replicas: 2, component: taskboard50-api, instance: dev}
      - {env: {API_URL: 'http://taskboard50-api'}, component: taskboard50-web}
    depends_on: []
    done: false
  - id: taskboard50-api
    shape: service-python
    summary: Persist tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.6, AC-001.9]
    criteria:
      - "Given tasks were created with `POST /tasks`, when the service is stopped and started again against the same database, then `GET /tasks` returns `200` with the same tasks, with unchanged `id`, `title` and `due_date`, oldest first (system AC-001.1) (replaces AC-001.7)"
      - "Given the database named by `DATABASE_URL` is empty, when the service starts, then it creates its tables itself, `/ready` answers `200` and `GET /tasks` returns `200` with `[]` (system AC-001.1)"
      - "Given two service processes use the same database, when a task is created with `POST /tasks` through either one, then `GET /tasks` answered by either one includes it, and the ids of all tasks stay unique integers starting at 1, each new id being the highest existing id plus 1 (system AC-001.2, system AC-001.6)"
      - "Given the database cannot be reached, when a client sends `POST /tasks` or `GET /tasks`, then the response is `503` with JSON `{\"detail\": \"Tasks are temporarily unavailable. Try again later.\"}` within 5 seconds and no task is created (system AC-001.3)"
      - "Given the database cannot be reached, when the platform calls `/ready`, then it answers `503` until the database is reachable again and then `200`, while `/health` keeps answering `200` (system AC-001.3)"
      - "Given the database holds 10,000 tasks, when a client sends a valid `POST /tasks` through either of two processes, then the response is `409` with JSON `{\"detail\": \"Task limit of 10,000 reached\"}` and `GET /tasks` still returns exactly 10,000 tasks (system AC-001.9) (replaces AC-001.8)"
    arguments: |
      Connection only from the variables `uses: postgres` injects (DATABASE_URL, PG*); never a default credential in code.
      Update the repo spec 001 non-goal "Persistent storage" and assumption A8 when the new spec supersedes AC-001.7.
      The request/response shapes and the 422 validation of spec 001 stay unchanged (system A2).
    depends_on: []
    done: false
  - id: taskboard50-web
    shape: web-nextjs
    summary: Show and create tasks on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8, AC-001.9]
    criteria:
      - "Given the Task API's `GET /tasks` returns tasks \"A\" (`due_date` `2027-01-15`), \"B\" (`due_date` null) and \"C\" in that order, when a person opens the start page, then it shows exactly those three tasks in that order, each with its title and its due date as `2027-01-15` or the text `No due date` (system AC-001.4)"
      - "Given the Task API's `GET /tasks` returns `[]`, when a person opens the start page, then it shows the text `No tasks yet` and the form to create a task with a title field and a date input for the due date (system AC-001.5)"
      - "Given the start page is open, when a person enters the title \"Buy milk\", optionally a due date, and submits, then the web UI sends `POST /tasks` to `API_URL` with `{\"title\": \"Buy milk\", \"due_date\": \"YYYY-MM-DD\" or null}` and, on `201`, the returned task appears at the end of the list without a page reload and both form fields are empty again (system AC-001.6)"
      - "Given the start page is open, when a person submits a title that is empty, only whitespace, or longer than 200 characters, then a message is shown at the title field, no `POST /tasks` is sent, and the entered values stay in the form (system AC-001.7)"
      - "Given the Task API answers `POST /tasks` with `422` whose `detail` entry names `title`, when a person submits, then a message is shown at the title field and the entered values stay in the form (system AC-001.7)"
      - "Given the Task API cannot be reached, does not answer within 5 seconds, or answers `GET /tasks` with any status other than `200`, when a person opens the start page, then the page loads and shows `Tasks could not be loaded. Try again later.` (system AC-001.8)"
      - "Given the Task API cannot be reached, does not answer within 5 seconds, or answers `POST /tasks` with `503` or any status the contract does not list, when a person submits the form, then `The task could not be saved. Try again.` is shown and the entered values stay in the form (system AC-001.8)"
      - "Given the Task API answers `POST /tasks` with `409` and `{\"detail\": \"Task limit of 10,000 reached\"}`, when a person submits the form, then the form shows that message and the entered values stay in the form (system AC-001.9)"
    arguments: |
      API_URL is read server-side at runtime (not NEXT_PUBLIC_): the browser never calls the Task API directly;
      the page fetches on the server and the form submits through a server action or route handler of the web app.
      Document API_URL in docs/env-vars.md.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard50-api
    overlay: dev
    apply_after: taskboard50-api
    note: the Postgres-backed image needs DATABASE_URL, which the before-merge gitops entry provides
  - service: taskboard50-web
    overlay: dev
    apply_after: taskboard50-web
    note: the web UI only uses GET/POST /tasks, which the running Task API already serves; no wait on the API
---

## taskboard50-gitops — Declare the postgres database, wire the Task API to it with 2 dev instances, and point the web UI at the Task API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.4, AC-001.6 · **Depends on:** []

The system has no resource yet. This entry declares the `postgres` database (system A1: one database, used only by the Task API), gives `taskboard50-api` `uses: [postgres]` so it receives `DATABASE_URL`, `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and `PGPASSWORD`, and runs it with 2 instances in dev, the setting AC-001.2 states, so the shared-database behaviour is exercised where the components run (system A8: today only dev). The database is rendered only in environments where a using component runs, so it follows the Task API into staging/prod when it is promoted. `taskboard50-web` gets `API_URL=http://taskboard50-api`, the in-cluster address of the Task API, which the start page (AC-001.4) and the form (AC-001.6) need. It lands before the component PRs merge, so the new Task API image finds its database on first start.

## taskboard50-api — Persist tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.6, AC-001.9 · **Depends on:** []

The in-memory `TaskStore` is replaced by a Postgres-backed store: durability across restarts (AC-001.1), one shared view across instances (AC-001.2), `503` and not-ready when the database is down (AC-001.3), `GET /tasks` including a task created from the UI (the API half of AC-001.6), and the 10,000 limit counted across the database, safe under concurrent creates (AC-001.9). Tables are created at startup when missing (spec notes). The new spec supersedes the repo's AC-001.7 (tasks gone after restart) and AC-001.8 (limit counted in memory). Request/response shapes and the `422` validation stay as built (system A2).

## taskboard50-web — Show and create tasks on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8, AC-001.9 · **Depends on:** []

The start page lists the tasks from `GET /tasks` in the API's order and offers the create form; it validates the title before sending (system A6), shows the API's `409` message, and has fixed texts for load and save failures (system A7). It needs no dependency on the API PR: it uses only the contract below, which the deployed Task API already serves.

**Decomposition.** One database owned by the Task API, the web UI reaching tasks only through it (system A1); the API and the web UI build in parallel against the contract, and the gitops entry provides the database and wiring first.

## Contract

The web UI's server side calls the Task API at `API_URL` (`http://taskboard50-api` in the cluster). The browser only talks to the web UI. No authentication (system non-goal). Bodies are JSON (`Content-Type: application/json`).

**Task object**: `{"id": <integer>, "title": <string>, "due_date": "YYYY-MM-DD" | null}`. `id` starts at 1; each new id is the highest existing id plus 1.

**`GET /tasks`**
- `200`: JSON array of all tasks, oldest first (by `id` ascending). `[]` when none exist.
- `503`: `{"detail": "Tasks are temporarily unavailable. Try again later."}` when the database cannot be reached.

**`POST /tasks`**
- Request: `{"title": <string>, "due_date": "YYYY-MM-DD" | null}`; `due_date` may be omitted (= null). Unknown extra fields are ignored.
- `201`: the created task object.
- `422`: FastAPI validation error, `{"detail": [{"loc": ["body", "title"], "type": "<code>", "msg": "<text>"}, ...]}`; `loc` names `title` or `due_date`. No task is created.
- `409`: `{"detail": "Task limit of 10,000 reached"}` when 10,000 tasks are stored. No task is created.
- `503`: `{"detail": "Tasks are temporarily unavailable. Try again later."}` when the database cannot be reached. No task is created.

**`GET /ready`** (platform readiness probe, not called by the web UI): `200 {"status": "ready"}` when the database answers, else `503`. **`GET /health`** stays `200` regardless of the database.

No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard50-api
    consumers: [taskboard50-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard50-api
    consumers: [taskboard50-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard50-api
    consumers: [taskboard50-web]
```

Rules no tool checks:
- `title` that is only whitespace is rejected with `422` (`type: value_error`, `loc` ending in `title`); the web UI rejects it before sending. The title is stored exactly as sent (no trimming).
- `title` must be a JSON string (`type: string_type` otherwise).
- `due_date` is a calendar date `YYYY-MM-DD` or null; anything else is `422` with `loc` ending in `due_date` (`type: value_error`). The web UI uses a date input, so it only sends valid dates or null.
- The 10,000 limit is counted across the database, also when two instances create concurrently.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Try again."}
  shown: {taskboard50-web: fixed}
```

The web UI keeps its own title messages for `422` (`shown: fixed`), shown at the field named by the last part of `loc`. `409` shows the API's `detail` string in the form. For `POST /tasks`, `503`, any other unlisted status, a body that is not the listed shape, a network error or a timeout show `The task could not be saved. Try again.` with the entered values kept. For `GET /tasks`, anything but `200` with an array (including `503`, network error, timeout) shows `Tasks could not be loaded. Try again later.`; the page itself still loads with the form.

### Timeouts

- Web UI -> `GET /tasks`: 5 s; on timeout or refusal the page renders with the load-failure text. No retry within a request (a reload retries).
- Web UI -> `POST /tasks`: 5 s; on timeout or refusal the save-failure text is shown and the values stay. No automatic retry (a retry could create a duplicate).
- Task API -> Postgres: connect timeout 3 s, statement timeout 3 s; on failure the request answers `503` within 5 s overall. `/ready` checks the database with a 2 s timeout and answers `503` while it fails; the Task API recovers by itself when the database is back (no restart needed).

## gitops-app PR

1. The `taskboard50-gitops` entry merges first (before-merge): `postgres` resource, `taskboard50-api` `uses: [postgres]`, `replicas: 2` for `taskboard50-api` in dev, `API_URL=http://taskboard50-api` on `taskboard50-web`. Until the new API image is pinned, the two in-memory API instances in dev each hold their own tasks; this window ends with the API pin.
2. After `taskboard50-api` merges: pin it in `dev`. Verify after Argo reconciles: the CloudNativePG cluster is healthy, both API pods are ready, `POST /tasks` then `GET /tasks` through the exposed host shows the task, and a `kubectl rollout restart` of the API keeps it (AC-001.1, AC-001.2).
3. After `taskboard50-web` merges: pin it in `dev`. Verify the start page lists the tasks and a created task appears without reload (AC-001.4, AC-001.6).
