# Configuration reference (`.env`)

Every setting Callman reads, grouped by what you need to touch. Copy
`.env.example` to `.env` and edit. Values shown as `<CHANGE_ME...>` are
placeholders you must replace.

> **You only need the "Required" + "Bundled databases" sections for a
> normal install.** Everything else has a safe default.

---

## Required — you must set these

| Variable | Required | Default | Description / how to create |
|---|---|---|---|
| `CALLMAN_VERSION` | ✅ | — | Image version to run (e.g. `1.0.8`). We tell you which. |
| `JWT_SECRET` | ✅ | — | Signs access tokens. ≥ 32 chars. `openssl rand -hex 32` |
| `JWT_REFRESH_SECRET` | ✅ | — | Signs refresh tokens. ≥ 32 chars, **different** from the others. |
| `CALLMAN_ADMIN_VERSION` | ✅ | — | Admin panel image version (e.g. `1.0.8`). Separate from `CALLMAN_VERSION`. |
| `SESSION_TOKEN_ENCRYPTION_SECRET` | ✅ | — | Encrypts stored sessions. ≥ 32 chars, **different**. |
| `CONNECTION_ENCRYPTION_KEY` | ✅ | — | Encrypts saved DB/connection credentials. ≥ 32 chars, **different**. **Shared with the admin panel** — see below. |
| `INTERNAL_API_SECRET` | recommended | `CONNECTION_ENCRYPTION_KEY` | The password the admin panel uses on the backend's internal API. ≥ 32 chars, **different** from the four. Without it the panel sends `CONNECTION_ENCRYPTION_KEY` there and the backend logs a warning. |
| `CONNECTION_ENCRYPTION_KEY_PREVIOUS` | — | — | Only while replacing the key — see [Rotating `CONNECTION_ENCRYPTION_KEY`](#rotating-connection_encryption_key). |

> The four secrets must be **four distinct values**, each **≥ 32
> characters**, or the app exits at startup. Generate each with
> `openssl rand -hex 32`. Run `./scripts/preflight.sh` to check them before
> you start the stack.

> ⚠️ **`CONNECTION_ENCRYPTION_KEY` is read by BOTH the backend and the admin
> panel** from this one `.env`. The admin panel encrypts AI provider keys with
> it; the backend decrypts them. They must stay identical — do not give the
> admin panel a different value.

> ⚠️ **Two of these secrets encrypt data inside the database**
> (`SESSION_TOKEN_ENCRYPTION_SECRET`, `CONNECTION_ENCRYPTION_KEY`). Keep a safe
> copy of `.env`: a database backup restored against different values cannot be
> decrypted. See [BACKUP.md](BACKUP.md).

### Rotating `CONNECTION_ENCRYPTION_KEY`

Nothing becomes unreadable at any step; users notice nothing.

1. Generate a new key: `openssl rand -hex 32`.
2. In `.env` (or the Helm secret): put the **new** key in
   `CONNECTION_ENCRYPTION_KEY` and the **old** one in
   `CONNECTION_ENCRYPTION_KEY_PREVIOUS` (several old keys: comma-separated).
   Both services read the same values.
3. Restart the backend, the worker and the admin panel. Everything still
   decrypts; new and changed secrets are written with the new key.
4. Re-encrypt what is stored:

   ```bash
   docker compose exec backend npm run secrets:rotate -- --dry-run   # counts only
   docker compose exec backend npm run secrets:rotate
   ```

   (Helm: `kubectl exec deploy/<release>-backend -- npm run secrets:rotate`.)
   It takes a database backup first (like a migration), re-encrypts every
   stored secret — connection credentials, managed connections, the company
   and personal AI keys, storage, LDAP and notification-channel secrets — and
   reports how many it changed. `failed: 0` means every secret now uses the
   new key. A secret no key opens is listed and left as it is.
5. Remove `CONNECTION_ENCRYPTION_KEY_PREVIOUS` and restart again. Keep the
   old key with your backups until no backup older than step 4 is needed.

### Secrets from Vault or a cloud key manager

Every secret above can be read from a **file** instead of the environment:
set `<NAME>_FILE=/path/to/file` (for example
`CONNECTION_ENCRYPTION_KEY_FILE=/vault/secrets/connection_encryption_key`).
The file's content wins over any other value. This is what all the usual
integrations produce:

| Integration | How |
|---|---|
| **HashiCorp Vault Agent** (injector or sidecar) | Render each secret to a file with a template (`{{ with secret "secret/data/callman" }}{{ .Data.data.connection_encryption_key }}{{ end }}`) and set the `_FILE` variables. Tested with Vault 1.18 and `vault agent` rendering both keys. |
| **Secrets Store CSI driver** (Vault, AWS Secrets Manager / KMS, Azure Key Vault, Google Secret Manager) | Mount the secrets as files and set the `_FILE` variables, or sync them to the Kubernetes Secret named in `secrets.existingSecret`. |
| **External Secrets Operator** | Sync into the Kubernetes Secret named in `secrets.existingSecret` (keys = the variable names). |
| **Docker secrets** | `/run/secrets/<name>` + the `_FILE` variables. |

The backend and the admin panel read the files once at start: after the key
manager rotates a value, restart them (and for `CONNECTION_ENCRYPTION_KEY`
follow the rotation steps above, so the old key stays in `_PREVIOUS` until
`secrets:rotate` ran).

> **The license is NOT an environment variable.** It is a signed certificate
> installed once through the admin panel (**On-Prem → License**) and stored in
> the database — so renewing it needs no `.env` edit and no restart. See
> [INSTALL.md § 8](INSTALL.md#8-activate-your-license). (`CALLMAN_LICENSE_KEY` is a leftover from an
> older design and is ignored; you can delete it from your `.env`.)

## Databases

`COMPOSE_PROFILES` decides which databases this stack runs for you. Everything
here is set in `.env` — **`docker-compose.yml` is never edited**.

| Variable | Required | Default | Description |
|---|---|---|---|
| `COMPOSE_PROFILES` | ✅ | `bundled-mongo,bundled-redis` | Which bundled databases to run. Remove `bundled-mongo` to use your own MongoDB, `bundled-redis` for your own Redis, or leave it empty for both. Add `ui-runner` to also run the UI-test runner (scheduled web UI tests in a headless browser), and/or `storage` to run the storage gateway for large files — both described below. |

### UI-test runner (optional, profile `ui-runner`)

Runs users' **web UI test flows on the server on a schedule** (headless
Chromium). Opt-in because it is heavy: the image is ~2 GB on disk and every
replica should be budgeted ~2 GB RAM. Without it, everything else works —
the app just answers "UI runner unavailable" to schedule/run requests.

| Variable | Required | Default | Description |
|---|---|---|---|
| `UITEST_WORKER_CONCURRENCY` | — | `2` | Browsers per runner replica (1–5). Parallel web tests = replicas × this. |
| `UITEST_RUN_MAX_DURATION_MS` | — | `900000` | Per-run time limit (ms). A run over the limit is stopped and reported failed. |
| `UITEST_REPORT_RETENTION_DAYS` | — | `90` | How long server run reports are kept. Newer backends apply a changed value on the next `migrate` run (`0` = keep forever); leave it unset to keep the current window. |
| `UITEST_FAILURE_SCREENSHOT_MAX_BYTES` | — | `300000` | Failure screenshot size budget; `0` disables screenshots. |

### Storage gateway (optional, profile `storage`)

Handles **large files** — mobile build artifacts, screen recordings, oversized
imports. It is a connector, not a store: the files go to the S3 / MinIO /
FileNet you connect in the admin panel under **Storage**, so they stay in your
own infrastructure and your own backup regime. It runs from the same image as
the backend, so there is nothing extra to pull, and it holds no state, so it is
safe to scale and adds nothing to back up.

Full guide, including connecting a provider and switching between them:
[`STORAGE.md`](./STORAGE.md).

| Variable | Required | Default | Description |
|---|---|---|---|
| `CALLMAN_STORAGE_PORT` | — | `8081` | The port the gateway listens on and is published on. Clients download hundreds of MB from it directly, which is why it is not proxied through the API. |
| `CALLMAN_STORAGE_PUBLIC_URL` | ⚠️ | unset | The address your users and CI reach the gateway on, e.g. `https://callman.yourbank.local` — no trailing slash, no `/storage` path. Callman puts it in every upload/download link, which is how your provider's endpoint and credentials never reach a client. Unset works only when clients talk to the published port directly. |
| `STORAGE_MAX_UPLOAD_BYTES` | — | `524288000` (500 MB) | Largest single file anyone may upload. Rejected from the request headers, so an oversized upload costs one round trip. **Raise your reverse proxy's body limit to match** or the proxy cuts the upload before it reaches Callman. |
| `CALLMAN_STORAGE_HEALTH_PORT` | — | `9092` | Health/metrics port, internal to the Compose network (not published) — like the worker's 9090 and the UI runner's 9091. |
| `STORAGE_SPILL_DIR` | — | `/tmp` | Scratch space for providers that cannot accept a stream and need the whole file first. A transfer buffer, not a cache — files are deleted as soon as the upload completes. Size it for (concurrent uploads × largest file). |
| `STORAGE_PROVIDER_CACHE_TTL_SECONDS` | — | `60` | How long a provider's settings are reused before being re-read. A change in the admin panel therefore takes effect within a minute; that delay is harmless, because every file records which provider holds it and a replaced provider keeps serving reads. |
| `STORAGE_UPLOAD_CLAIM_STALE_MS` | — | `1800000` (30 min) | How long an interrupted upload blocks a retry of the same file. Longer than the slowest plausible upload, so a transfer still in flight is never taken over. |

⚠️ `CONNECTION_ENCRYPTION_KEY` must be **the same value** in the backend and the
admin panel: the panel encrypts your storage credentials with it and the gateway
decrypts them. A mismatch shows up as "the active storage provider is not
usable" naming the key.

For an S3/MinIO endpoint with a privately-signed certificate, put the CA bundle
in `certs/` and set `NODE_EXTRA_CA_CERTS=/certs/<bundle>.pem` — Node trusts it
process-wide, and one bundle can hold several CAs.

### Bundled MongoDB + Redis (default)

Needed only for whichever bundled database is enabled above. The app's
connection strings are **built automatically** from these — you do not write a
connection URI yourself.

| Variable | Required | Default | Description |
|---|---|---|---|
| `MONGO_ROOT_USERNAME` | ✅ | `callman` | Username for the bundled MongoDB. |
| `MONGO_ROOT_PASSWORD` | ✅ | — | Password for the bundled MongoDB. Choose a strong one. |
| `REDIS_PASSWORD` | ✅ | — | Password for the bundled Redis. Choose a strong one. |

> ⚠️ `MONGO_ROOT_USERNAME` / `MONGO_ROOT_PASSWORD` are applied **only when the
> data volume is first created**. Changing them later does not update the
> existing database user — see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

### Your own MongoDB / Redis

Set these **only** for a database you run yourself, after removing the matching
profile from `COMPOSE_PROFILES`. Your value always wins over the bundled
default. Full guide: **[EXTERNAL-DATABASES.md](EXTERNAL-DATABASES.md)**.

| Variable | Required | Default | Description |
|---|---|---|---|
| `MONGODB_URI` | when `bundled-mongo` is off | _(built from the bundled credentials)_ | Full MongoDB connection URI. Everything — auth source, replica set, TLS — rides as a query parameter. |
| `REDIS_URL` | when `bundled-redis` is off | _(built from `REDIS_PASSWORD`)_ | Full Redis URI. Your Redis **must** run with `maxmemory-policy noeviction`. |
| `CALLMAN_MONGODB_URI` | optional | _(follows `MONGODB_URI`)_ | Admin panel's MongoDB. Leave unset — it follows the backend automatically. Set it only if the admin panel must use a *different* database, which is unusual. |

## Network & edition

| Variable | Required | Default | Description |
|---|---|---|---|
| `CALLMAN_PORT` | optional | `8080` | The port the API listens on **and** is published on. Browse `http://<host>:<CALLMAN_PORT>`. |
| `CALLMAN_EDITION` | optional | `onprem` | Keep `onprem`. `docker-compose.yml` falls back to it when the line is missing (the image's own default is `cloud`); any other value turns off licensing and the on-prem migrations and stops the storage gateway, so `preflight.sh` refuses it. Shown on `/version`. |
| `NODE_ENV` | optional | `production` | Keep `production`. |

---

## Admin panel

The `admin` service (separate image + version) connects to the **same** MongoDB
as the backend — bundled or your own, it follows `MONGODB_URI` automatically.
Do **not** point it at a separate database. Its login is **independent** of the
backend's (own JWT secrets and its own admin accounts). Admins sign in with a
local password, or through the same LDAP connection the backend uses once LDAP
is enabled in the panel — see
[AUTH_SETUP.md § 8](AUTH_SETUP.md#8-signing-in-to-the-admin-panel-with-ldap).

| Variable | Required | Default | Description / how to create |
|---|---|---|---|
| `CALLMAN_ADMIN_VERSION` | ✅ | — | Admin image version to run (e.g. `1.0.8`). Separate from `CALLMAN_VERSION`. |
| `CALLMAN_ADMIN_PORT` | optional | `5100` | Port to reach the admin UI + API on (same origin). |
| `CALLMAN_BACKEND_API_URL` | optional* | `http://backend:<CALLMAN_PORT>` | Base URL of the Callman **backend** API, used for the actions whose code lives in the backend (connection and storage **Test**, desktop releases, the Oracle client) — see below. Defaults to the bundled backend service; set it only when the backend runs outside this compose file. |
| `ADMIN_JWT_SECRET` | ✅ | — | Signs admin access tokens. ≥ 32 chars. `openssl rand -hex 32`. Separate from backend secrets. |
| `ADMIN_JWT_REFRESH_SECRET` | ✅ | — | Signs admin refresh tokens. ≥ 32 chars, different from `ADMIN_JWT_SECRET`. |
| `ADMIN_BOOTSTRAP_EMAIL` | optional* | _(unset)_ | Email of the first admin user, seeded on first start if no admins exist. |
| `ADMIN_BOOTSTRAP_PASSWORD` | optional* | _(unset)_ | Password for that first admin. ⚠ Use a STRONG value; change it right after first login. |
| `ADMIN_JWT_EXPIRES_IN` | optional | `1h` | Admin access-token lifetime. |
| `ADMIN_JWT_REFRESH_EXPIRES_IN` | optional | `7d` | Admin refresh-token lifetime. |
| `ADMIN_BCRYPT_ROUNDS` | optional | `12` | Admin password hashing cost. |
| `CALLMAN_DB_WRITE_ENABLED` | optional | `false` | Keep `false` for a read-only panel: with it the panel can READ Callman data but never MODIFY it, and **revoking a token, ending a session, disabling a schedule, restoring a version, or deleting a user or workspace answers 403 *write disabled***. Set `true` when operators need those actions (a pilot usually does), and review the audit log. |
| `ADMIN_API_DOCS_ENABLED` | optional | off in production | Serves the Swagger page at `/admin/docs` (it lists every route and is readable by anyone who reaches the port; calling a route still needs a login). Set `true` to turn it on. |
| `CORS_ORIGINS` | optional | `http://localhost:5173` | Admin API allowed browser origins — only needed if the UI is served cross-origin. |
| `RATE_LIMIT_MAX` | optional | `300` | Admin API request rate cap. |
| `KPI_ENGINE_ENABLED` | optional | `true` | Runs the team-KPI engine (QA / KPI in the panel, the KPI page in the desktop): a per-minute check that recomputes KPI results on the refresh interval set in **QA / KPI → Settings** and freezes ended weeks and quarters. Safe with several admin replicas (a lease in MongoDB lets one compute at a time). `false` stops all KPI computation; the pages then show the last results. See [KPI.md](KPI.md). |

\* `ADMIN_BOOTSTRAP_EMAIL` + `ADMIN_BOOTSTRAP_PASSWORD` are needed only to seed
the **first** admin. Once an admin exists you can remove them.

\* `CALLMAN_BACKEND_API_URL` is **required by the admin panel itself** (it
refuses to boot without a valid URL) — it is "optional" here only because
`docker-compose.yml` already fills it with the bundled backend
(`http://backend:<CALLMAN_PORT>`). If you deploy the admin panel outside this
compose file, or your backend runs on another host, you MUST set it in `.env`.

> **Why the admin panel needs the backend URL:** a few panel actions run code
> that lives only in the backend, so the panel forwards them to
> `<CALLMAN_BACKEND_API_URL>/api/internal/*` and shows the backend's result:
> the managed-connections **Test** button (the real DB/Kafka/Redis/Slack
> drivers are in the backend — `/api/internal/connections/test`), the Storage
> **Test** button (`/api/internal/storage/test`), desktop releases
> (`/api/internal/desktop-releases/*`), the Oracle client install
> (`/api/internal/oracle-client/*`) and the KPI test inventory's bulk edit
> (`/api/internal/kpi/qa-bulk`; after each KPI refresh the panel also tells the
> backend so open desktops update — `/api/internal/kpi/changed`). Everything else the panel does goes
> straight to MongoDB, so it keeps working while the backend is down. The connection config travels **encrypted** with the shared
> `CONNECTION_ENCRYPTION_KEY` (never plaintext), which is also why that key
> must be identical for the backend and the admin panel. If Test fails with a
> network error while saving connections still works, this URL (or the shared
> key) is the first thing to check.

> `CALLMAN_MONGODB_URI` follows `MONGODB_URI` automatically, for both the
> bundled and an external MongoDB. Leave it unset.

---

## Optional knobs (safe defaults — change only if needed)

| Variable | Default | Description |
|---|---|---|
| `JWT_EXPIRES_IN` | `1h` | Access-token lifetime. |
| `JWT_REFRESH_EXPIRES_IN` | `30d` | Refresh-token lifetime. |
| `BCRYPT_ROUNDS` | `12` | Password hashing cost (10–14 typical). |
| `SESSION_MAX_SESSIONS_PER_USER` | `5` | Concurrent sessions per user. |
| `CACHE_TTL_SECONDS` | `3000` | Workspace/membership cache TTL (seconds). |
| `RATE_LIMIT_STORE` | `redis` | Leave unset — every limiter counts in Redis. `mongo` still works but is deprecated (a MongoDB write per throttled request) and warns at boot. |
| `RATE_LIMIT_LOGIN_MAX_PER_EMAIL` | `5` | Failed logins per email before throttling. |
| `RATE_LIMIT_LOGIN_WINDOW_MS` | `900000` | Login throttle window (ms, default 15 min). |
| `MONGODB_MAX_POOL_SIZE` | `100` | Mongo connection pool max. |
| `MONGODB_MIN_POOL_SIZE` | `10` | Mongo connection pool min (≤ max). |
| `BULLMQ_WORKER_CONCURRENCY` | `50` | Parallel background jobs per worker. Concurrency is the only memory backpressure on the worker — at 50, keep the container above 2 GB or lower it to 20 (the Helm chart's default). To add *more* worker containers, see [SCALING.md](SCALING.md). |
| `NODE_OPTIONS` | compose: `--max-old-space-size=768` (backend, ui-runner), `1024` (worker) | V8 heap cap per container (`BACKEND_NODE_OPTIONS` / `WORKER_NODE_OPTIONS` / `UI_RUNNER_NODE_OPTIONS` in `.env` override). Node sizes its heap from the HOST's RAM, so without it a memory-limited container is OOM-killed before V8 collects. Keep ~25% under the container's memory limit. |
| `WORKER_SHUTDOWN_TIMEOUT_MS` | `300000` | How long a worker waits for the runs in flight when it is stopped or restarted (`docker compose up -d`, an upgrade). A scenario run may last up to `SCENARIO_RUN_MAX_DURATION_MS` (5 min); the default lets it finish instead of ending a CI pipeline's run half-way. Compose's `stop_grace_period` is set just above it (330 s). |
| `SCENARIO_RUN_MAX_DURATION_MS` / `SCENARIO_NODE_MAX_DURATION_MS` / `SCENARIO_REQUEST_TIMEOUT_MS` | `300000` / `60000` / `30000` | Hard caps: one scenario run, one node, one HTTP request. A longer run is stopped by the worker, whatever `callme scenario run --max-runtime` or `--timeout` say. |
| `SCENARIO_DATASET_MAX_ROWS` | `500` | Most data-driven rows one scenario run executes. A dataset can hold more; the report says how many ran (`callme scenario run` prints `Dataset: N of M rows run`). |
| `RATE_LIMIT_PAT_READ_MAX_PER_TOKEN` / `RATE_LIMIT_PAT_WRITE_MAX_PER_TOKEN` | `600` / `120` per window | Requests per API token (CI token, personal token). `callme scenario run` polls every 2 s per scenario, so a *parallel* folder of N scenarios makes about 30·N reads a minute — keep it well under 600 or give each pipeline its own token. Exceeding it returns `429` (the CLI retries). Window: `RATE_LIMIT_PAT_READ_WINDOW_MS` / `RATE_LIMIT_PAT_WRITE_WINDOW_MS`. |
| `WORKER_HEAP_HIGH_WATERMARK` | `0.85` | Above this fraction of the heap cap the worker pauses picking up new jobs for a few seconds (nothing fails). |
| `SCRIPT_WORKER_POOL_SIZE` | `2` | Warm script threads per worker; every scenario script runs there, off the worker's event loop, capped at `SCRIPT_WORKER_HEAP_MB` (128) each. |
| `SCENARIO_MAX_RESPONSE_BYTES` | `10485760` | Largest HTTP response a request node buffers; bigger responses fail the node. |
| `SCENARIO_REPORT_RETENTION_DAYS` | `0` (keep forever) | Auto-delete scenario run reports older than this. Applied by the `migrate` step on every start; `0` never deletes. `UITEST_RESULT_RETENTION_DAYS` and `NOTIFICATION_RETENTION_DAYS` work the same way. All windows: [Data retention](#data-retention--every-window-in-one-table). |
| `AUDIT_LOG_ENABLED` | `true` | Records the workspace event history (`workspace_events`): who created, changed or deleted what, and when. Read in the app under **Workspace settings → Activity** by any workspace member, and platform-wide in the admin panel's **Activity Log**. Accepts `true/false`, `1/0`, `yes/no`, `on/off`; anything else fails at startup rather than being guessed. Turning it off stops the recording — the product keeps working and the Activity tab simply shows nothing. |
| `WORKSPACE_EVENT_RETENTION_DAYS` | `0` (keep forever) | Auto-delete workspace event rows older than this. Applied by the `migrate` step on every start; `0` never deletes, which is the documented default for the audit trail. Set a window only if your retention policy requires one — the trail is append-only otherwise, and this TTL is the only thing in the system that removes a row from it. |
| `SCHEDULE_MONITOR_CACHE_TTL_SECONDS` | `20` | How long the desktop's **Scheduled runs** view caches a page of results, per user and per filter set. Every open view polls, so this is what keeps N desktops from becoming N cross-collection aggregations per tick. `0` disables the cache — useful only while investigating staleness. |
| `SCHEDULE_MONITOR_STALE_GRACE_MINUTES` | `15` | How far a schedule's next run may slip into the past before **Scheduled runs** flags it as overdue. A run is legitimately "due" for a moment while a worker picks it up; past this, the queued job was probably lost (no worker running, or Redis was flushed). |
| `SCHEDULE_MONITOR_SEARCH_MAX_TARGETS` | `500` | Cap on scenarios matched by name when searching in **Scheduled runs**, so a one-letter search stays bounded. |
| `SCHEDULE_MONITOR_MAX_SCENARIO_IDS` | `2000` | Cap on the scenario set used to authorize run totals in **Scheduled runs**. Above it the totals count only runs attached to a schedule and the view says they are partial, rather than quietly under-reporting. Raise it only if a single user can see more scenarios than this. |
| `UI_RUNNER_SHUTDOWN_TIMEOUT_MS` | `120000` | How long in-flight browser runs may finish when the ui-runner container stops (compose `stop_grace_period` is 150 s). |
| `KAFKA_LISTENER_MAX_PER_PROCESS` / `KAFKA_LISTENER_MAX_PER_USER` | `50` / `5` | Kafka requests run on the server: a live listener is one open streaming response held by a backend process. The most listeners one process holds for all users together, and for one user. Over either, the desktop is told to close one (`429`). |
| `KAFKA_LISTENER_MAX_MESSAGES` | `10000` | Messages one live Kafka listener delivers before it ends on its own (reason `limit`). |
| `AUTH_REQUIRE_SESSION_PROOF` | `false` | `true`: a desktop that resumes a session must prove it with its refresh token, not only its device id. Desktop builds older than the one that sends the proof then have to sign in again, so turn it on once every desktop is on a current build. Off: sessions whose desktop has sent the proof once are protected anyway. |
| `REALTIME_ENABLED` | `true` | Live updates: desktops listen on `/api/realtime/stream` instead of polling every few seconds. `false` = they poll as before. Tuning knobs (`REALTIME_HEARTBEAT_MS`, `REALTIME_MAX_STREAM_MS`, `REALTIME_STREAM_MAXLEN`, `REALTIME_MAX_STREAMS_PER_USER`) are in [REALTIME.md](REALTIME.md). |
| `METRICS_ENABLED` | `true` | Expose Prometheus `/metrics` (incl. `bullmq_jobs_waiting`) and the collectors behind `/ops/*`. Set `false` to disable. See [MONITORING.md](MONITORING.md). |
| `OPS_TOKEN` | _(unset)_ | When set, `/ops/*` and every `/metrics` endpoint require `Authorization: Bearer <OPS_TOKEN>` (give the same token to Prometheus). `/health/*` stays open. Unset = open, as before. |
| `OUTBOUND_DENY_CIDRS` | _(cloud-metadata ranges)_ | IP ranges scenario / collection runs, mocks, webhooks and the AI integration may not call. Empty = `169.254.0.0/16, fd00:ec2::254/128, 100.100.100.200/32` (the cloud instance-metadata service). Your internal networks stay reachable. `none` disables the check. Not applied inside the UI runner's browser — see [NETWORK.md](NETWORK.md). |
| `SCHEDULE_RECONCILE_INTERVAL_MS` | `300000` | How often the worker and the UI runner re-arm an enabled schedule whose next run went missing (a crash, a flushed Redis). `0` = only at start-up. |
| `LOG_LEVEL` | `info` | Minimum log level (`debug` / `info` / `warn` / `error`). Health probes, `/metrics` scrapes and `/ops/*` are logged at `debug`, so they are invisible by default; set `debug` only while investigating. |
| `HTTP_LOG_SKIP_PATHS` | `/health,/health/live,/health/ready,/version,/api/system-info,/metrics,/ops/*` | Paths the request logger writes at `debug` instead of `info` (CSV; a trailing `*` makes it a prefix). |
| `HTTP_LOG_SLOW_MS` | `2000` | Requests at or above this many ms are logged at `warn` (`HTTP request slow`) even when on the skip list; `0` disables. |
| `MONGODB_COMMAND_METRICS_ENABLED` | `true` | MongoDB command metrics (`mongodb_commands_total`, `mongodb_command_duration_seconds`). Restart to change. |
| `CALLMAN_RELEASE_REMINDERS_ENABLED` | `true` | Release-calendar **in-app reminders** to desktop users, delivered by the backend worker from the admin panel's Release Calendar. This is a process-level kill switch only — the admin-facing on/off switch and the reminder rules live in the admin panel (Release Calendar → Notifications, channel "In-app (desktop users)"). Desktop users also see the calendar itself (profile menu → Release calendar). |
| `WORKER_HEALTH_PORT` | `9090` | Port the worker serves its own health probes on, inside its container. Not published to the host; change only on a port conflict. |
| `MONGODB_BACKUP_DIR` | `/backups` | Where the pre-migration `mongodump` is written (a volume is mounted here — leave as-is). See [BACKUP.md](BACKUP.md). |

### Data retention — every window in one table

What Callman keeps, for how long by default, and where to change it. Nothing
is deleted unless a window below says so. Windows set in the admin panel take
effect at the worker's next daily cleanup (and a few minutes after a worker
starts); env windows are applied by the `migrate` step on every start or
upgrade (Helm: the `retention.*` values, rendered into the shared env so the
migrate Job sees them).

| Data | Default | Where to change it |
|---|---|---|
| Request history (each user's executed requests) | the latest 1 000 per user and workspace; no age limit | Admin panel → **History → Retention** (days, super admins); count cap `REQUEST_HISTORY_MAX_ITEMS_PER_USER` |
| Pipeline run statistics (`callme run`) | forever | Admin panel → **Pipeline runs → Retention** (super admins) |
| Scenario run reports | forever | `SCENARIO_REPORT_RETENTION_DAYS` · Helm `retention.scenarioReportDays` |
| Server UI-test run reports | 90 days | `UITEST_REPORT_RETENTION_DAYS` · Helm `retention.uiTestReportDays` (unset keeps the current window) |
| UI-test results mirrored from desktops | forever | `UITEST_RESULT_RETENTION_DAYS` · Helm `retention.uiTestResultDays` |
| Read notifications | forever | `NOTIFICATION_RETENTION_DAYS` · Helm `retention.notificationDays` |
| Audit trail (`workspace_events`) | forever | `WORKSPACE_EVENT_RETENTION_DAYS` · Helm `retention.workspaceEventDays` — keep `0` unless your policy requires a window |
| AI call audit | 365 days | Admin panel → **AI → Retention** |
| AI content (chat messages, prompts and answers kept in run reports) | until deleted | Admin panel → **AI → Retention** |
| AI assistant test cases | 90 days | `AI_RUN_RETENTION_DAYS` (backend and worker env; applies to new runs) |

`0` means "keep forever" (request history: no age limit) everywhere. A shorter
window deletes the older data for good — export what you need first.

### Queue dashboard (optional)

| Variable | Default | Description |
|---|---|---|
| `BULL_BOARD_USERNAME` | _(unset)_ | Set **both** to enable the `/admin/queues` dashboard (basic-auth). Disabled when unset. |
| `BULL_BOARD_PASSWORD` | _(unset)_ | — |

### Public URLs

| Variable | Default | Description |
|---|---|---|
| `PUBLIC_API_BASE_URL` | _(unset)_ | **Set this.** The absolute URL your users' desktops reach this backend on — scheme included, no trailing slash. See the warning below. |
| `MOCK_PUBLIC_BASE_URL` | _(unset → `PUBLIC_API_BASE_URL`)_ | Where mock APIs are published (`<base>/mock/<id>`): the mock server's own domain, or leave unset when `/mock/` on the API host is routed to it. See [MOCK-SERVER.md](MOCK-SERVER.md). |
| `MOCK_SERVE_ON_API` | `true` | Set `false` once your proxy sends mock traffic to the mock server: the API then redirects `/mock/*` there and never runs a mock. |
| `CALLMAN_MOCK_PORT` | `8082` | The mock server's port (published by compose). |
| `MOCK_IP_RATE_LIMIT_PER_SECOND` | `300` | Per-IP flood fuse on the mock server, per process (`0` = off). |
| `CLIENT_ORIGIN` | _(unset)_ | Comma-separated browser origins allowed by CORS. |

> ⚠️ **`PUBLIC_API_BASE_URL` stopped being optional when desktop auto-update
> arrived.** It is what every desktop is told to fetch its updates from, so a
> wrong value sends the whole fleet at the wrong host. Leaving it unset is worse
> than it looks: the backend then falls back to the scheme and host of the
> incoming request, and behind a reverse proxy that does not forward
> `X-Forwarded-Proto` that yields `http://` — which the macOS updater refuses.

### Mock data, sessions and imports (mock engine v2)

Mocks can hold **resources** — a small database per mock with its own CRUD
endpoints — plus test sessions (`X-Mock-Session`) and imports from OpenAPI /
Postman files. What they do: [MOCK-SERVER.md](MOCK-SERVER.md#mock-engine-v2-data-sign-in-faults-sessions-imports).
All optional; the defaults suit every install. Read by the API (definitions,
imports) and by the mock server (traffic), so set them once in `.env` (Helm:
`mock.limits.*`).

| Variable | Default | Description |
|---|---|---|
| `MOCK_MAX_RESOURCES_PER_MOCK` | `20` | 1–50. Resources (data tables) per mock; above it `409 MOCK_RESOURCE_LIMIT_REACHED`. |
| `MOCK_MAX_RECORDS_PER_RESOURCE` | `1000` | 1–100000. Records per resource in one namespace (the shared data, or one test session); above it `409`. |
| `MOCK_MAX_RECORDS_PER_NAMESPACE` | `5000` | 1–500000. Records of all a mock's resources together, in one namespace. |
| `MOCK_MAX_RECORD_BYTES` | `16384` | 256–1048576. One record's JSON; above it `413`. |
| `MOCK_MAX_SEED_BYTES` | `524288` | 1 KB–16 MB. The seed records stored in a mock's definition, all resources together; above it `413 MOCK_SEED_TOO_LARGE`. |
| `MOCK_MAX_SESSIONS_PER_MOCK` | `20` | 0–1000. Active test sessions per mock; above it `429` with `X-Mock-Limit-Reason: session-limit`. |
| `MOCK_SESSION_IDLE_TTL_MINUTES` | `60` | 5–1440. An unused test session is dropped, with its records, after this. |
| `MOCK_MAX_DATA_OPS_PER_REQUEST` | `25` | 5–200. Data operations one mock request may run (cascades and `_expand` included); above it `500`. |
| `MOCK_DATA_QUERY_TIMEOUT_MS` | `2000` | 100–30000. MongoDB `maxTimeMS` of one data query. |
| `MOCK_MAX_IMPORT_BYTES` | `2097152` (2 MB) | 1 KB–20 MB. The largest OpenAPI / Postman / Callman file `POST /api/import/mocks` accepts (`413 MOCK_IMPORT_TOO_LARGE` above it). The request carries the file as JSON, so your proxy's body limit for the API must be about 1.5× this (nginx defaults to 1 MB). |

Storage: one MongoDB document per record (`mockRecords`) and per namespace
(`mockNamespaces`). Both expire with their mock (TTL). Renewing or deleting a
mock in the app, and **Extend** / **Force-expire** / deleting a user in the
admin panel, move or remove its data too.

### Desktop auto-update

Your administrator uploads the installers we deliver in the admin panel
(**Desktop Releases → Upload a build**), and every Callman desktop in the
deployment then updates itself from your own storage. The full runbook is
[`DESKTOP-APP.md`](./DESKTOP-APP.md).

| Variable | Default | Description |
|---|---|---|
| `ONPREM_COMPANY_SLUG` | _(unset)_ | Your company slug, exactly as it appears in the delivered `build-manifest.json`. The **second half** of the foreign-build check: because a build also carries the API address it was made for, `PUBLIC_API_BASE_URL` alone already refuses a build belonging to another deployment. This adds the company name on top, which is what catches the case where two deployments answer on the same host. Worth setting. |
| `PUBLIC_API_PROXY_HOPS` | `1` | For the [Public API](PUBLIC_API.md) token IP allowlist: how many proxies in front of the backend add to `X-Forwarded-For`. `1` — one ingress / reverse proxy (the usual case); `2` — e.g. an F5 / L7 load balancer in front of the ingress; `0` — ignore the header. Callman takes the address that many places from the right, so a caller cannot slip an allowed address into the header. Helm: `backend.extraEnv`. |
| `HTTP_REQUEST_TIMEOUT_MS` | `120000` | **Raise to `1800000`.** Node applies this to the WHOLE request, body included, so at the default a 400 MB installer upload is cut off after two minutes with a 408 — most of the way through the progress bar. The upload endpoint refuses up front when this is too small for the file, naming the value to set. |
| `DESKTOP_RELEASE_MAX_ARTIFACT_BYTES` | `2147483648` (2 GiB) | Per-installer ceiling, checked against the size the build's own update file declares before a byte moves. |
| `RATE_LIMIT_DESKTOP_FEED_MAX_PER_USER` | `120` | Update checks per user per window. Keyed on the user, not the IP — a few hundred desktops behind one NAT share an address. The installer download itself is not throttled. |
| `RATE_LIMIT_DESKTOP_FEED_WINDOW_MS` | `3600000` (1 h) | Window for the above. The desktop polls hourly. |

> ⚠️ **Your reverse proxy needs two changes if you run Compose**, and they are
> the most likely cause of a failed first upload. The admin panel carries installer
> uploads of up to 2 GB, so its own vhost needs `client_max_body_size 0;`,
> `proxy_request_buffering off;` and `proxy_read_timeout 1800s;` — nginx's 1 MB
> default rejects an installer with a 413 before Callman ever sees it, and the
> backend vhost needs the timeouts too because the desktops download from it.
>
> On **Kubernetes the chart does this for you**: the admin, backend and storage
> Ingresses and OpenShift Routes carry the body-limit and timeout annotations by
> default (an OpenShift router otherwise cuts every transfer off after 30
> seconds). Anything you put in `*.ingress.annotations` / `*.route.annotations`
> overrides them.

### Error reporting (Telegram) — usually OFF on-prem

The desktop app can forward crash reports to a Telegram channel run by the
vendor. On-prem installs normally disable this (no outbound internet
required).

| Variable | Default | Description |
|---|---|---|
| `TELEGRAM_ENABLED` | `true` | **To disable, set it EMPTY** (`TELEGRAM_ENABLED=`) — that works on every version. Newer backends also read `false`, `0`, `no`, `off` as off (older ones read *any* non-empty text, `false` included, as ON). When enabled in production you MUST also set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`, or the app won't start. Newer backends also treat a missing line as OFF when `CALLMAN_EDITION=onprem`. Enabled, it sends error reports to `api.telegram.org` (outbound internet). |
| `TELEGRAM_BOT_TOKEN` | _(unset)_ | Required only if Telegram is enabled. |
| `TELEGRAM_CHAT_ID` | _(unset)_ | Required only if Telegram is enabled. |

### Migrations (advanced)

| Variable | Default | Description |
|---|---|---|
| `SKIP_MIGRATION_CHECK` | `false` | Emergency override: let the app boot even with pending migrations. Leave `false`. |
| `SKIP_MIGRATION_BACKUP` | `false` | Skip the pre-migration `mongodump`. Leave `false`. |
| `BACKUP_REQUIRED` | `false` | If `true`, a failed backup aborts the migration (default: warn + continue). |
| `BACKUP_KEEP_COUNT` | `0` | Keep only the newest N pre-migration archives in `MONGODB_BACKUP_DIR` after a successful backup. `0` keeps all of them, as before; `10` is a sensible value. |
| `BACKUP_KEEP_DAYS` | `0` | Also remove archives older than N days (never the newest one), so deleted data doesn't live on in old dumps. `0` = no age limit, as before; `30` is a sensible value. |
| `MIGRATION_SPOOL_DIR` | _(the container's temp dir)_ | [Server migration](SERVER-MIGRATION.md), on the server being copied: where the snapshot is written before it is sent. Needs free space of about the database's size while a migration runs; removed afterwards. |
| `MIGRATION_MAX_PAUSE_MS` | `1800000` | Server migration: the longest changes may wait while the snapshot is taken (10 s – 6 h). Past it the run fails and the server takes changes again. |

### AI calls through your proxy

| Variable | Default | Description |
|---|---|---|
| `AI_PROXY_URL` | _(unset — direct)_ | Forward proxy for **every AI provider call the server makes**: the AI Settings key, managed AI connections and users' personal keys — chats, AI Testing steps, the scenario AI node, model lists and key checks. `http://host:port` or `https://host:port`; credentials in the URL if the proxy wants them (`http://user:pass@proxy:3128`, redacted in logs). |
| `AI_NO_PROXY` | `NO_PROXY` | Hosts reached directly despite the proxy, comma-separated: `ollama.bank.local`, `10.1.2.3:11434`, `.ai.bank.local` (subdomains), `*` (all). |
| `NODE_EXTRA_CA_CERTS` | _(unset)_ | The CA of a proxy that re-signs HTTPS (TLS inspection), or of an internal model server: put the PEM in `certs/` and set `/certs/<bundle>.pem`. |

Only AI traffic uses `AI_PROXY_URL`: the requests users send from scenarios
and schedules, database connections and other outbound calls are not affected
(Node.js ignores `HTTPS_PROXY` for them, as before). Set the variables for the
backend **and** the worker (in compose both read `.env`; in Helm use
`backend.extraEnv` and `worker.extraEnv`). Tested through a logging proxy:
company / managed / personal calls and HTTPS providers go through it, a host in
`AI_NO_PROXY` goes direct, and with the proxy down AI calls fail with
*Could not reach … (proxy address)* rather than going around it.

### Connecting to old Oracle databases

Callman connects to Oracle **12.1 and newer** without any setup. Older
servers (**11.2 / 11g**) need the Oracle **Instant Client**, which Oracle's
license does not let us ship inside the image. Install it once from the
admin panel:

1. **Admin panel → On-Prem → Database drivers.**
2. Click **Download from Oracle** (the server needs internet access), or
   download the *Instant Client Basic Light* zip for your servers yourself
   (Linux x86-64 or ARM64, version 19) and upload it. Upload the Windows
   and macOS (Intel) packages too if your users run old-Oracle scenarios
   in the desktop app — the app then installs it from your server instead
   of from oracle.com.
3. Click **Apply now.** The backend, workers and UI-test runner restart one
   by one (running jobs finish first) and come back with the client. The
   page shows each process as *thick* once it is active.

Users change nothing: connections stay the same and simply start working.
Nothing needs to be set in `.env`; the variables below are optional.

| Variable | Default | Description |
|---|---|---|
| `ORACLE_CLIENT_RELOAD_POLL_MS` | `30000` | How often each service checks whether a new client was applied. `0` turns the automatic restart off — restart the services yourself after **Apply now**. |
| `ORACLE_CLIENT_MAX_PACKAGE_BYTES` | `250000000` | Largest Instant Client package the admin panel accepts. |
| `ORACLE_CLIENT_PROVISION` | _(unset)_ | `0` stops the services from installing the client at start (Oracle 12.1+ only). |

Oracle 10g and older are not supported. Until a client is installed you may
see a benign `Oracle Thick mode not enabled — staying in Thin mode` line in
the logs; it only matters if you use a very old Oracle server.

Test databases with a certificate from your company CA: put the CA bundle in
`certs/` and set `NODE_EXTRA_CA_CERTS=/certs/<bundle>.pem` (the same variable as
for S3 above). Which services connect to test databases, the ports to open and
what each connection-test message means:
[DATABASE-CONNECTIONS.md](DATABASE-CONNECTIONS.md).

---

## Using your own MongoDB / Redis

Two lines in `.env` — remove the bundled profile, set the URI. You never edit
`docker-compose.yml`:

```dotenv
COMPOSE_PROFILES=bundled-redis        # our Redis, your MongoDB
MONGODB_URI=mongodb://user:pass@mongo.acme.local:27017/callman?authSource=admin
```

Then `./scripts/preflight.sh && docker compose up -d`.

Replica sets, TLS with a private CA, databases running on the Docker host,
verification steps and common errors are all covered in
**[EXTERNAL-DATABASES.md](EXTERNAL-DATABASES.md)**.

> Your Redis must use `maxmemory-policy noeviction` (queued background jobs
> live in Redis and must never be evicted).
