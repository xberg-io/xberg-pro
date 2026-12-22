---
title: Backup and restore
description: Back up and restore PostgreSQL, the object store and secrets for Xberg Pro and Enterprise, and plan recovery objectives.
sidebar:
  order: 8
---

**Available in:** Pro, Enterprise

This page gives the backup and restore procedure for each stateful component of a self-hosted Xberg deployment. Use it to plan your recovery point objective (RPO) and to run a recovery after data loss. The chart runs no scheduled backup of its own, so schedule the backups below yourself.

## What holds state

Back up the first three components. The fourth is disposable and applies to Enterprise only.

| Component                   | Holds                                                                                                                                      | Loss impact                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| PostgreSQL                  | Projects, API keys, jobs, audit log, RAG collections and vectors (and on Enterprise, members)                                              | Total. The deployment cannot start without it.                                                                  |
| Object store                | Extracted document bytes and cached embeddings                                                                                             | Results become unreadable. Metadata in PostgreSQL still points at the missing objects.                          |
| Secrets                     | Database URLs, signing keys, storage credentials, provider API keys, and on Pro the license token, `XBERG_ADMIN_KEY` and `INTEGRATION_KEK` | Services cannot start. Existing tokens stop validating, and stored integration credentials cannot be decrypted. |
| NATS JetStream (Enterprise) | Queued and in-flight jobs                                                                                                                  | Queued jobs are lost and clients resubmit them. Do not back up JetStream.                                       |

## PostgreSQL

### What the schema needs

The schema needs four extensions: `uuid-ossp`, `pgcrypto`, `btree_gin` and `vector`. It also uses `vectorscale` when the server provides it. A restore target without `vector` fails, because the vector columns cannot be created.

Row-level security is part of the schema. Tenant-scoped tables declare `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY`, and no Xberg role holds `BYPASSRLS`.

### Use physical backups

Back up and restore the whole PostgreSQL instance physically: your provider's continuous backups, or a base backup with WAL archiving. Do not rely on `pg_dump` or `pg_dumpall` to recover an Xberg database:

- `pg_dump` run as an Xberg role fails with `query would be affected by row-level security policy`, because row-level security is forced.
- A logical restore recreates the database and login roles with new object identifiers (OIDs). The vector index broker records those OIDs, and a mismatch can stop the deployment from starting.

A restore must use the same PostgreSQL major version and the same extension versions as the source.

### Managed PostgreSQL

Cloud SQL, RDS and Azure Database run automated backups and offer a restore-to-timestamp operation. Turn it on and set the retention window. A restore creates a new instance, so point the database URL Secrets at it. Cloud SQL does not offer `vectorscale`, so a Cloud SQL deployment uses the HNSW index method. See [PostgreSQL on Cloud SQL](/operate/cloud-sql/).

### Self-managed: base backup and WAL archiving

Point-in-time recovery needs continuous WAL archiving. Enable archiving on the server:

```ini
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /archive/%f && cp %p /archive/%f'
```

Copy the archive directory to durable storage off the database host. After you enable archiving, take a base backup with a login that holds the `REPLICATION` attribute. No Xberg role does:

```bash
pg_basebackup --host=DB_HOST --username=REPLICATION_USER \
  --pgdata=/backup/base-$(date -u +%Y%m%dT%H%M%SZ) \
  --format=tar --gzip --wal-method=stream --progress
```

Take a new base backup on a schedule, at least weekly. Keep each base backup and every WAL segment written after it. Together they let you recover to any moment in that window. Check a base backup with `pg_verifybackup` after you extract it.

### Docker Compose: cold backup

The [Pro Compose stack](/start/pro-docker/) keeps the database in the `postgres-data` volume and files in the `xberg-data` volume. Stop the stack and archive both together. Run these commands in the directory that holds `docker-compose.pro.yml`. They need `jq`.

```bash
(
  set -euo pipefail
  compose="docker compose --env-file .env.pro -f docker-compose.pro.yml"
  config=$($compose config --format json)
  dir="$PWD/backup/$(date -u +%Y%m%dT%H%M%SZ)"
  mkdir -p "$dir"
  $compose stop
  for volume in postgres-data xberg-data; do
    name=$(echo "$config" | jq -r --arg v "$volume" '.volumes[$v].name')
    docker volume inspect "$name" >/dev/null
    docker run --rm -v "$name:/data:ro" -v "$dir:/backup" pgvector/pgvector:pg18 \
      tar -C /data -czf "/backup/$volume.tar.gz" .
  done
  echo "Backup written to $dir"
)
```

Keep a copy of `.env.pro` with the archives, and protect both: the archives hold your documents and the file holds the passwords. Then [start the stack](/start/pro-docker/#4-start-pro).

To restore, use the same `.env.pro` and Compose file. The commands refuse to write into a volume that exists. To replace a damaged installation, first confirm that the archives are readable, then remove its containers with `docker compose down` and its two volumes with `docker volume rm`. Set `BACKUP_DIR` to the absolute path of the backup:

```bash
(
  set -euo pipefail
  : "${BACKUP_DIR:?Set BACKUP_DIR to the backup directory}"
  config=$(docker compose --env-file .env.pro -f docker-compose.pro.yml config --format json)
  project=$(echo "$config" | jq -r .name)
  for volume in postgres-data xberg-data; do
    name=$(echo "$config" | jq -r --arg v "$volume" '.volumes[$v].name')
    if docker volume inspect "$name" >/dev/null 2>&1; then
      echo "Volume $name already exists" >&2
      exit 1
    fi
    test -f "$BACKUP_DIR/$volume.tar.gz"
    docker volume create --label com.docker.compose.project="$project" \
      --label com.docker.compose.volume="$volume" "$name"
    docker run --rm -v "$name:/data" -v "$BACKUP_DIR:/backup:ro" pgvector/pgvector:pg18 \
      tar -C /data -xzf "/backup/$volume.tar.gz"
  done
)
```

Then start the stack. On Compose, `db-bootstrap` runs again on start and reapplies the passwords and grants; that is expected.

### Encryption

Encrypt every backup artifact at rest. A base backup and a WAL segment both carry full tenant data, including RAG vectors and API key records. Enable bucket encryption with a customer-managed key (CMK), which gives you control over the key and its rotation:

```bash
# Google Cloud Storage
gcloud storage buckets update gs://BUCKET \
  --default-encryption-key=projects/PROJECT/locations/LOCATION/keyRings/RING/cryptoKeys/KEY

# Amazon S3
aws s3api put-bucket-encryption --bucket BUCKET \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"KEY_ARN"}}]}'
```

When the bucket cannot use a CMK, encrypt each base backup file on the client before upload:

```bash
age --encrypt --recipient age1... --output base.tar.gz.age base.tar.gz
```

`gpg --encrypt --recipient` works the same way for a GPG-based process. Treat the WAL archive the same way, and encrypt each segment as `archive_command` writes it, before it leaves the database host:

```ini
archive_command = 'test ! -f /archive/%f.age && age --encrypt --recipient age1... --output /archive/%f.age %p'
```

Restrict read access on the archive path to the restore role only.

### Restore

1. Stop traffic and scale the Xberg workloads to zero.
2. Restore the instance to the chosen point. On a managed service, use restore-to-timestamp. Self-managed, extract the base backup into an empty data directory, set `restore_command` and `recovery_target_time`, create `recovery.signal` and start PostgreSQL. See [continuous archiving](https://www.postgresql.org/docs/18/continuous-archiving.html).
3. On Kubernetes and managed services, do not run the bootstrap against the restored instance. The roles, schema and grants come with the backup.
4. Point the database URL Secrets at the restored instance.
5. Verify the database, restore the object store, then start the workloads.

For a paired recovery point, stop traffic and drain in-flight work before you take the database backup and the volume or bucket snapshot, or restore both to a time inside that quiet window.

### Verify the restore

Run all four checks before you point traffic at the restored database:

```sql
-- 1. The extensions are present.
SELECT extname FROM pg_extension ORDER BY extname;

-- 2. Row-level security is on and forced for every tenant-scoped table.
SELECT relname FROM pg_class
WHERE relrowsecurity AND NOT relforcerowsecurity;
-- Expect zero rows.

-- 3. The policies survived the restore.
SELECT count(*) FROM pg_policies WHERE schemaname = 'public';
-- Expect the same count as the source database.

-- 4. The tenant data is there. Run as the schema migration login.
SET ROLE xberg_schema_owner;
ANALYZE;
SELECT relname, n_live_tup FROM pg_stat_user_tables
WHERE relname IN ('projects', 'jobs', 'audit_log') ORDER BY relname;
-- Expect counts close to the source database.
```

Check 4 uses table statistics because a plain `SELECT count(*)` returns 0 for Xberg roles: the tables force row-level security, the session sets no project context, and no Xberg role holds `BYPASSRLS`. For an exact check, run the product's own reads: list projects and read back a known job through the API.

Then run the product's migration against the restored database. The schema apply is declarative and idempotent, so it changes nothing when the restore is complete. On Helm, run `helm upgrade` with `migrations.enabled=true` and the installed chart version. A migration that reports pending schema changes means the backup predates the running application version. Let the migration finish before the services start serving.

## Object store

### Managed object storage

Enable object versioning on the bucket. Versioning protects against an accidental delete or overwrite, which is the common failure. Add a lifecycle rule that expires noncurrent versions after your retention window.

```bash
# Google Cloud Storage
gcloud storage buckets update gs://BUCKET --versioning

# Amazon S3
aws s3api put-bucket-versioning --bucket BUCKET \
  --versioning-configuration Status=Enabled
```

For a second copy in another region, enable the provider's cross-region replication. Avoid a periodic `rsync` of the whole bucket, because the bucket grows with every extraction and a full scan slows down every day.

### The `fs` storage provider

The `fs` provider writes to a mounted volume. Back up the volume instead of the individual objects. Take a volume snapshot on the same schedule as the database backup. On Kubernetes, use a `VolumeSnapshot` against a CSI driver that supports it.

Take the database backup and the volume snapshot close together. A wide gap leaves PostgreSQL rows that point at objects the snapshot does not hold.

### Restore the object store

Restore the bucket or volume before you start the services. A service that starts against an empty object store answers document reads with a not-found error and does not repair itself later.

## Secrets

The charts read every credential from a Kubernetes Secret. Back up the source of truth, not the rendered Secret. If you use External Secrets Operator, the source of truth is your secret manager, so back up that vault with its own procedure. If you set secrets directly in chart values, keep the values file in a private repository or a secret manager and never commit it.

The signing keys deserve their own policy. Keep each key in the secret manager under its own access policy and rotation schedule. Never store a key, or a copy of it, next to the backup. Record only the key identifier and version in the backup metadata, so a restore can pair itself with the correct key without exposing it. A leaked backup must not be enough to mint valid tokens. A restore with a different signing key invalidates every issued token, and all users must sign in again.

On Pro, `INTEGRATION_KEK` encrypts stored integration credentials. A restore with a different key leaves those credentials unreadable, so keep the same key across restores and upgrades.

## Restore drill

An untested backup is not a backup. Run a drill each quarter and record the result.

1. Provision a scratch bucket.
2. Restore the most recent database backup into a scratch instance.
3. Restore or copy the object store into the scratch bucket.
4. Deploy the chart against the scratch pair with `migrations.enabled: true`.
5. Create a project, submit an extraction and read the result back.
6. Run a RAG retrieve against a restored collection. This exercises the vector indexes, which the earlier steps do not.
7. Record the wall-clock time from step 2 to step 6. That number is your recovery time objective (RTO).

Delete the scratch resources after the drill.

## Recovery objectives

Your recovery point comes from the backup method, not from the schedule alone.

| Method                                  | Recovery point                      | Recovery time                                      |
| --------------------------------------- | ----------------------------------- | -------------------------------------------------- |
| Periodic instance snapshot, no WAL      | Loss since the last snapshot        | Snapshot restore time. Measure it in the drill.    |
| WAL archiving with a weekly base backup | Seconds to minutes (archive lag)    | Base restore plus WAL replay from the base backup. |
| Managed provider continuous backup      | Provider-defined, typically minutes | Provider-defined.                                  |

Choose WAL archiving or a managed equivalent when losing a day of data is unacceptable.
