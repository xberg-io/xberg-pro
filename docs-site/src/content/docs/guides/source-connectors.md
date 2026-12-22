---
title: Source connectors
description: Ingest documents from cloud drives, object stores and SFTP with encrypted credentials and scheduled, resumable synchronization.
sidebar:
  order: 2
---

**Available in:** Pro, Enterprise

Source connectors ingest documents from cloud drives, object stores and SFTP, so your application never holds the provider credentials.

You create an integration, connect it, and either pull documents on demand or let Xberg synchronize it on a schedule. Credentials are encrypted at rest with AES-256-GCM and read routes never return them.

## Supported sources

| Kind         | Source               | Authentication                         |
| ------------ | -------------------- | -------------------------------------- |
| `s3`         | Amazon S3            | `static`                               |
| `gcs`        | Google Cloud Storage | `static`                               |
| `azure_blob` | Azure Blob Storage   | `static`                               |
| `sftp`       | SFTP server          | `static`, password                     |
| `gdrive`     | Google Drive         | `oauth2`                               |
| `dropbox`    | Dropbox              | `oauth2`                               |
| `onedrive`   | Microsoft OneDrive   | `oauth2`                               |
| `sharepoint` | Microsoft SharePoint | `oauth2`                               |
| `notion`     | Notion               | `api_key` (internal integration token) |
| `confluence` | Confluence           | `static`                               |

Scheduled synchronization covers the object stores, Dropbox, OneDrive, SharePoint and SFTP. Google Drive, Notion and Confluence serve on-demand listing and ingestion by reference only. Other providers are not available.

## Enable the integration hub

The hub encrypts credentials with a key you control. On Pro, set both of these on the container, each to the base64 encoding of 32 random bytes:

```shell
export INTEGRATION_KEK=$(openssl rand -base64 32)
export INTEGRATION_STATE_SECRET=$(openssl rand -base64 32)
```

Pro refuses to start with only one of them. With both unset, the hub is disabled: on Pro, storing credentials and connecting an OAuth source answer `503`, while the rest of the service runs normally. Back up both values: losing `INTEGRATION_KEK` makes stored credentials unreadable. To rotate the key, set the outgoing key as `INTEGRATION_KEK_PREVIOUS` and the new one as `INTEGRATION_KEK`; credentials stay readable while a background sweep re-wraps them. Remove `INTEGRATION_KEK_PREVIOUS` after the sweep completes.

On Enterprise, set `INTEGRATION_KEK` on the backend, `worker` and `workerGpu`, and `INTEGRATION_STATE_SECRET` on the backend, from a Secret through `extraEnv`.

OAuth sources also need `OAUTH_CALLBACK_BASE_URL` (your public API origin) and `FRONTEND_BASE_URL`. Register `<OAUTH_CALLBACK_BASE_URL>/v1/oauth/callback` as an exact redirect URI at the provider.

## Create an integration

Managing integrations on Pro, including browsing their documents, needs a project owner's session token or the instance admin key. A project API key gets `403`. `$MANAGEMENT_TOKEN` below stands for that credential; on Enterprise it can also be the project owner's API key.

Object stores take their provider credentials in a `credentials` object, which is encrypted before it is stored, and non-secret settings in `config`:

| Kind         | Required `config`         | Optional `config` | Required `credentials`                          | Optional `credentials` |
| ------------ | ------------------------- | ----------------- | ----------------------------------------------- | ---------------------- |
| `s3`         | `bucket`, `region`        | `root`            | `access_key_id`, `secret_access_key`            | `session_token`        |
| `gcs`        | `bucket`                  | `root`            | `credential` (service-account JSON as a string) | none                   |
| `azure_blob` | `bucket` (container name) | `root`            | `account_name`, `account_key`                   | none                   |

Custom endpoints are not accepted. Apart from the [keyless sources](#keyless-gcs-and-azure-blob-sources-on-pro) that an operator grants on Pro, every integration carries project-scoped credentials and cannot inherit the service's own cloud identity.

Notion takes `credentials.access_token`. Confluence takes `credentials.site_url` (an `https://<tenant>.atlassian.net` origin), `email` and `api_token`.

```bash
curl -X POST "$XBERG_URL/v1/projects/$PROJECT_ID/integrations" \
  -H "Authorization: Bearer $MANAGEMENT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Document archive",
    "kind": "s3",
    "auth_type": "static",
    "config": { "bucket": "customer-documents", "region": "eu-central-1", "root": "incoming" },
    "credentials": { "access_key_id": "REPLACE_WITH_KEY_ID", "secret_access_key": "REPLACE_WITH_SECRET" }
  }'
```

`GET` on the same path lists integrations, and `GET` and `DELETE` on `/v1/projects/{project_id}/integrations/{iid}` read and remove one.

## Connect an OAuth source

OAuth sources need a client application at the provider. Create the integration with `auth_type: "oauth2"` and the application's client credentials:

- **Pro:** put `client_id` and `client_secret` in `credentials`. For Google Drive, also set `config.provider` to `google_drive`.
- **Enterprise:** send `provider`, `client_id` and `client_secret` as top-level fields. `provider` is `google_drive` for Google Drive, and matches `kind` for Dropbox, OneDrive and SharePoint.

Then start the flow:

```bash
curl -X POST "$XBERG_URL/v1/projects/$PROJECT_ID/integrations/$INTEGRATION_ID/connect" \
  -H "Authorization: Bearer $MANAGEMENT_TOKEN"
```

Open the returned authorization URL in a browser and complete the consent. Xberg stores the tokens encrypted and rotates refresh tokens automatically. `POST .../disconnect` revokes the connection.

- **Dropbox.** Create a scoped app with `files.metadata.read` and `files.content.read`. An optional `config.path` limits discovery to one absolute path; omit it to scan the connected root.
- **OneDrive.** Use delegated `Files.read` plus `offline_access` in a Microsoft identity-platform application, with an empty `config`.
- **SharePoint.** Use the same delegated permissions and set `config.site_id` to the Graph site identifier.

Downloads from OneDrive, SharePoint and Dropbox are limited to 100 MiB and stay on the provider's own hosts. Redirects follow only SSRF-validated destinations.

## Keyless GCS and Azure Blob sources on Pro

A Pro operator can let a project read a bucket or container with the deployment's workload identity. Create the integration with `auth_type: "none"` and no `credentials`. Without a matching operator grant the request gets `403`.

| Kind         | `config`                                                  | Operator settings                                                                                 |
| ------------ | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `gcs`        | `workload_identity: true`, `bucket`, `root`               | `PRO_GCS_WORKLOAD_IDENTITY_SOURCES`: JSON array of `project_id`, `bucket`, `root`                 |
| `azure_blob` | `workload_identity: true`, `account`, `container`, `root` | `PRO_AZURE_WORKLOAD_IDENTITY_SOURCES`, `PRO_AZURE_SOURCE_TENANT_ID`, `PRO_AZURE_SOURCE_CLIENT_ID` |

Each Azure grant also names `project_id`, `tenant_id`, `client_id`, `account`, `container` and `root`. Keyless Azure sources need a native GitOps, standard-policy Pro release with Azure Blob workload identity for its own storage, scheduled synchronization and `PRO_INPUT_AZURE_CLEANUP_ENABLED=true`. The source identity must differ from the storage identity and needs only read access to a versioned container.

## SFTP

The SFTP connector uses password authentication, inventories regular files recursively and takes part in synchronization. Create the integration with `kind: "sftp"`, `auth_type: "static"` and sealed `username` and `password` credentials. Its `config` holds the non-secret settings:

```json
{
  "host": "files.example.com",
  "port": 22,
  "root": "/incoming",
  "host_key_sha256": "SHA256:<OpenSSH SHA-256 fingerprint>"
}
```

- `host:port` must exactly match one comma-separated entry of the operator-owned `SFTP_HOST_ALLOWLIST` variable. Suffix and wildcard matches are rejected, and an empty list refuses every SFTP integration.
- DNS resolves once per connection and the SSH transport connects to that address.
- The handshake must present the configured SHA-256 host-key fingerprint. Compare it through a trusted channel: `ssh-keyscan files.example.com | ssh-keygen -lf - -E sha256`.
- Discovery skips symlinks. A direct fetch may follow a symlink whose resolved target stays under `root`.
- Downloads are capped at 100 MiB. Operations time out at 8 seconds, a full inventory at 120 seconds and a fetch at 45 seconds; the `SFTP_*_TIMEOUT_SECS` variables in [Pro configuration](/reference/pro-configuration/#timeouts-and-shutdown) change them.

SFTP v3 exposes no content ETag, so the connector derives a revision from the canonical path, size and second-resolution modification time. A file replaced with identical path, size and modification time looks unchanged, so preserve meaningful modification times. Files whose attributes omit size or modification time are rejected rather than given a synthetic revision.

With Kubernetes network policies enabled, add the SFTP destination CIDR and TCP port to the operator egress rules: `networkPolicy.extraEgress` for the Pro chart, and `backend.networkPolicy.extraEgress`, `worker.networkPolicy.extraEgress` and `workerGpu.networkPolicy.extraEgress` for Enterprise. On Enterprise, also set `SFTP_HOST_ALLOWLIST` in `backend.env`, `worker.env` and `workerGpu.env`.

## Browse and ingest documents

List what an integration can see, then submit documents by reference instead of uploading bytes:

```bash
curl "$XBERG_URL/v1/projects/$PROJECT_ID/integrations/$INTEGRATION_ID/documents" \
  -H "Authorization: Bearer $MANAGEMENT_TOKEN"
```

`POST /v1/extract` accepts an `integration` reference in a document entry in place of inline `data`; the two are mutually exclusive. A request takes at most 10 documents inline or by reference.

## Scheduled synchronization

Synchronization discovers new, changed and deleted documents on a schedule, and admits each new revision once as an extraction job. It is off by default and needs two steps.

1. Enable the scheduler on the deployment. On Pro, set `PRO_INTEGRATION_SYNC_ENABLED=true` and a stable `PRO_INTEGRATION_SYNC_CURSOR_KEY` (base64 of 32 random bytes), then restart. Keep the key in a Secret and reuse it across restarts, because it protects the stored sync cursors. On Enterprise, set `INTEGRATION_SYNC_ENABLED=true` and `INTEGRATION_SYNC_CURSOR_KEY` on the backend.
2. Opt each integration in:

   ```bash
   curl -X PUT "$XBERG_URL/v1/projects/$PROJECT_ID/integrations/$INTEGRATION_ID/sync" \
     -H "Authorization: Bearer $MANAGEMENT_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"enabled": true}'
   ```

   `GET` on the same path reports the effective state and interval.

Tune the scheduler with `PRO_INTEGRATION_SYNC_INTERVAL_SECS` (default 300), `_POLL_SECS`, `_LEASE_SECS`, `_CLAIM_LIMIT` and `_PAGE_LIMIT`; the ranges are in [Pro configuration](/reference/pro-configuration/#integration-sync). In replicated Pro, scheduled sync needs the standard data policy and versioned input cleanup (`PRO_INPUT_S3_CLEANUP_ENABLED`, `PRO_INPUT_GCS_CLEANUP_ENABLED` or `PRO_INPUT_AZURE_CLEANUP_ENABLED`).

Revisions are identified by the provider: the Graph `cTag` (with `eTag` as fallback) for Microsoft sources, the `rev` for Dropbox, and path, size and time for SFTP. A moved file keeps its identity where the provider offers a stable ID. A deletion is reconciled only after a complete scan finishes. Sync resumes from its encrypted cursor after a restart, and an expired provider cursor starts a replacement full scan.

On Pro, to send synchronized documents straight into a RAG collection, set the target with `PUT /v1/projects/{project_id}/integrations/{iid}/sync/rag-target`; see [Index S3 documents into RAG](#index-s3-documents-into-rag).

## Index S3 documents into RAG

On Pro, an S3 integration or a [keyless GCS or Azure Blob source](#keyless-gcs-and-azure-blob-sources-on-pro) can feed a RAG collection directly.

1. Enable RAG, enable scheduled synchronization and keep `PRO_INTEGRATION_SYNC_CURSOR_KEY` stable across restarts.
2. Enable RAG on the project and create a collection with managed local embeddings. See [RAG](/guides/rag/).
3. As the project owner or a system administrator (the instance admin key works), bind the collection:

   ```bash
   curl -X PUT "$XBERG_URL/v1/projects/$PROJECT_ID/integrations/$INTEGRATION_ID/sync/rag-target" \
     -H "Authorization: Bearer $MANAGEMENT_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"collection_id": "REPLACE_WITH_COLLECTION_UUID"}'
   ```

4. Opt the integration in with `PUT .../sync` as shown above.

The bind request is safe to retry. Each integration has one target collection, so create a new integration to use another. Binding makes every document that the integration's S3 credential can read searchable by users who can query the collection, so use a bucket or root prefix whose documents suit that audience.

A document is indexed after its discovery page commits. When a source object changes, the new extraction replaces the indexed document once it succeeds. A complete inventory removes documents whose objects disappeared, and deleting the integration removes the vectors it owns.

Connector extraction results on standalone Pro are unmanaged by default, so authorized users can still read the historical job results after the source object or the integration is gone. To limit that, set `PRO_CONNECTOR_RESULT_REMOVAL_GRACE_SECS` (0 to 315,360,000) on a standalone, standard-policy Pro. It applies to S3 connector results admitted after you set it:

- Public access to a result ends when the grace period after the removal expires. `0` hides the result as soon as the removal commits.
- The policy covers the result JSON, the page inventory and the page images. The bytes stay available for internal RAG indexing.
- If the same provider version reappears, access to that exact extraction returns, and the next removal starts a new grace period. Other historical versions keep their own periods.
- Unsetting the variable affects only future admissions. A binary from before this feature can reopen public access after a rollback, and a supporting binary enforces the stored policy again.

Upgrade the schema and the matching database grant tooling before you run the new binary. An older binary can keep processing jobs after the schema upgrade, but keep using the new grant tooling if you roll the binary back.

## Limits and errors

- `503` when you store credentials or connect a source on Pro means the integration hub is disabled. Set both `INTEGRATION_KEK` and `INTEGRATION_STATE_SECRET`.
- A `POST /v1/extract` request takes at most 10 documents, inline or by reference.
- Connector downloads are capped at 100 MiB.
- An SFTP integration is refused when `host:port` is not an exact entry of `SFTP_HOST_ALLOWLIST`, and its connection fails when the host-key fingerprint differs.
- Scheduled synchronization is off by default.

## Security

- Credentials and OAuth tokens never leave the encrypted store in plaintext.
- Stored credentials use envelope encryption: a data-encryption key wrapped by `INTEGRATION_KEK`.
- Creating, deleting and disconnecting an integration are written to the [audit log](/guides/audit-log/).
- Outbound requests to providers use a guarded HTTP client with connect, read and total timeouts (`SAFE_HTTP_*_TIMEOUT_SECS`).
