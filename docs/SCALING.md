# Scaling workers under load

The **worker** service runs Callman's background jobs — scenario runs and
scheduled scenarios. One worker is enough for most installs, but under heavy
load (large bursts of runs, many schedules firing at once) the job backlog can
grow faster than a single worker drains it. This guide shows how to **see** the
backlog and **add capacity**, manually or automatically.

> TL;DR — watch `queue.waiting` from `GET /health`, and add workers with
> `docker compose up -d --scale worker=N`. The script in
> [`scripts/autoscale-worker.sh`](../scripts/autoscale-worker.sh) does both for you.

---

## Two ways to add capacity

| Approach | What it does | How | When to use |
|---|---|---|---|
| **Vertical** — more jobs per worker | Raises in-flight jobs inside the existing worker | Set `BULLMQ_WORKER_CONCURRENCY` in `.env` (default `50`), then `docker compose up -d worker` | First step. Cheap, no extra containers. Limited by one container's CPU/RAM. |
| **Horizontal** — more workers | Runs N worker containers that share the queue | `docker compose up -d --scale worker=N` | When one worker (even at high concurrency) can't keep up, or you want headroom that grows/shrinks with load. |

Total jobs processed in parallel ≈ **`N workers × BULLMQ_WORKER_CONCURRENCY`**.

**What happens when several people run at once.** Every server-side run — a
schedule firing, a *Run on server* click, a `callme scenario run` from CI — goes into
the same BullMQ queue (`scenario-runs`) and is taken in the order it arrived; there is
no per-user, per-workspace or per-priority fairness, and no per-token cap on
concurrent runs. One person starting 200 runs delays everyone behind them; the
`waiting` count in `/ops/queues` (and the autoscaler's metric) shows it. Runs are
not retried by the queue (a schedule can retry on its own `retryCount`), a run is
stopped after `SCENARIO_RUN_MAX_DURATION_MS` (5 min), and a worker that is stopped
waits up to `WORKER_SHUTDOWN_TIMEOUT_MS` for runs in flight. A CI client waiting on a
queued run sees the status `queued` until a worker picks it up; `callme scenario
run --timeout` (default 30 min) is how long it will wait.
Start by raising concurrency; reach for more workers when a single container is
saturated.

## Eight (or N) test plans at the same time

Each kind of run has its own limit; none of them is one global "2".

| What runs | Where it runs | At once by default | For 8 at once |
|---|---|---|---|
| Scenario runs — schedules, *Run on server*, `callme scenario run`, a folder run | `worker` | Compose: `BULLMQ_WORKER_CONCURRENCY` = 50 per worker. Helm: `worker.concurrency` = 20 per pod | Nothing to change. A queued run waits for a free slot; it never fails for lack of one |
| AI assistant tests | `ai-worker` | 4 per pod (`aiWorker.concurrency`, `AI_WORKER_CONCURRENCY`) | `aiWorker.concurrency: 8`, or 2 pods |
| Web UI tests on the server | `ui-runner` | **2** per replica (`UITEST_WORKER_CONCURRENCY`, 1–5) — each run is its own browser | 4 replicas × 2 (Helm `uiRunner.replicaCount: 4`, Compose `--scale ui-runner=4`) or 2 × 4; budget ~2.5 GB RAM per replica at 2 |
| Collection runs in CI (`callme run`) | the CI agent | no server limit: each job sends its own requests | 8 CI jobs |
| Runs on a tester's computer | the desktop app | collection runners side by side (2.0.16+), each with its own parallel mode; a scenario folder in parallel mode | — |

Measured on a single worker with the default concurrency: eight server runs
of a 4-second scenario, started together, began within 11 ms of each other,
ran side by side for 4 s and were all done 4.6 s after the first was queued.

## Load Testing Lab

To measure how many scenario runs the deployment (and the systems behind it)
take **at the same moment**, use the admin panel's *Load Testing Lab*: it
fires A × 100, B × 200, … runs at one instant across the workers and reports
the result. Sizing, the dedicated `loadLabWorker` (Helm) / `load-lab` profile
(Compose) and how to read the report: [LOAD-LAB.md](LOAD-LAB.md).

## Scaling the UI-test runner (profile `ui-runner`)

The `ui-runner` service executes web UI tests in headless Chromium — a very
different cost profile from the worker's HTTP jobs. Scale it **manually**:

```bash
docker compose up -d --scale ui-runner=2 ui-runner
```

Rules of thumb:

- Parallel browser runs = **replicas × `UITEST_WORKER_CONCURRENCY`** (default
  2 per replica; 1–5 allowed). One browser session uses ~400–800 MB RSS —
  budget **~2.5 GB RAM per replica** (2 browsers + the Node heap, capped at
  768 MB by the compose `NODE_OPTIONS`) and keep concurrency low rather than
  high.
- `scripts/autoscale-worker.sh` is hardcoded to the **worker** service and its
  queue math (hundreds of cheap jobs per worker) — do **not** point it at
  `ui-runner`.
- The current runner image runs a proper PID 1 (`tini`) that reaps
  crashed Chromium helper processes, launches Chromium with
  `--disable-dev-shm-usage` (so `shm_size` is 1 GB, not 2) and bounds
  `browser.close()`; the "restart it nightly" hygiene is no longer needed,
  though still harmless.
- Rolling restarts: the runner drains in-flight browser runs for
  `SHUTDOWN_TIMEOUT_MS` (compose sets 120 s for this service, paired with
  `stop_grace_period`), so `docker compose up -d` no longer kills a run mid-way.

## Why running many workers is safe

- All workers consume the **same** Redis/BullMQ queue, and BullMQ hands each job
  to exactly one worker — jobs are spread across the pool automatically.
- Scheduled scenarios are guarded by a **per-schedule distributed lock**
  (`redlock`): even if many workers wake up for the same schedule at the same
  second, only one runs it. Long runs keep the lock alive with a heartbeat, and
  a crashed worker's lock expires so another can take over.
- The bundled Redis already runs with `--maxmemory-policy noeviction` (required
  by BullMQ) — no change needed when you add workers. If you use
  [your own Redis](EXTERNAL-DATABASES.md), confirm it has that policy *and*
  enough memory headroom before scaling up: more workers means a deeper queue.

So scaling `worker` up or down is safe at any time. **No duplicate runs.**

---

## Seeing the load (the metric API)

The backend exposes the live queue depth on its **`/health`** endpoint — no auth,
already published on `CALLMAN_PORT` (default `8080`):

```bash
curl -s http://localhost:8080/health | jq .data.queue
```

```json
{
  "waiting": 0,      // jobs queued, not yet picked up  ← the backlog signal
  "active": 0,       // jobs being processed right now
  "delayed": 0,      // scheduled for later
  "completed": 1234,
  "failed": 2
}
```

`waiting` (plus `active`) is the number you scale on: a sustained high `waiting`
means workers can't keep up — add capacity. Near-zero `waiting` means you can
scale back down.

> **Prometheus users:** the same numbers are exported as gauges on `/metrics`
> (same port) — `bullmq_jobs_waiting`, `bullmq_jobs_active`, `bullmq_jobs_delayed`.
> Wire these into your existing Prometheus/Grafana and alert/scale on
> `bullmq_jobs_waiting`. Set `METRICS_ENABLED=false` in `.env` to turn `/metrics`
> off.

> **More detail:** `GET /ops/queues` returns every BullMQ state, whether the
> queue is paused, the connected workers and the age of the oldest waiting job;
> `GET /ops/instances` lists every backend / worker / ui-runner process with its
> concurrency, active jobs and memory. The full DevOps surface (HTTP latency,
> Mongo pool, Redis, licence, …) is documented in [MONITORING.md](MONITORING.md).

---

## Scaling manually

Add workers (e.g. to 3):

```bash
docker compose up -d --scale worker=3 worker
```

Verify — you should see `callman-worker-1`, `callman-worker-2`, `callman-worker-3`:

```bash
docker compose ps worker
```

Scale back down (minimum `1`):

```bash
docker compose up -d --scale worker=1 worker
```

> The trailing `worker` and `--no-recreate` keep the action scoped to the worker
> service — your `backend`, `admin`, `mongo`, and `redis` containers are not
> touched or restarted:
> ```bash
> docker compose up -d --no-recreate --scale worker=3 worker
> ```

---

## Scaling automatically

[`scripts/autoscale-worker.sh`](../scripts/autoscale-worker.sh) reads the backlog
from `/health` and adjusts the worker count for you. It runs **once per
invocation** ("evaluate and adjust"), so you schedule it with cron or a systemd
timer.

**Prerequisite:** `jq` on the host (`apt install jq` / `yum install jq`).

It computes `desired = ceil((waiting + active) / TARGET_PER_WORKER)`, clamps it
between `MIN_WORKERS` and `MAX_WORKERS`, and only calls `docker compose` when the
count actually changes. Scale-**up** is immediate; scale-**down** waits out a
cooldown so the pool doesn't flap as the backlog drains.

### Configuration (environment variables)

| Variable | Default | Description |
|---|---|---|
| `HEALTH_URL` | `http://localhost:<CALLMAN_PORT>/health` | Backend health endpoint to read the backlog from. |
| `MIN_WORKERS` | `1` | Never scale below this. |
| `MAX_WORKERS` | `10` | Never scale above this (cap to your host's CPU/RAM). |
| `TARGET_PER_WORKER` | `100` | Backlog each worker should absorb. Lower = scales up sooner. |
| `SCALE_DOWN_COOLDOWN_SECONDS` | `300` | Minimum seconds between scale-downs (anti-flap). |
| `COMPOSE_DIR` | repo root | Directory holding `docker-compose.yml` + `.env`. |
| `STATE_FILE` | `/tmp/callman-autoscale.state` | Where the last-action timestamp is kept. |

Try it once by hand first (safe — it only acts when the count must change):

```bash
MAX_WORKERS=5 ./scripts/autoscale-worker.sh
```

### Run it every minute with cron

```cron
# crontab -e  (use the absolute path to your checkout)
* * * * * MAX_WORKERS=5 TARGET_PER_WORKER=100 /opt/callman-onprem/scripts/autoscale-worker.sh >> /var/log/callman-autoscale.log 2>&1
```

### Or run it with a systemd timer

`/etc/systemd/system/callman-autoscale.service`:

```ini
[Unit]
Description=Callman worker autoscaler (one shot)
After=docker.service

[Service]
Type=oneshot
WorkingDirectory=/opt/callman-onprem
Environment=MAX_WORKERS=5
Environment=TARGET_PER_WORKER=100
ExecStart=/opt/callman-onprem/scripts/autoscale-worker.sh
```

`/etc/systemd/system/callman-autoscale.timer`:

```ini
[Unit]
Description=Run the Callman worker autoscaler every minute

[Timer]
OnBootSec=1min
OnUnitActiveSec=1min

[Install]
WantedBy=timers.target
```

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now callman-autoscale.timer
journalctl -u callman-autoscale.service -f   # watch its decisions
```

### Tuning guidance

- **`TARGET_PER_WORKER`** controls how aggressively you scale. With the default
  concurrency of 50, a value around `100` means each worker carries ~2× its
  in-flight capacity as queued work before another worker is added. Lower it to
  react sooner; raise it to be more conservative.
- **`MAX_WORKERS`** must fit the host. Each worker uses CPU + RAM
  (~0.5–1 GB under load); don't set a cap your server can't run.
- **Redis** holds the whole queue — make sure it has memory headroom; it must
  stay `noeviction` (the bundled Redis already is).

### No `jq` on the host?

The script needs `jq` to read the backlog. If you can't install it, read the
backlog with Python instead and pass a count to the manual scale command:

```bash
backlog=$(curl -s http://localhost:8080/health \
  | python3 -c 'import sys,json,math; q=json.load(sys.stdin)["data"]["queue"] or {}; print((q.get("waiting",0))+(q.get("active",0)))')
docker compose up -d --no-recreate --scale "worker=$(( (backlog + 99) / 100 > 1 ? (backlog + 99)/100 : 1 ))" worker
```

---

## Troubleshooting

**Symptom:** `docker compose up --scale worker=N` fails with *"container name
'/callman-worker' is already in use"*.
**Cause:** an old `container_name: callman-worker` line is still set on the
`worker` service — a fixed name allows only one container.
**Fix:** remove the `container_name:` line from the `worker` service in
`docker-compose.yml` (replicas are auto-named `callman-worker-1`, `-2`, …), then
re-run the scale command.

**Symptom:** backlog (`queue.waiting`) stays high even after scaling.
**Cause:** the cap is too low, the threshold too high, or the host is out of
CPU/RAM.
**Fix:** raise `MAX_WORKERS`, lower `TARGET_PER_WORKER`, and check
`docker stats` for CPU/RAM saturation. If the host is the bottleneck, also try a
higher `BULLMQ_WORKER_CONCURRENCY` only if CPU allows.

**Symptom:** workers get OOM-killed / restart repeatedly under load.
**Cause:** too many workers (or too-high concurrency) for the host's memory.
**Fix:** lower `MAX_WORKERS` and/or `BULLMQ_WORKER_CONCURRENCY`; give the host
more RAM.

**Symptom:** background jobs silently stop running.
**Cause:** Redis evicted BullMQ's job data under memory pressure.
**Fix:** ensure Redis runs with `maxmemory-policy noeviction` (the bundled Redis
already does) and has enough memory. See
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).

**Symptom:** the worker count keeps flapping up and down.
**Cause:** scale-down cooldown too short for your traffic pattern.
**Fix:** raise `SCALE_DOWN_COOLDOWN_SECONDS` (e.g. `600`).

---

## Scaling on Kubernetes (Helm deployment)

Everything above applies unchanged — the queue, redlock and health gauges are
the same. Only the mechanics differ:

| compose | helm |
| --- | --- |
| `docker compose up -d --scale worker=N` | `helm upgrade ... --set worker.replicaCount=N` |
| `scripts/autoscale-worker.sh` (cron/systemd) | **`worker.keda.enabled=true`** (recommended) or `worker.hpa.enabled=true` |
| `BULLMQ_WORKER_CONCURRENCY` in `.env` | `worker.concurrency` value (chart default 20) |
| `NODE_OPTIONS=--max-old-space-size` | `backend.heapMb` / `worker.heapMb` / `uiRunner.heapMb` |
| `MONGODB_MAX_POOL_SIZE` | `backend.mongoPool` / `worker.mongoPool` / `uiRunner.mongoPool` (per replica) |
| `DB_POOL_MAX_PER_CONNECTION` | `dbPool.maxPerConnection` (per replica, per target database) |
| ui-runner scaling | `uiRunner.replicaCount` / `uiRunner.hpa.enabled` |

### How many runs at once

```
runs in parallel = worker pods × worker.concurrency
```

Every server run — schedules, *Run on server*, CI (`callme scenario run`) —
goes through the one `scenario-runs` queue. A run that finds no free slot
**waits in the queue** (it does not fail). With 1 pod × 20 the 21st run waits.
Autoscaling turns that backlog into more pods.

### Autoscaling the workers on the queue (recommended: KEDA)

Scenario runs are I/O-bound (they wait on APIs and databases), so **CPU is the
wrong signal**: a pod can hold 20 runs at 10 % CPU while 500 more wait in the
queue. Scale on the **backlog**. The chart does that with
[KEDA](https://keda.sh), which reads the queue length straight from Redis —
no Prometheus, no metrics adapter.

1. Install KEDA once per cluster (cluster admin):

   ```bash
   helm repo add kedacore https://kedacore.github.io/charts
   helm install keda kedacore/keda -n keda --create-namespace
   # air-gapped: mirror ghcr.io/kedacore/keda, keda-metrics-apiserver,
   # keda-admission-webhooks and set image.*.registry in the KEDA chart
   ```

2. Turn it on for the workers:

   ```yaml
   # values.yaml
   worker:
     concurrency: 20          # runs per pod
     keda:
       enabled: true
       minReplicas: 2         # always-on capacity (schedules, CI)
       maxReplicas: 20        # ceiling: 20 pods × 20 = 400 runs at once
       waitingPerReplica: ""  # "" = worker.concurrency (20 waiting runs add a pod)
       pollingInterval: 5     # seconds
       cooldownPeriod: 300    # quiet seconds before scaling in
       scaleDownStabilizationSeconds: 300
   ```

   ```bash
   helm upgrade callman ./callman --reuse-values -f values.yaml
   kubectl get scaledobject,hpa -n <namespace>
   ```

What the chart creates (`templates/keda.yaml`):

- a `TriggerAuthentication` that reads the Redis password from the release
  Secret (`REDIS_PASSWORD`);
- a `ScaledObject` on the `worker` Deployment with two Redis triggers,
  `bull:scenario-runs:wait` and `bull:scenario-runs:active`, **summed** with
  `advanced.scalingModifiers` (`wait + active`): replicas =
  ⌈(waiting + running jobs) ÷ `waitingPerReplica`⌉. On its own KEDA would
  take the *larger* trigger, which under-sizes the fleet the moment jobs
  move from waiting to running; the sum keeps pods while runs still execute
  (needs KEDA ≥ 2.12);
- HPA behaviour: scale **up** immediately (+100 % or +4 pods every 15 s),
  scale **down** only after `scaleDownStabilizationSeconds` — a pod is never
  removed in the middle of a burst.

With an external Redis set `keda.redis.address` (`host:port`) and, for TLS,
`keda.redis.enableTLS: true`. `worker.keda` and `worker.hpa` are mutually
exclusive (KEDA creates its own HPA). Keep `worker.replicaCount` out of your
values once KEDA owns the replica count.

**Sizing the ceiling.** Each pod adds `worker.concurrency` runs and, per
target database, up to `dbPool.maxPerConnection` connections. Pick
`maxReplicas` so that `maxReplicas × dbPool.maxPerConnection` stays below
each target database's connection limit (MySQL `max_connections`, Oracle
`PROCESSES`/`SESSIONS`, PostgreSQL `max_connections`) and the namespace has
`maxReplicas × worker.resources.requests` to spare. Count the load-lab pods
too (`loadLabWorker.keda.maxReplicas`): they keep their pools for
`dbPool.idleMs` after a lab, so a production-path lab that follows straight
after a burst lab sees both fleets. Example: PostgreSQL `max_connections`
100, `maxPerConnection` 15 → at most 6 pods in total. The lab reports
"Database connection limit reached" with this arithmetic when it happens.

**Prove it before the bank relies on it:** run a *Production path* lab in the
admin panel (Load Testing Lab → target "Production path"). It enqueues N runs
on the real queue at once and reports how long they waited, when the first
extra worker came up, the peak worker count and the throughput —
[LOAD-LAB.md](LOAD-LAB.md).

### Alternative: HPA on Prometheus (no KEDA)

If the cluster runs Prometheus and prometheus-adapter but no KEDA, use the
chart's HPA on the `bullmq_jobs_waiting` gauge every worker exports:

```yaml
worker:
  hpa:
    enabled: true
    metric: queue
    minReplicas: 2
    maxReplicas: 20
    targetWaitingJobsPerReplica: 20
```

prometheus-adapter rule (serves the gauge through the External Metrics API):

```yaml
# prometheus-adapter values.yaml
rules:
  external:
    - seriesQuery: 'bullmq_jobs_waiting{queue="scenario-runs"}'
      resources:
        overrides:
          namespace: { resource: namespace }
      name:
        as: bullmq_jobs_waiting
      metricsQuery: 'max(<<.Series>>{<<.LabelMatchers>>}) by (queue)'
```

Prometheus must scrape the worker pods' `/metrics` (`serviceMonitor.enabled:
true` with the Prometheus Operator). Check:
`kubectl get --raw "/apis/external.metrics.k8s.io/v1beta1/namespaces/<ns>/bullmq_jobs_waiting"`.
This path reacts on Prometheus' scrape interval, so it is slower than KEDA.

`worker.hpa.metric: cpu` (the chart default when `hpa.enabled`) works without
any adapter but rarely scales for scenario workloads — prefer the queue.

### Memory per pod

Worker memory on k8s is bounded by `worker.concurrency` (20), the V8 heap cap
(`worker.heapMb`, 1024 for the 1536Mi limit) and the worker's own heap-aware
admission guard, which defers picking up jobs while the heap is above 85% of
that cap (`worker_heap_backpressure_total` in `/metrics` counts those
deferrals — a non-zero rate means: raise the limit or lower concurrency).
