# AGENTS.md

Instructions for AI coding agents that work in this repository. Humans: see README.md.

BeamState is a self-hosted network monitor (ICMP and SNMPv2c). Production runs with Docker Compose in a Proxmox LXC. Development happens on Windows 11 with PowerShell.

## Layout

```
backend/                FastAPI, SQLAlchemy, SQLite (Python 3.11)
  main.py               App start: init_db, migrations, metric seeding, config sync, monitor loop
  monitor_manager.py    Monitor loop, node status machine, DOWN/recovery/reboot alerts, timed-pause expiry
  monitors/             Ping and SNMP checks, SNMP metric collector
  metrics_processor.py  Metric rates, thresholds, alert state
  notifications.py      Pushover and webhook
  storage.py            App settings (app_config), InfluxDB, log files
  routers/              /config, /metrics, /discovery, /trace
  models.py             SQLAlchemy tables and Pydantic API models
  migrations/           schema_update*.py, one file per schema version
  utils.py              Database -> config.json export
  cleanup.py            config.json -> database import and start-up sync
  pause.py              Timed-pause durations and pause-period config
  snmp.json, seed_metrics.py   Metric definitions seeded at start-up
  tests/                unittest-style tests, run with pytest
frontend/               React, Vite, Tailwind
  src/api.js            axios, base URL /api
  src/components/       One component per page or tab
```

`/api` is a proxy in both setups. Vite (dev) and nginx (Docker) strip the prefix and forward to the backend on port 8000.

## Commands

Run these from the repository root in PowerShell.

Backend tests. The host Python has no backend packages, so use a virtual environment. CI installs `pytest` and `pytest-asyncio` in addition to `requirements.txt`; do the same.

```powershell
cd backend
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt pytest pytest-asyncio
$env:TESTING = "1"; .venv\Scripts\python -m pytest tests -q -o asyncio_mode=auto
```

Frontend lint and build:

```powershell
cd frontend
npm ci
npm run lint
npm run build
```

Docker images:

```powershell
docker compose build
```

CI (`.github/workflows/ci.yml`) runs the backend tests, the frontend lint and build, and both Docker builds on every push and pull request. Make all three pass before you open a pull request.

## Live data and secrets

- `backend/config.json` and `backend/data/` hold real credentials (Pushover token and user key, InfluxDB token, webhook and heartbeat URLs) and live monitoring data. Git ignores them. Do not commit, print or paste their content. `backend/config.json.example` is the template.
- Do not start the backend against the real `config.json` to test a change. It pings real devices and sends real notifications. `start-app.ps1` does exactly that, and it also stops whatever listens on ports 8000 and 5173.
- For a manual test, copy `backend/` to a temporary folder, together with `config.json` and `data/beamstate.db`. In the copy, set `enabled` to `false` for `pushover`, `webhook`, `heartbeat` and `influxdb`. The backend writes `config.json` next to its own source files, so the copy cannot change the real file.
- `TESTING=1` gives the backend an in-memory database and stops the monitor loop. A test that calls `utils.save_config` must point `utils.CONFIG_PATH` and `cleanup.CONFIG_PATH` at a temporary file. If it does not, it overwrites the real `config.json`. See `tests/test_config_roundtrip.py`.

## How state works

- SQLite is the source of truth. `config.json` is an export that the backend writes again after each topology change (`utils.save_config`). The file also holds the `app_config` section with settings and secrets.
- At start-up, `cleanup.sync_with_config` imports the file in three cases only (`should_import_config`): the file contains `"import": true`, the database has no groups, or the file changed after the last export (a hand edit or a restored backup). The import adds and updates; it never deletes.
- `storage.reload_config` merges each `app_config` section key by key into built-in defaults. A section that holds a list must replace the default instead (see the `pause` section).
- `GET /config/app` returns secrets as `***REDACTED***`. `PUT /config/app` puts the stored value back when it receives that marker. A new secret field needs both steps.
- After a configuration change the backend publishes `{"type": "config"}` on `broadcast.status_stream`. The Dashboard refetches on that event. The Configuration page does not listen to it.

## Domain rules

- Node statuses: UP, DEGRADED, PENDING, DOWN, PAUSED (see the top of `monitor_manager.py`). A metric alert makes a node DEGRADED, never DOWN, so DOWN always means unreachable.
- A node is reachable only when every configured protocol succeeds.
- A paused node has `enabled = false`. `paused_until` (epoch seconds) is the end of a timed pause; `NULL` means paused until resumed. `MonitorManager.resume_expired` ends timed pauses on each loop. Groups pause without a timer.
- A node with a DOWN parent does not send its own DOWN alert.

## Change recipes

**New database column**
1. Add it to the SQLAlchemy table and to the Pydantic model in `models.py`.
2. Add `migrations/schema_update_vN.py`. Check `PRAGMA table_info` first, so the migration does nothing when the column exists (copy `schema_update_v5.py`).
3. Call it in the `main.py` start-up, after the previous migration.
4. Add the field to `utils.build_export` and `cleanup.import_config`, so export and import keep it.
5. Add a round-trip test.

**New app setting**
1. Add a default in `storage.reload_config`.
2. Validate it in `utils.save_app_config`.
3. Add it to `config.json.example`.
4. Add a card in `frontend/src/components/AppConfig.jsx` that also works when the section is missing.

**Node API**
- `PUT /config/nodes/{id}` replaces every field from the request body. Fields left out get the `NodeCreate` defaults. Only `enabled` and `paused_until` keep their stored value when left out. A form that edits a node must send every field it owns.

**Tests**
- Use `unittest.TestCase` classes. Test a router by mounting it on a bare `FastAPI()` app with `TestClient`, and put a `MagicMock` on `app.state.pinger`.

## Frontend rules

- The ESLint React hooks rules are strict. Calling `setState` directly in an effect body is an error.
- A click on a row of the Configuration nodes table opens the edit form. A button or menu inside a row must call `event.stopPropagation()`.
- Settings → About shows the version from `frontend/package.json` (`__APP_VERSION__`).

## Git and releases

- Branches: `feature/<description>`, `fix/<description>`, `release/vX.Y.Z`. Merge into `master` through a pull request.
- Commit subject in the imperative ("Add …", "Fix …"). The body says why.
- Comments state why, never a date or "changed X to Y". Git is the changelog.
- Keep `README.md` (Features, Configuration, API) up to date when behaviour changes.
- Release steps:
  1. Branch `release/vX.Y.Z` and run `npm version X.Y.Z --no-git-tag-version` in `frontend/`. Commit as "Bump version from A to B" and open a pull request.
  2. After the merge, run `gh release create vX.Y.Z --target <full SHA of master>`. Write the notes with feature headings, `## Fixes` and `## Upgrade` (upgrade command plus migration notes), as in the earlier releases.
