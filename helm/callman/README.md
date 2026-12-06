# callman

Helm chart for the Callman on-prem platform: backend API, scenario worker,
migrations Job, admin panel, optional UI-test runner, optional bundled
MongoDB/Redis. One chart for vanilla Kubernetes (Ingress) and OpenShift
(Route, restricted-v2 SCC).

```bash
helm install callman oci://ghcr.io/yurdtech/charts/callman \
  -n callman --create-namespace -f my-values.yaml
```

Full guide, secret setup, the `.env` → values mapping table, airgap
procedure: [`docs/HELM-INSTALL.md`](../../docs/HELM-INSTALL.md).

Chart 0.7.0 (on-prem 1.0.8) adds data retention values (`retention.*`, unset
by default) and no new workload; 1.0.8 runs one schema migration and brings
server-to-server migration from the admin panel — see
[`docs/HELM-INSTALL.md`](../../docs/HELM-INSTALL.md#upgrading-to-chart-070) and
[`docs/SERVER-MIGRATION.md`](../../docs/SERVER-MIGRATION.md).

Chart 0.6.0 (on-prem 1.0.7) adds the AI worker for AI assistant tests
(`aiWorker.*`, on by default), the optional `INTERNAL_API_SECRET` and
`CONNECTION_ENCRYPTION_KEY_PREVIOUS` secrets, an optional Public API host
(`publicApi.ingress` / `publicApi.route`) and pruning of old pre-migration dumps
(`migrate.backup.keepCount` / `keepDays`, off by default) — see
[`docs/HELM-INSTALL.md`](../../docs/HELM-INSTALL.md#upgrading-to-chart-060).

Chart 0.5.0 (on-prem 1.0.6) adds the Load Testing Lab (`loadLab.*`,
`loadLabWorker`), optional KEDA autoscaling (`worker.keda`, `loadLabWorker.keda`)
and database connection pooling (`dbPool.*`, on by default) — see
[`docs/HELM-INSTALL.md`](../../docs/HELM-INSTALL.md#upgrading-to-chart-050).

Chart 0.4.0 adds `mock.limits.*` for mock engine v2 (resources with their own
data, test sessions, imports). Its `appVersion` must point at a backend release
with mock engine v2 — it is set when the chart is released; if you override
`backend.image.tag`, pick such a release. See
[`docs/MOCK-SERVER.md`](../../docs/MOCK-SERVER.md).
