---
title: Install Xberg Pro with Helm
description: Deploy the singleton Xberg Pro StatefulSet on Kubernetes with your own pgvector-enabled PostgreSQL, from chart download to a working API key.
sidebar:
  order: 2
---

This guide installs the default singleton deployment: one Pro StatefulSet at one replica, backed by your own pgvector-enabled PostgreSQL database. For fixed replicas and red/green deployments, see [Run Pro with multiple replicas](#run-pro-with-multiple-replicas).

The chart and the Pro image are public, so you need no access to any private repository or registry. The install has seven steps, and each ends with a check. Do not continue until the check passes.

1. [Download the chart](#download-the-chart)
2. [Prepare the database](#database-bootstrap)
3. [Create the Secrets](#secrets)
4. [Configure the values](#configuration)
5. [Install the chart](#install)
6. [Verify the deployment](#verification)
7. [Create a project and an API key](#create-a-project-and-an-api-key)

To upgrade an existing installation, use [Upgrades and migrations](/operate/upgrades/).

## Prerequisites

- Helm 4, `kubectl`, `curl` and `jq` on the machine that runs the install.
- Kubernetes 1.29 or newer within [Helm's support matrix](https://helm.sh/docs/topics/version_skew/), with `amd64` or `arm64` nodes.
- PostgreSQL 18 or newer with the pgvector (`vector`) extension, version 0.8.0 or newer. The install machine must reach it.
- `psql` and the GNU `timeout` command on the install machine, for the database bootstrap.
- A Pro license token and a license to run the Pro image. [Start a 30-day trial](/start/trial/) to get a token by email. For a commercial license, contact [contact@xberg.io](mailto:contact@xberg.io). See [Licensing](/reference/licensing/).
- Cluster nodes that can pull `ghcr.io/xberg-io/xberg-pro` anonymously, or an authorized mirror.
- A node with at least 16 GiB of allocatable memory for the Pro pod, and a default StorageClass that can provision its 100 GiB volume. See [Memory](#memory) and [Persistent volume](#persistent-volume).
- An ingress controller if you expose Pro externally. Use at most one of `ingress`, `gke.ingress` or `istio`.

## Download the chart

Use an empty working directory. The public chart needs no registry login. Public availability does not grant an open-source license: the archive's `LICENSE` and your commercial agreement apply.

Set `VERSION` to the chart release you were given, or to the latest published release. The example uses `0.8.18`:

```shell
export VERSION=0.8.18
export PRO_CHART="oci://us-central1-docker.pkg.dev/xberg-public-assets/helm-charts/pro"
helm pull "$PRO_CHART" --version "$VERSION" --untar
export PRO_CHART_DIR="$PWD/pro"
cp "$PRO_CHART_DIR/charts/_distribution/examples/values.yaml" pro-values.yaml
export PRO_VALUES_FILE="$PWD/pro-values.yaml"
```

If you received a chart archive directly, extract it with `tar -xzf pro-$VERSION.tgz` and set `PRO_CHART_DIR` to the extracted `pro` directory.

The extracted chart holds three things you use during the install:

| Path                                            | Content                                             |
| ----------------------------------------------- | --------------------------------------------------- |
| `$PRO_CHART_DIR/charts/_distribution/files/`    | The database bootstrap scripts and the complete SQL |
| `$PRO_CHART_DIR/charts/_distribution/examples/` | The example values file                             |
| `$PRO_CHART_DIR/values.yaml`                    | Every value the chart accepts, with comments        |

Keep the extracted chart for bootstrap, configuration, installation and upgrades. Use the bootstrap files from the same chart version you install.

The released chart pins two references to exact digests: `image`, which the StatefulSet and `helm test` use, and `migrations.artifactImage`, which the database hooks use. The example values inherit both. Nodes pull them anonymously, so `imagePullSecrets` stays empty.

If you use a private mirror:

1. Copy the image and set both `image.repository` and `image.digest` from the copied artifact.
2. Mirror the migration artifact image (`migrations.artifactImage`) too, when nodes cannot reach the public registry.
3. Configure node identity, a kubelet credential provider or a registry Secret for the mirror.

Do not invent a version tag.

**Check.** The chart renders its metadata and the files exist:

```shell
helm show chart "$PRO_CHART_DIR" | grep -E '^(name|version):'
test -f "$PRO_CHART_DIR/charts/_distribution/files/pro-db-bootstrap.sh" && echo OK
test -f "$PRO_VALUES_FILE" && echo OK
```

The chart reports `name: pro` and the version you set. Both `test` commands print `OK`.

## Database bootstrap

Use a dedicated PostgreSQL server or cluster for each independently administered Xberg deployment. Separate databases or custom login names do not isolate the fixed Xberg capability roles. Do not install independent Pro and Enterprise releases on the same PostgreSQL server, because migrations and rollbacks change shared role memberships. A separate PostgreSQL instance is enough; a separate Kubernetes cluster is not required.

Create an empty target database and run the bootstrap once as its PostgreSQL administrator. The bootstrap creates the capability roles, the eight runtime logins and the schema.

`PRO_DB_BOOTSTRAP_MODE=standard` works on every provider and needs no superuser authority. For a restricted administrator it selects the managed-PostgreSQL path automatically. AWS RDS and Google Cloud SQL use this same command. The restricted path needs:

- An administrator login with direct `CREATEROLE`, `CREATEDB` and `CREATE` on the target database, and without `BYPASSRLS` or `REPLICATION`.
- The ability to create the `uuid-ossp`, `pgcrypto`, `btree_gin` and `vector` extensions, or a provider that preinstalls them with routines the administrator can transfer.

If your administrator is a PostgreSQL superuser, use the server's initial superuser, `postgres` on a default install. With any other superuser, the bootstrap stops with `unsafe deployment capability membership graph`.

Check extension availability for your engine version. The bootstrap fails before it creates Xberg roles when it cannot prepare the extensions.

For AWS RDS, set `PGHOST` to the RDS endpoint and `POSTGRES_USER` to the instance master user. For RDS runtime connections, combine AWS's RDS CA bundle with the Pro image's public roots and mount it with `SSL_CERT_FILE`. For Cloud SQL, set them to the Auth Proxy endpoint and the database administrator; see [Cloud SQL](/operate/cloud-sql/).

Set the connection details and the eight role passwords, then run the bootstrap. Generate each password as a distinct random value, for example with `openssl rand -hex 24`, and store it in your secret manager. The script puts passwords into connection URLs, so percent-encode an administrator password that holds characters such as `@`, `/` or `#`:

```shell
export PGHOST=postgres.example.com
export PGPORT=5432
export POSTGRES_DB=xberg
export POSTGRES_USER=postgres_admin
export POSTGRES_PASSWORD=REPLACE_WITH_ADMINISTRATOR_PASSWORD
export PGPASSWORD="$POSTGRES_PASSWORD"
export POSTGRES_APPLICATION_PASSWORD=REPLACE_WITH_APPLICATION_PASSWORD
export POSTGRES_MAINTENANCE_PASSWORD=REPLACE_WITH_MAINTENANCE_PASSWORD
export POSTGRES_SCHEMA_OWNER_PASSWORD=REPLACE_WITH_SCHEMA_OWNER_PASSWORD
export POSTGRES_MIGRATION_PASSWORD=REPLACE_WITH_SCHEMA_MIGRATOR_PASSWORD
export POSTGRES_ROLE_ADMIN_PASSWORD=REPLACE_WITH_ROLE_ADMIN_PASSWORD
export POSTGRES_INDEX_WORKER_PASSWORD=REPLACE_WITH_VECTOR_INDEX_WORKER_PASSWORD
export POSTGRES_VECTOR_BROKER_PASSWORD=REPLACE_WITH_VECTOR_BROKER_PASSWORD
export POSTGRES_PHYSICAL_MIGRATION_PASSWORD=REPLACE_WITH_PHYSICAL_MIGRATION_PASSWORD
export PRO_DB_BOOTSTRAP_MODE=standard
export PRO_DB_BOOTSTRAP_PHASE=all
export PRO_DB_INITIALIZE_SCHEMA=true
export PRO_DB_DEFER_CLAIMS_ENABLE=true
export MIGRATION_PLAN_DATABASE=xberg_schema_plan
export PLANNING_DATABASE_BOOTSTRAP=true
export PLANNING_EXTENSIONS_FILE="$PRO_CHART_DIR/charts/_distribution/files/extensions-prepare.sql"
export DATABASE_URL="postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${PGHOST}:${PGPORT}/${POSTGRES_DB}"
export MIGRATION_DATABASE_URL="postgresql://xberg_schema_migrator:${POSTGRES_MIGRATION_PASSWORD}@${PGHOST}:${PGPORT}/${POSTGRES_DB}"
export SCHEMA_DIRECTORY="$PRO_CHART_DIR/charts/_distribution/files"
sh "$PRO_CHART_DIR/charts/_distribution/files/pro-db-bootstrap.sh"
sh "$PRO_CHART_DIR/charts/_distribution/files/prepare-schema-planning-database.sh"
```

The bootstrap also creates the separate planning database named in `MIGRATION_PLAN_DATABASE`, which Helm uses to compute schema changes. The last command validates the result, and on self-managed PostgreSQL it creates the database.

Run this procedure on an empty database only. If it was interrupted, rerun the same command with the same administrator and role credentials. It validates the existing roles and schema, then resumes without recreating tables or data, and it rejects unknown or incomplete schemas before any repair. For an established installation, use [Upgrades and migrations](/operate/upgrades/) instead.

Never give administrator, schema-owner or physical-migration credentials to runtime pods. Treat the maintenance and administrator credentials as administrative credentials.

**Check.** Both scripts finish without an error message, and the application login connects:

```shell
PGPASSWORD="$POSTGRES_APPLICATION_PASSWORD" \
  psql -h "$PGHOST" -p "$PGPORT" -U xberg_app -d "$POSTGRES_DB" -c 'SELECT current_user'
```

`psql` prints `xberg_app`. If a script fails, read its last message. It names the missing capability or extension.

## Secrets

Create the namespace and the seven Secrets that the example values reference. Percent-encode passwords inside database URLs, and replace every placeholder with the value it names. Run the snippet in Bash or Zsh:

```bash
kubectl create namespace xberg-pro
database_suffix='@postgres.example.com:5432/xberg'
application_url="postgresql://xberg_app:REPLACE_APPLICATION_PASSWORD${database_suffix}"
maintenance_url="postgresql://xberg_maintenance_login:REPLACE_MAINTENANCE_PASSWORD${database_suffix}"
migration_url="postgresql://xberg_schema_migrator:REPLACE_SCHEMA_MIGRATOR_PASSWORD${database_suffix}"
role_admin_url="postgresql://xberg_role_admin:REPLACE_WITH_ROLE_ADMIN_PASSWORD${database_suffix}"
worker_url="postgresql://xberg_index_worker_login:REPLACE_VECTOR_INDEX_WORKER_PASSWORD${database_suffix}"
broker_url="postgresql://xberg_vector_index_broker_login:REPLACE_VECTOR_BROKER_PASSWORD${database_suffix}"
physical_url="postgresql://xberg_physical_migration_login:REPLACE_PHYSICAL_MIGRATION_PASSWORD${database_suffix}"
license_file='REPLACE_WITH_LICENSE_FILE_PATH'
kubectl -n xberg-pro create secret generic xberg-pro-secrets \
  --from-literal=DATABASE_URL="$application_url" \
  --from-literal=MAINTENANCE_DATABASE_URL="$maintenance_url" \
  --from-literal=JWT_SECRET='REPLACE_WITH_RANDOM_SESSION_SECRET' \
  --from-literal=XBERG_ADMIN_KEY='REPLACE_WITH_RANDOM_ADMIN_API_KEY' \
  --from-file=XBERG_LICENSE_KEY=<(tr -d '\r\n' < "$license_file")
kubectl -n xberg-pro create secret generic xberg-pro-schema-migrator \
  --from-literal=DATABASE_URL="$migration_url"
kubectl -n xberg-pro create secret generic xberg-pro-role-admin \
  --from-literal=ROLE_ADMIN_DATABASE_URL="$role_admin_url"
kubectl -n xberg-pro create secret generic xberg-pro-vector-index-worker \
  --from-literal=DATABASE_URL="$worker_url"
kubectl -n xberg-pro create secret generic xberg-pro-vector-index-broker \
  --from-literal=DATABASE_URL="$broker_url"
kubectl -n xberg-pro create secret generic xberg-pro-vector-index-physical-migration \
  --from-literal=DATABASE_URL="$physical_url"
kubectl -n xberg-pro create secret tls pro-tls \
  --cert=REPLACE_WITH_CERTIFICATE_PATH --key=REPLACE_WITH_PRIVATE_KEY_PATH
```

The license-file substitution removes CR and LF bytes that text files may end with. Pro requires the exact token without a trailing newline, and the token never appears in a command argument. Remember `XBERG_ADMIN_KEY`: you use it in [the last step](#create-a-project-and-an-api-key).

The TLS Secret is unnecessary when `ingress.enabled=false` or your ingress controller issues the certificate.

For any [source connector](/guides/source-connectors/), add both `INTEGRATION_KEK` and `INTEGRATION_STATE_SECRET` to `xberg-pro-secrets`. Each must be the base64 encoding of 32 random bytes. Without them the integration hub answers `503`, and Pro refuses a configuration that contains only one of them. Back up both and keep them across upgrades: stored credentials need the same `INTEGRATION_KEK` to decrypt.

**Check.** All seven Secrets exist:

```shell
kubectl -n xberg-pro get secrets
```

The list shows `xberg-pro-secrets`, `xberg-pro-schema-migrator`, `xberg-pro-role-admin`, `xberg-pro-vector-index-worker`, `xberg-pro-vector-index-broker`, `xberg-pro-vector-index-physical-migration` and `pro-tls`.

## Configuration

Edit `$PRO_VALUES_FILE`, which you copied from the chart in step 1; the example below matches it. Replace the hostnames, OIDC settings, administrator addresses, TLS Secret name and PostgreSQL CIDR. The example names every Secret the chart reads, so keep its Secret keys complete.

```yaml title="pro-values.yaml"
imagePullSecrets: []

secrets:
  name: xberg-pro-secrets

maintenance:
  databaseUrlSecret:
    name: xberg-pro-secrets
    key: MAINTENANCE_DATABASE_URL

vectorIndexWorker:
  databaseUrlSecret:
    name: xberg-pro-vector-index-worker
    key: DATABASE_URL
  brokerDatabaseUrlSecret:
    name: xberg-pro-vector-index-broker
    key: DATABASE_URL
  physicalMigrationDatabaseUrlSecret:
    name: xberg-pro-vector-index-physical-migration
    key: DATABASE_URL

migrations:
  planningDatabaseBootstrap: false
  databaseUrlSecret:
    name: xberg-pro-schema-migrator
    key: DATABASE_URL
  roleAdminDatabaseUrlSecret:
    name: xberg-pro-role-admin
    key: ROLE_ADMIN_DATABASE_URL

configMap:
  FRONTEND_BASE_URL: https://pro.example.com
  PRO_PUBLIC_API_URL: https://pro.example.com
  OAUTH_CALLBACK_BASE_URL: https://pro.example.com
  OIDC_ISSUER_URL: https://issuer.example.com
  OIDC_AUDIENCE: xberg-pro
  OIDC_JWKS_URI: https://issuer.example.com/.well-known/jwks.json
  NEXT_PUBLIC_OIDC_ISSUER_URL: https://issuer.example.com
  NEXT_PUBLIC_OIDC_CLIENT_ID: xberg-dashboard
  NEXT_PUBLIC_OIDC_REDIRECT_URI: https://pro.example.com/auth/callback
  PRO_ALLOWED_EMAIL_DOMAINS: example.com
  PRO_ADMIN_EMAILS: admin@example.com

ingress:
  enabled: true
  className: nginx
  hosts:
    - pro.example.com
  tls:
    - secretName: pro-tls
      hosts:
        - pro.example.com

networkPolicy:
  enabled: true
  ingressControllerNamespace: ingress-nginx
  postgresCidrs:
    - 10.20.0.0/24

persistence:
  claimTemplateMode: fresh
```

`persistence.claimTemplateMode: fresh` fits a new release. GitOps reconciliation must use `existing` and the installed request; see [Persistent volume](#persistent-volume).

OIDC needs two sets of keys:

- Pro verifies tokens with `OIDC_ISSUER_URL`, `OIDC_AUDIENCE` and `OIDC_JWKS_URI`.
- The web console starts the sign-in in the browser with `NEXT_PUBLIC_OIDC_ISSUER_URL`, `NEXT_PUBLIC_OIDC_CLIENT_ID` and `NEXT_PUBLIC_OIDC_REDIRECT_URI`.

With only the first set, Pro accepts tokens but the sign-in page refuses to start.

### Network policies

With `networkPolicy.enabled: true`, the chart restricts pod traffic:

- For PostgreSQL in the same cluster, set `networkPolicy.postgresNamespace` to its namespace and remove `networkPolicy.postgresCidrs`.
- For PostgreSQL outside the cluster, set `networkPolicy.postgresCidrs` to its reachable CIDRs.
- Add other destinations, such as a private object store, under `networkPolicy.extraEgress`.
- Crawling and webhook delivery reach the public web on the ports in `networkPolicy.publicEgressPorts`, which holds 80 and 443. A crawl seed or webhook receiver on any other port needs its own `extraEgress` rule, or the request times out with no message that names the policy.
- Set `configMap.OTEL_EXPORTER_OTLP_ENDPOINT` only for an in-cluster collector, then set `networkPolicy.otlpNamespace` and `networkPolicy.otlpPort` to match it. Admit an external collector through `extraEgress`.

The migration hooks call the Kubernetes API, and the chart policy leaves their pods out so they can reach it. A policy of your own that selects every pod in the namespace selects the hooks again. It must then admit the exact Kubernetes API destination CIDRs and TCP ports your cluster enforces after Service address translation, or the hooks fail on a deadline. Do not open all private ranges.

### Authentication

To turn authentication off for an evaluation, set `configMap.PRO_AUTH_MODE: "disabled"`. The UI and API then use a persisted local workspace without OAuth, login or an API key.

- Omit `JWT_SECRET` and `XBERG_ADMIN_KEY` from the runtime Secret and clear the OIDC values.
- The database Secrets stay required.
- Anyone who can reach the service can use this workspace, so restrict network access.

The default is `required`.

### Storage

The default filesystem storage uses the `/data` volume. For object storage, set `configMap.STORAGE_PROVIDER` and `configMap.STORAGE_BUCKET`:

- GCS supports workload identity.
- S3 uses the default AWS credential chain, including EKS Pod Identity and IRSA; see [AWS storage](/operate/aws-storage/). For explicit credentials, set `S3_ACCESS_KEY_ID` and `S3_SECRET_ACCESS_KEY` together in `xberg-pro-secrets`, plus `S3_SESSION_TOKEN` for temporary credentials.
- For Azure, add `AZURE_STORAGE_ACCOUNT` and `AZURE_STORAGE_ACCESS_KEY` to that Secret.

Keep `configMap.PRO_PUBLIC_API_URL` set to the externally reachable HTTP(S) origin for every storage provider. Upload capabilities are one-use PUT URLs on Pro, and an unset origin makes presign return `503`.

Route `/v1/uploads/local` directly to Pro and allow request bodies up to `PRO_MAX_UPLOAD_BYTES` at your ingress. The included standard, GKE and Istio routes do this. A customer-managed proxy needs the same rule.

Pro keeps minimal cleanup records for uploads whose writers cannot be confirmed finished. Monitor `pro_upload_retained_unknown_writers` and `pro_upload_oldest_unknown_writer_age_seconds` on `/metrics`. Both are gauges without project labels.

The count can stay above zero after an upgrade. Investigate sustained growth, or an age beyond what you expect, for writer disconnects and cleanup failures. Do not delete these records or treat URL expiry or lifecycle rules as proof that a writer finished.

### Persistent volume

The default 100 GiB claim reserves about 20 GiB for model and result caches, including the 10 GiB `configMap.CACHE_MAX_BYTES` ceiling. Accepted documents and results are retained with the corpus, and upload cleanup only removes expired staging data. Set `persistence.size` above 100 GiB when the corpus needs more than the remaining 80 GiB or so.

`persistence.size` applies to fresh claims only. Kubernetes does not resize an existing claim when you change this value, and the StatefulSet claim template is immutable. Set `persistence.claimTemplateMode: fresh` only while creating a release. A live `helm upgrade` preserves the installed claim template automatically.

Argo CD, GitOps and other renderers that cannot read the cluster cannot see the installed template. Use `fresh` for the initial sync. Before the next sync, capture the installed template as a values file and include that file in every later render:

```shell
export RELEASE=xberg-pro
export NAMESPACE=xberg-pro
kubectl -n "$NAMESPACE" get statefulset \
  -l "app.kubernetes.io/name=pro,app.kubernetes.io/instance=$RELEASE" -o json |
  jq -e '
    [.items[].spec.volumeClaimTemplates[] | select(.metadata.name == "data")] |
    if length != 1 then error("exactly one installed data template is required") else
    {persistence: {claimTemplateMode: "existing", existingClaimTemplate: {
      metadata: .[0].metadata,
      spec: .[0].spec
    }}} end' > pro-existing-claim.json
```

Keep this captured template unchanged, even after you expand the claim. The optional `persistence.existingClaimTemplateSize` must match the captured request. Do not delete the StatefulSet or the claim to bypass an immutable-template error.

To grow the volume, expand the claim directly:

```shell
STATEFULSET="$(kubectl -n "$NAMESPACE" get statefulset \
  -l "app.kubernetes.io/name=pro,app.kubernetes.io/instance=$RELEASE" \
  -o jsonpath='{.items[0].metadata.name}')"
test -n "$STATEFULSET"
DATA_PVC="data-${STATEFULSET}-0"
STORAGE_CLASS="$(kubectl -n "$NAMESPACE" get pvc "$DATA_PVC" -o jsonpath='{.spec.storageClassName}')"
test "$(kubectl get storageclass "$STORAGE_CLASS" -o jsonpath='{.allowVolumeExpansion}')" = true
kubectl -n "$NAMESPACE" patch pvc "$DATA_PVC" --type merge \
  -p '{"spec":{"resources":{"requests":{"storage":"200Gi"}}}}'
kubectl -n "$NAMESPACE" wait pvc "$DATA_PVC" \
  --for=jsonpath='{.status.capacity.storage}'=200Gi --timeout=10m
```

Replace `200Gi` with the new size. When `allowVolumeExpansion` is not `true`, follow your storage provider's data migration procedure to a larger claim. Do not delete the existing claim.

### Memory

The chart requests 16 GiB of memory and limits it to 24 GiB, which fits `PRO_MAX_CONCURRENCY` of 4 with the RAG models loaded. Size `resources.limits.memory` from the models you use and the number of concurrent documents.

Large multi-page documents can use around 1 GiB of working memory each, on top of the models. `PRO_ENGINE_MAX_THREADS` sets the shared extraction thread budget, and peak memory grows with it on multi-page scans, so raise the memory limit when you raise it. See [Pro configuration](/reference/pro-configuration/#tuning).

Pro keeps two embedding engines and two reranker engines resident by default. Raise `configMap.XBERG_EMBEDDING_ENGINE_CACHE_MAX_RESIDENT` and `configMap.XBERG_RERANKER_ENGINE_CACHE_MAX_RESIDENT` to retain more. Eviction is least recently used, and an active request can keep an evicted engine alive until it finishes, so the count is not a hard memory ceiling.

Set each bound at least as high as the number of collection presets used at the same time, or alternating requests rebuild engines after eviction. Recurring RAG warmup is off by default, because warming more presets than the bound would rebuild and evict them every 15 minutes.

### Migration safety flags

Keep `migrations.allowDestructive`, `migrations.allowLocking` and `migrations.allowDataRepair` set to `false` unless a reviewed, coordinated schema change or data repair needs them. The extracted `$PRO_CHART_DIR/values.yaml` lists the complete value surface, and [Pro configuration](/reference/pro-configuration/) lists every environment variable.

**Check.** The values render without errors:

```shell
helm lint --strict "$PRO_CHART_DIR" -f "$PRO_VALUES_FILE"
helm template xberg-pro "$PRO_CHART_DIR" -n xberg-pro -f "$PRO_VALUES_FILE" >/dev/null && echo OK
```

`helm lint` reports `0 chart(s) failed`, and the second command prints `OK`. An error that names a missing Secret or value tells you which entry to fix.

## Install

Install the chart. The command waits for the migration hooks and the StatefulSet to finish, and allows 20 minutes:

```shell
helm install xberg-pro "$PRO_CHART_DIR" \
  -n xberg-pro -f "$PRO_VALUES_FILE" \
  --wait --timeout 20m
```

**Check.** Helm reports the release as deployed:

```shell
helm status xberg-pro -n xberg-pro | grep -E '^STATUS'
```

The output is `STATUS: deployed`. If the install stops with `Job Failed` for a migration hook, see [Troubleshooting](#troubleshooting).

## Verification

Wait for the rollout, run the chart tests and forward the service ports:

```shell
kubectl -n xberg-pro rollout status statefulset/xberg-pro --timeout=10m
kubectl -n xberg-pro get pods,services,ingresses
helm test xberg-pro -n xberg-pro --logs
kubectl -n xberg-pro port-forward service/xberg-pro 8080:8080 3000:3000
```

In a second terminal, while the port-forward runs:

```shell
curl --fail http://127.0.0.1:8080/healthz
curl --fail http://127.0.0.1:8080/readyz
```

`/healthz` proves the process is alive. `/readyz` also verifies the database identities and the object store. `helm test` ends with `Phase: Succeeded`.

Open `http://127.0.0.1:3000` to check that the web console sign-in page loads. OIDC sign-in needs the configured public origin and the registered redirect URI, so use the public URL for an authenticated test.

## Create a project and an API key

Pro keeps work in projects, and API keys belong to a project. With the port-forward still running, use the `XBERG_ADMIN_KEY` you put in `xberg-pro-secrets`:

```shell
export XBERG_URL=http://127.0.0.1:8080
export XBERG_ADMIN_KEY=REPLACE_WITH_THE_ADMIN_KEY_FROM_THE_SECRET

export PROJECT_ID=$(curl -sX POST "$XBERG_URL/v1/projects" \
  -H "Authorization: Bearer $XBERG_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Documents", "slug": "documents"}' | jq -r .id)

export XBERG_API_KEY=$(curl -sX POST "$XBERG_URL/v1/projects/$PROJECT_ID/api-keys" \
  -H "Authorization: Bearer $XBERG_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "ingest-service"}' | jq -r .key)
```

The `key` field is the full plaintext key and appears only once. Store it in your secret manager. See [Projects and API keys](/guides/projects-and-api-keys/).

**Check.** The key authenticates:

```shell
curl --fail -H "Authorization: Bearer $XBERG_API_KEY" "$XBERG_URL/v1/usage"
```

The response is a JSON usage report. Continue with the [quickstart](/start/quickstart/).

## Troubleshooting

When `helm install` or `helm upgrade` stops with `Job Failed` for a migration hook, read the hook's pod first:

```shell
kubectl -n xberg-pro describe pod -l job-name=xberg-pro-migration-artifact-preflight
kubectl -n xberg-pro get events --sort-by=.lastTimestamp | grep -i -E 'pull|deadline'
```

An image pull failure is the first cause to check. The pod shows `ImagePullBackOff` with the image name, and the events carry the registry response, for example `401 Unauthorized`. Confirm the image reference and anonymous pull access for the public defaults. For a private mirror, configure its credentials in `imagePullSecrets` and run the install again.

The first hook, `xberg-pro-migration-artifact-preflight`, pulls the migration image. The next one, `xberg-pro-postgres-version`, fails with `PostgreSQL 18 or newer is required` when the database is older:

```shell
kubectl -n xberg-pro logs job/xberg-pro-postgres-version
```

For another hook, replace the Job name with the one from the Helm message.

## If the migration hook fails

A migration hook that fails for a reason other than an image pull leaves Pro stopped. This is intended: the chart keeps the workload down and records its replica count for a corrected retry.

Symptoms:

- `helm install` or `helm upgrade` ends with `Job Failed` for a `maintenance`, `role` or `schema` hook, and the pod is not in `ImagePullBackOff`.
- A retry after you changed the chart or values is refused by the maintenance hook.
- Pro pods stay at zero replicas after the command returns.

Collect this before you contact support:

```shell
helm history xberg-pro -n xberg-pro
helm get hooks xberg-pro -n xberg-pro > hooks.yaml
kubectl -n xberg-pro get jobs,pods
kubectl -n xberg-pro logs job/REPLACE_WITH_FAILED_JOB_NAME > hook.log
kubectl -n xberg-pro get events --sort-by=.lastTimestamp > events.log
```

Also note the chart version, the target chart version for an upgrade, and your values file with secrets removed.

Then:

1. Stop every reconciler of the release. Suspend Argo CD automated sync, and do not run `helm upgrade`.
2. Do not change the chart or the values, and do not run SQL against the database to clear the failure.
3. Contact [support](/more/support/) with the collected files. Support validates the database phase and gives a recovery plan for your version.

## Migration modes

`migrations.mode` defaults to `maintenance`. It quiesces the workload and runs the role-contract and restoration hooks around each schema change. Pro is unavailable during that interval.

`online` renders one restricted schema runner instead and does not stop workloads. It accepts only a converged no-op today, and a nonempty plan fails before it changes the database. Use `maintenance` for every upgrade.

When an installation already has a fleet control record, maintenance needs two values:

- `migrations.maintenanceOperationId`, a UUID that identifies the operation.
- `migrations.maintenanceExpectedEpoch`, which must match the observed control epoch.

A failed operation keeps its fence until it is recovered, and a different operation cannot take over implicitly. Support handles that recovery; see [If the migration hook fails](#if-the-migration-hook-fails). One case has a documented procedure: chart 0.8.16 and later can replace a failed upgrade to Pro 0.8.12 through `migrations.maintenanceRecovery`, as described under "Migration modes" in the chart's `charts/_distribution/README.md`. Migration hooks require the `READ COMMITTED` transaction default.

An installation from before chart 0.7 has no initialized schema bridge, so its first upgrade needs a one-time bootstrap. Contact [support](/more/support/) before that upgrade. Other version-specific preparation, including SQL supplements for older bootstraps, is in [Upgrades and migrations](/operate/upgrades/).

## Run Pro with multiple replicas

Set `deployment.mode=replicated` to run 2 to 32 Pro replicas per generation on distinct nodes. Replicas share an external PostgreSQL service and object storage, require API authentication, and use `persistence.enabled=false` on generation releases. Pin the platform image manifest and match its architecture in `nodeSelector`.

Choose the profile that fits your workload:

| Profile                    | Requirements                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Standard native GitOps     | Set `dataPolicy: standard`, `deployment.adapter: native`, `deployment.nativeGitOps.enabled: true` and `deployment.storageWriteProtocol: 2`. RAG and Auto-Tune can remain enabled with the appropriate license entitlements. Follow the native GitOps guide in the [chart archive](/operate/helm-distribution/) for storage requirements and rollout instructions. |
| Restricted extraction-only | Set `dataPolicy: extraction_only` and disable RAG, Auto-Tune and extraction cache reuse. Use shared AWS S3, Google Cloud Storage or Azure Blob.                                                                                                                                                                                                                   |

For the restricted extraction-only profile, set `migrations.enabled=false` on generation releases and plan database maintenance at installation scope. Verify connection draining on your layer-7 upstream before setting `deployment.traffic.connectionDrainingConfirmed=true`.

To deploy the restricted profile:

1. Register the installation, qualify cross-Pod storage, admit the generation and verify serving readiness with the [deployment operator](/operate/deployment-operator/) before you route traffic.
2. On native Kubernetes, set `deployment.adapter=native` and install each immutable generation as its own Helm release, with the registered installation and generation IDs, the storage namespace identity and the configuration and policy digests.
3. With a separately installed Argo Rollouts controller, set `deployment.adapter=argo-rollouts` and `deployment.argo.publishOnly=true` instead. The chart publishes the desired generation, and the installation operator creates the Rollout and manages the public Service.

An existing filesystem-backed singleton stays a singleton on upgrade. Plan a separate move to shared storage and a verified Service handoff before you route traffic to a replicated generation. Replicated deployments exclude PVC-backed models and arbitrary sidecar or service-account token injection. EKS Pod Identity and IRSA credentials work through the AWS storage profile.

The authenticated request rate limit is local to each serving pod. See [HTTP timeouts and rate limits](/reference/pro-configuration/#http-timeouts-and-rate-limits) when sizing the limit for replica loss.

## Clean up abandoned S3 inputs

On a replicated generation that uses the installation's registered, versioned AWS S3 namespace, Pro can delete extraction inputs that were uploaded but never attached to a job. The cleanup is off. To enable it:

1. Upgrade the schema and every application and maintenance binary that can start against the installation, rollback candidates included. Older binaries reject the expanded maintenance privileges.
2. With the cleanup still disabled, set `migrations.inputS3CleanupGrants: grant` for one maintenance release. For a database you manage yourself, run the maintenance grant phase with `PRO_INPUT_S3_CLEANUP_GRANTS=grant`. Then return the chart value to `verify`.
3. Give the runtime identity `s3:DeleteObjectVersion` on the installation's `documents/` prefix under the storage root.
4. Set `configMap.PRO_INPUT_S3_CLEANUP_ENABLED: "true"` on the admitted generation. Pro refuses to start with the cleanup enabled when the maintenance login lacks the grants.

Before you roll back to an older binary, disable the cleanup and let it drain. Then run the maintenance grant phase with `migrations.inputS3CleanupGrants: revoke` (or `PRO_INPUT_S3_CLEANUP_GRANTS=revoke`) and confirm that the grants are gone.

A failed or interrupted delete keeps the staging credit held for a later retry. Each replica reports its own events on the metrics endpoint:

| Metric                                                                  | Meaning                                                                                            |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `pro_abandoned_s3_input_cleanup_candidate_events_total`                 | Candidate events by outcome: `started`, `acknowledged`, `not_authorized`, `unconfirmed`, `failed`. |
| `pro_abandoned_s3_input_cleanup_sweep_events_total`                     | Discovery sweeps: `completed`, `not_authorized`, `failed`.                                         |
| `pro_abandoned_s3_input_cleanup_last_completed_sweep_timestamp_seconds` | When an authorized replica last finished a scan. Absent until the first sweep completes.           |

A completed sweep does not mean every delete finished, so read the sweep timestamp next to the candidate outcomes. A preview or fenced replica can report `not_authorized` while another replica keeps processing. For the database-side census and reconciliation procedures, contact [support](/more/support/).

## Private MCP listener

The chart can start a private MCP listener on loopback for local clients. It is off by default. See [Private MCP listener](/guides/mcp/).
