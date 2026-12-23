# Paperless-ngx

Paperless-ngx turns scans and PDFs into a searchable document library. It keeps the originals
on the homelab so you can find a document by its text even if you never renamed the scan.

## How it fits together

```mermaid
flowchart LR
  browser["Browser on Tailscale"] -->|"(1) HTTPS"| gateway["traefik/traefik-gateway"]
  subgraph ns["paperless namespace"]
    gateway -->|"paperless:80"| app["Paperless pod :8000"]
    app -->|"(2) Queue work"| redis["redis:6379"]
    app -->|"(3) Store files"| pvc["paperless-data on k3s-mini3"]
    app -->|"(4) Save metadata"| db["paperless-db-rw:5432"]
  end
```

1. Connect to [Tailscale](networking.md#reaching-services) and open
   [Paperless](https://paperless.home.jakehulberg.com). Upload one PDF per document.
   Keep the pages of a single agreement together.
2. Paperless queues background work in Redis. One worker runs English OCR with two threads.
3. Paperless stores the original, thumbnails and any archival copy on the
   [local-path volume](storage.md#how-data-is-stored).
4. Paperless saves the extracted text, title, tags and file references in
   [Postgres](storage.md#databases).

## What's where

[Flux](gitops.md#how-flux-reads-the-repo) applies [`apps/paperless/`](../apps/paperless/)
through [`apps/kustomization.yaml`](../apps/kustomization.yaml). All the namespaced resources
live in `paperless`.

| Path | What |
|---|---|
| [`kustomization.yaml`](../apps/paperless/kustomization.yaml), [`namespace.yaml`](../apps/paperless/namespace.yaml) | Resource list and namespace |
| [`httproute.yaml`](../apps/paperless/httproute.yaml), [`paperless.yaml`](../apps/paperless/paperless.yaml) | Route, Deployment, Service and ingress policy for Traefik |
| [`redis.yaml`](../apps/paperless/redis.yaml) | In-memory queue, Service and ingress policy for Paperless |
| [`pvc.yaml`](../apps/paperless/pvc.yaml) | One `10Gi` claim for the three directories on the Linux VM |
| [`postgres.yaml`](../apps/paperless/postgres.yaml) | Single-instance `paperless-db`, `2Gi` storage, network policy, R2 credentials, ObjectStore and daily backup |
| [`secrets-sync.yaml`](../apps/paperless/secrets-sync.yaml), [`restic-sync.yaml`](../apps/paperless/restic-sync.yaml) | Application and backup credentials from [Infisical Cloud](secrets.md#synced-secrets) |
| [`restic-init.yaml`](../apps/paperless/restic-init.yaml) | R2 repository URL, first snapshot and integrity check |
| [`restic-backup.yaml`](../apps/paperless/restic-backup.yaml), [`alerts.yaml`](../apps/paperless/alerts.yaml) | Recurring snapshots, retention and overdue backup alert |
| Cloudflare R2 | Separate buckets for [files and Postgres](#backups) |

## Secrets

In Infisical Cloud, use the `homelab` project and `dev` environment. Generate new values only
for a fresh installation. Keep the original `RESTIC_PASSWORD` in 1Password so you can
open the repository even if you lose access to Infisical.

| Folder | Key | Source and use |
|---|---|---|
| `/paperless` | `PAPERLESS_SECRET_KEY` | Generate with `openssl rand -hex 64` for signing |
| `/paperless` | `PAPERLESS_ADMIN_USER`, `PAPERLESS_ADMIN_PASSWORD` | Choose a username and generate a password in 1Password for the initial admin account |
| `/paperless` | `REDIS_PASSWORD` | Generate with `openssl rand -hex 32` so the password fits in the Redis URL without escaping |
| `/paperless/restic` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Use the S3 credentials for `homelab-paperless-backups` with object read and write access |
| `/paperless/restic` | `RESTIC_PASSWORD` | Generate with `openssl rand -hex 32` to encrypt the repository |
| `/r2` | `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` | Reuse the [database backup credentials](storage.md#r2) for Barman |

CloudNativePG generates the [database login](storage.md#credentials) in `paperless-db-app`.
The Restic Jobs read `paperless-restic-infisical`. The web pod doesn't receive the R2 keys.

## Where the scans live

Paperless and both Restic workloads select `k3s-mini3`. The first pod to mount the claim
determines which node gets the volume. If a backup Job starts first, the files still land
on the same [Lima VM](../lima/k3s-mini3.yaml). If you change nodes, update all three selectors
and restore the files onto a new volume.

| Directory under `/usr/src/paperless/` | Contents | Path in a Restic snapshot |
|---|---|---|
| `media/` | Originals, archival copies and thumbnails | `/paperless/media` |
| `data/` | Search index and classification data | `/paperless/data` |
| `consume/` | Files waiting for import | `/paperless/consume` |

Use the web upload for phone scans. Paperless removes files from `consume/` after import.
The manifests don't expose that directory as a network share.

## Backups

**A database restore can bring back every title and tag while leaving the library without a
single PDF.** Check both backups before discarding an original.

```mermaid
flowchart LR
  db["paperless-db"] -->|Barman| pg["R2: homelab-postgres-backups/paperless"]
  pvc["paperless-data"] -->|"Read-only mount"| job["paperless-restic"]
  job -->|"Encrypted snapshot"| files["R2: homelab-paperless-backups"]
```

| Backup | Schedule | Retention |
|---|---|---|
| [Barman](storage.md#backups) | Continuous WAL archiving and a daily base backup at `03:45` UTC | 30 days |
| Restic | `00:17`, `06:17`, `12:17` and `18:17` UTC | All snapshots within 24 hours, then 7 daily, 4 weekly and 12 monthly |

The first Restic Job waits for the directories to exist. Its snapshot can be empty if you haven't
uploaded anything yet. On Sundays the midnight run checks the repository before pruning.
All runs use `--host paperless` so changing pod names don't split the retention history.

## Checking it

```sh
kubectl --context homelab -n paperless get pods -o wide # Paperless on k3s-mini3, Redis and Postgres Ready
kubectl --context homelab -n paperless get pvc paperless-data # Bound, 10Gi
kubectl --context homelab -n paperless get backups.postgresql.cnpg.io # Latest base backup completed
kubectl --context homelab -n paperless get cluster paperless-db -o jsonpath='{.status.conditions[?(@.type=="ContinuousArchiving")].status}' # True
kubectl --context homelab -n paperless get jobs --sort-by=.metadata.creationTimestamp # Latest paperless-restic Job Complete
job=$(kubectl --context homelab -n paperless get jobs --sort-by=.metadata.creationTimestamp -o name | tail -1) # Newest Job
kubectl --context homelab -n paperless logs "$job" # Snapshot ID and bytes processed
```

To test a scan, use a private scratch directory on a machine with Restic. Set
`RESTIC_REPOSITORY` and `AWS_DEFAULT_REGION` from the
[ConfigMap](../apps/paperless/restic-init.yaml) and load the three [Restic secrets](#secrets)
into the environment. Pick a snapshot taken after the upload.

```sh
restic snapshots --host paperless # Snapshot IDs and times
target=$(mktemp -d) # Empty directory outside the live volume
read -r snapshot # Paste the snapshot ID and press Enter
restic restore "$snapshot" --target "$target" --verify # Restored files pass verification
ls "$target/paperless/media/documents/originals" # Original files from that snapshot
```

For a full recovery test, [restore Postgres separately](storage.md#restore-not-yet-tested)
to a point close to the snapshot time. Compare the restored original's SHA-256 digest with
`documents_document.checksum` in the restored database. Open the file and check every page.

## Troubleshooting

- **A scan is missing after a Redis restart.** Redis keeps queued jobs in memory. Check the
  document list and task status before uploading the missing scan again
- **`PaperlessResticBackupOverdue` fires.** The alert fires ten minutes after the last
  successful run becomes eight hours old. If no run has succeeded, the timer starts at CronJob
  creation. Check the [Job logs](#checking-it) and the first run with
  `kubectl --context homelab -n paperless logs job/paperless-restic-init`
- **The namespace, PVC or database remains after removal.** All three opt out of
  [Flux pruning](gitops.md#remove-an-app). If you remove the app, the backup schedules and
  secret syncs still disappear
