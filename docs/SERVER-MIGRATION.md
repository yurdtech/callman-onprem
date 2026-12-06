# Moving Callman to another server

Since on-prem 1.0.8 the admin panel copies a whole Callman server into another
one: every workspace, user, test, run history, setting and stored file. The
two admins do it from the panel's **Migration** page (super admins only); the
steps and what each one does are in the panel's help (the "i" on that page).
This page is what the people running the two servers have to prepare.

The old server keeps working and loses nothing. **Everything on the new server
is deleted** and replaced with the copy, so use an empty or throwaway
installation as the target.

## Before you start

| Need | Why |
|---|---|
| **The same Callman version on both servers**, and the same MongoDB major version | The copy is a `mongodump` / `mongorestore` of the database; the check refuses a version mismatch. |
| **An active licence on both servers** | Activate one on the new server first: the same certificate works, it is not bound to a host. The migration then replaces it with the old server's. |
| **A storage on the new server** if the old one has files ([STORAGE.md](STORAGE.md)) | Files are copied object by object. Give the new server its own bucket, prefix or volume: a storage both servers share is refused. |
| **The old backend reaches the new server's Callman API address** (the one desktops use), over HTTPS | The old server pushes the data there (`POST /api/migration-peer/…`). Nothing is opened in the other direction. The data is sealed end to end; use HTTPS anyway. |
| **Free space on the old server**: about the database's size in `MIGRATION_SPOOL_DIR` | The snapshot is written there before it is sent, and removed afterwards. Default: the backend container's temp directory. |
| **Free space on the new server's MongoDB**: about 2.2 times the database's size | The copy is restored next to the live data and checked before it replaces it. |
| **A restart policy on every Callman process** of the new server | When the data has been replaced, every process exits so that it starts again on it. Compose (`restart: unless-stopped`) and Kubernetes already do this. |

Do not upgrade either server while a migration runs: the upgrade's
`migrate` step is not held by it.

## The settings

Both are optional; set them on the **old** server's backend.

| Variable | Default | What |
|---|---|---|
| `MIGRATION_SPOOL_DIR` | the container's temp dir | Where the snapshot waits to be sent. Point it at a volume with room for the whole database when the container's disk is small. |
| `MIGRATION_MAX_PAUSE_MS` | `1800000` (30 min) | The longest changes may wait while the snapshot is taken. Past it the run fails and the server takes changes again. |

**Docker Compose:** add them to `.env`. If the backend container's disk is
small, mount a volume for the spool in a `docker-compose.override.yml`:

```yaml
services:
  backend:
    volumes:
      - /srv/callman-spool:/var/lib/callman/migration-spool
```

and set `MIGRATION_SPOOL_DIR=/var/lib/callman/migration-spool`. The directory
must be writable by the container's user (`node`, uid 1000).

**Helm:** put them in `backend.extraEnv`. Without a spool volume the snapshot
goes to the pod's ephemeral storage, so the node needs that much free space
and the pod must not have an `ephemeral-storage` limit below it. On OpenShift
the default temp directory is writable by the arbitrary UID.

## What the old server's users notice

- **Files are copied first**, while everything works as usual.
- **Snapshot:** changes wait while the database is saved; reading works. A
  change that waits more than 15 seconds is told to try again (`423`). If the
  backend dies here, the server takes changes again by itself within 30
  seconds. On a database of a few GB this takes minutes.
- After that the old server works as usual while the data is sent, restored
  and checked on the new one.

## What the new server's users notice

During the **replace** the new server answers nothing but health checks, swaps
the data, then restarts every process. It is unavailable until they have all
started again: minutes on a busy machine. A replace that began always
finishes, also after a restart.

## Proxies in front of the new server

The old server sends the data in requests of up to 4 MB. A proxy that refuses
them (`413`) makes it send smaller ones, down to 256 KB, which is slower; below
that the migration fails and says so.

- nginx: `client_max_body_size 8m;` for `/api/migration-peer/`.
- The Helm chart's Ingress / OpenShift Route need nothing: the Route has no
  body limit, and the ingress-nginx default (1 MB) only makes it slower. Add
  `nginx.ingress.kubernetes.io/proxy-body-size: "8m"` to
  `backend.ingress.annotations` for full speed.

## Afterwards

Both servers keep running. Schedules, reminders and notifications then run on
both, tokens and the licence are valid on both, and later changes are not
synced. Once desktops point at the new server, stop the old one, or turn its
schedules off. The panel's help topic "Both servers keep running" lists what to
do.
