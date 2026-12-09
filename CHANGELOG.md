[0.14.3]

- Update langfuse 4.88.0 to 4.95.0. The update applies 16 PostgreSQL migrations (measured on a test install: 504 to 520): SCIM groups (new tables, and the
  two role assignment checks are replaced to allow a group as a principal), AI gateway groups, budgets, guardrail
  options, model access policies and an encryption key table, a billable units view value, and versioned dashboard
  widgets. One of them adds a "Default" model access policy, with an organisation wide assignment, for every
  organisation that has AI gateway connections; no existing row is changed or deleted. Another builds an index on
  dataset items without blocking writes (`CREATE INDEX CONCURRENTLY`), which can take a while on an install with a
  very large number of dataset items, and a third only changes autovacuum settings on that table. There is no new
  ClickHouse migration. Upstream edited the SQL of 48 existing ClickHouse migrations to wait for replicas between
  statements (#21153); an install that has already applied them does not run them again. Take a backup before
  updating, as for any langfuse update: the migrations are not reversible by the package. An in-place restore still
  does not roll ClickHouse back (see `docs/KNOWN-ISSUES.md`).
- Node.js 26.15.0 (upstream security release of 7 December 2026). Upstream's 4.95.0 images moved from Node 24 to
  Node 26 (#21344); the package follows, using the official nodejs.org build as one self-contained binary instead of
  upstream's Red Hat build with a shared library.
- Base image cloudron/base 6.0.2 (Ubuntu security updates).
- Security: the `hono` library, which upstream's web and worker use indirectly, is updated to 4.13.18, fixing four
  advisories in 4.13.16 (GHSA-92p4-j3wq-jmqx, GHSA-39q9-qp46-w8xg, GHSA-74fm-fwc7-3fwp, GHSA-h25j-2p75-qj33; #21162).
  Media that could run script is no longer linked from OCI storage (#20709), the profile picture is kept out of the
  session token (#21379), and media download links are signed with the bucket of the media row (#21430). Dependency
  updates include axios, undici, fast-xml-parser, dompurify and tar-fs (#21276, #21309, #21666, #21669, #21511, #21667).
- Interface changes: the classic navigation and the switch between it and the new navigation are removed, so everyone
  gets the new navigation (#20999). Where upstream's v4 beta is available, the unified trace and session view is now on
  by default for those who have both the redesigned session view and the session timeline turned on (#21159). The new
  dashboard editor is generally available (#21724), and SCIM groups (#19134), audit log download (#21418) and trace
  evaluations on self-hosted installs (#21672) are new.
- Observations API (`GET /api/public/v2/observations`): only the requested field groups are returned, so `latency` and
  `timeToFirstToken` now need `fields=metrics` (#21050). A request that names only unknown field groups gets the
  default fields (#21055). A slow search that has found nothing yet can return an empty page with a cursor instead of
  a timeout error; keep following the cursor (#21058). The `limit` of that endpoint must now be an integer (#21584).
  Prompts are limited in tags per prompt and labels per version (#21362).
- Data recorded from now on: metadata given as `false`, `0` or an empty string is kept instead of being stored as
  empty (#21037), and token counts sent over OpenTelemetry by Genkit and the AI SDK are no longer reduced twice for
  thinking and cached tokens, so their recorded usage and cost can differ from before (#21154).
- Also from upstream: a dataset item identifier or key containing a NUL byte is rejected with a validation error
  (#21163). Gateway members can no longer reset or override key budgets that an admin set (#21074). The AI gateway
  features in these notes need a separate gateway service, which is not part of this package.

[0.14.1]

- Update langfuse 4.80.0 to 4.88.0. The update applies 23 PostgreSQL migrations (session views, AI gateway spend
  limits and guardrails, organisation scoped model definitions, role assignment expiry and tags, a public sharing
  setting, and a background migration that copies the audit log into ClickHouse). One of them repairs role assignments
  that disagree with organisation and project memberships, by deleting the wrong rows and adding the missing ones, and
  then enforces the rule in the database.
- The update also applies 5 ClickHouse migrations: 0057 and 0061 add a `billable_events` table that is filled from new
  events, scores and Topics summaries and has no expiry, 0058 changes only a column default on `scores`, 0059 drops the
  three Topics tables and recreates them empty (rows in them are not kept), and 0060 adds a column to a Topics table.
  No migration rewrites existing traces, observations or events. Take a backup before updating, as for any langfuse
  update: the migrations are not reversible by the package.
- **To roll back,** restoring the backup is not enough: 0.14.0 is not expected to start on the newer ClickHouse
  store. Follow "Rolling back past an update that added ClickHouse migrations" in `docs/KNOWN-ISSUES.md`.
- Security items in upstream's notes: server-side request forgery in the GitHub Enterprise SSO configuration is
  prevented (#20164), the sandbox shell timeout is capped at 120 seconds (#20611), media types that carry a risk are
  served as downloads (#20691), and an API key containing a NUL byte is answered with 401 (#20617). Dependency updates
  include hono and basic-ftp (#20246).

[0.14.0]

- Update langfuse 4.72.0 to 4.80.0. The update applies 18 PostgreSQL migrations (role assignments backfilled from
  existing organisation and project memberships, an access audit log setting, an API key scope, AI gateway providers
  and options, storage role authentication columns, Topics run columns, a batch action cursor, and an annotation
  queue index rebuilt concurrently) and 3 ClickHouse migrations: 0054 adds a column to the audit log table, 0055
  converts the Topics embedding column and indexes topic assignments, and 0056 changes only the default of the
  `event_bytes` column on `events_full`. No migration rewrites existing traces, observations or events. Take a
  backup before updating, as for any langfuse update: the migrations are not reversible by the package.
- Security items in upstream's notes: a session is now bound to the user id it was issued for, so a session issued
  to a deleted account no longer resolves to a new account with the same email (#20078); storage integration secrets
  are required again when the bucket or endpoint changes (#19566), and webhook header values when the endpoint URL
  changes (#19565). Dependency updates include undici, nodemailer, fast-xml-parser and Next.js.
- Upstream change you may notice: langfuse 4.77 removed automatic tokenisation. Token counts, and the costs derived
  from them, are now recorded only when your SDK or integration reports usage; they are no longer estimated from the
  input and output text.
- Idle CPU, two of the four parts described in KNOWN-ISSUES.md: the worker's queue metrics are now collected every
  60 seconds instead of every second (set `LANGFUSE_QUEUE_METRICS_INTERVAL_MS` in `/app/data/env.sh` to change it),
  and the bundled MinIO scans its objects at the slow speed (set `MINIO_SCANNER_SPEED` in `/app/data/env.sh` to
  change it). If you added either workaround by hand, you can remove it. The ClickHouse parts are not in this version.

[0.13.3]

- Update langfuse 4.67.0 to 4.72.0. The update applies 6 PostgreSQL migrations (an API key to user binding, a user support access table, a PagerDuty action type, a gateway ingestion mode, a Slack integration installer, and a background migration that encrypts legacy webhook headers). Security items in upstream's notes: the web and worker images install Node.js 24.22.1 security fixes (#19405, #19406), and a webhook or PostHog destination now requires its secrets again when the destination changes (#19261). Take a backup before updating, as for any langfuse update: the migrations are not reversible by the package.

[0.13.2]

- Fix ClickHouse merges failing in a loop on larger installs. Langfuse's `events_full` table carries
  full-text indexes that are rebuilt for the whole merged part during every merge, and with up to 32
  merges at once the bundled ClickHouse ran into its 2.5 GiB memory cap (MEMORY_LIMIT_EXCEEDED, about
  1.4 times a second on a 400,000-event install), so parts piled up and the 30-day retention could not
  drop old rows. The ClickHouse cap is now 4 GiB, background merges are limited to 4 threads, and the
  app's memory limit rises from 6 GiB to 8 GiB to keep the same headroom for the web and worker
  processes. If you changed this app's memory limit by hand, check it is at least 8 GiB.
- Langfuse itself is unchanged (4.67.0).

[0.13.1]

- Node.js 24.21.0 to 24.22.1 (security release: CVE-2026-111497 Brotli remote code execution, TLS hostname-verification bypasses, updated CA store)

[0.13.0]

- Update langfuse 4.62.0 to 4.67.0. The update applies 2 PostgreSQL migrations (a new `none` gateway
  ingestion mode, and two nullable columns on the Slack integrations table), both quick; there are no
  ClickHouse migrations. Fixes in this range: LIKE wildcards are escaped in the remaining Prisma
  substring and filter queries (4.65.0), the Owner role cannot be selected without the ownership
  permission (4.66.0), and project keys whose path names another project are refused by the public
  API (4.64.0). Dependency patches include qs, nodemailer, hono and undici.

[0.12.0]

- Fix: backups of a busy install could crash and stop the whole server's backup run. Langfuse 4 stores
  the raw data of every ingestion request as a separate object in the bundled MinIO, and the backup
  copied all of them into `/app/data`; on an install with a few hundred thousand of them, Cloudron's
  backup uploader ran out of memory listing the files, and every app scheduled after this one was left
  without a backup. The backup now leaves these raw event objects out. They are only re-read by Langfuse
  to retry failed ingestion or to replay; the traces, observations and scores built from them are in
  ClickHouse, which is backed up as before. On a test install with 20,000 events the MinIO part of the
  backup went from 20,169 files (238 MB) to 11 files (124 KB).
- New: raw event objects now expire after 30 days (Langfuse's own recommendation for the event bucket,
  and the period Langfuse Cloud uses), with a matching TTL on the `blob_storage_file_log` table, so the
  live store no longer grows without bound. Set `LANGFUSE_EVENT_RETENTION_DAYS` in `/app/data/env.sh` to
  change it; `0` keeps events forever. On the first start after updating, events older than the period
  are removed gradually in the background. Your traces, observations and scores are not affected.
- After a restore, the raw events from before the backup are no longer present, so ingestion that had
  not been processed at backup time cannot be replayed from them.
- Base image cloudron/base 6.0.0 to 6.0.1: Ubuntu security updates, including the removal of the
  compromised eMudhra emSign ECC Root CA - G3 from the trusted certificates.

[0.11.0]

- Base image cloudron/base 5.1.0 to 6.0.0 (Ubuntu 26.04, glibc 2.43).
- Update langfuse 4.43.0 to 4.62.0. Confirmed security fixes: SCIM changes of organisation OWNER now
  require the ownership permission (4.61.0), and LIKE wildcards are escaped in the remaining substring
  searches (4.62.0). SCIM and enterprise features are not enabled in this package.
- The update applies 17 PostgreSQL migrations (roles and role assignments, skills, topics, audit log
  staging, gateway connections, tracing readiness settings, integration backfill flags) and 4 ClickHouse
  migrations (0050 to 0053). Migration 0050 rebuilds the scores index in place and 0053 adds columns
  and rewrites the events materialised view, so the first start after updating can take longer on a
  large install.
- Upstream now ships its images on Red Hat UBI 9 (glibc) instead of Alpine (musl). The package no
  longer carries a separate musl userland: it runs the upstream Node 24.21 and Prisma engines directly
  on the base. Node major unchanged (24).
- Documentation: the 60 second proxy cut-off mentioned in the integrations notes was wrong; Cloudron
  does not cut requests at 60 seconds, the limit a client hits is its own timeout.

[0.10.0]

- Update langfuse 4.36.0 to 4.43.0.
- The update applies two PostgreSQL migrations (evaluator templates and questions) and one ClickHouse
  migration that adds search indexes for new data only; existing data is not rewritten, so the first
  start after updating is not slowed on a large install.
- langfuse 4.43 adds a native module to the worker; the package now makes sure it loads (the upstream
  loader otherwise picks the wrong build on this platform and the worker cannot start).
- MinIO/mc moved from docker.io to quay.io: docker.io/minio/{minio,mc} now denies every anonymous
  pull, including the digest this package had pinned, so the previous build was no longer
  reproducible. MinIO is also bumped to its newest available build.
- Known, not yet fixable: security scanners report four CRITICAL findings in the bundled MinIO
  server and client. Three are in MinIO's optional RabbitMQ bucket-notification target
  (github.com/rabbitmq/amqp091-go), which this package never configures; one is a gRPC server
  authorisation issue (google.golang.org/grpc) in the `mc` client, which never runs a gRPC server.
  No MinIO or mc build with fixed versions has been published yet; we will update as soon as one is.
- Rebuilt on cloudron/base:5.1.0 (was 5.0.0), a routine fleet-wide bump, no functional change.

[0.9.0]

- Update langfuse 4.27.0 to 4.36.0
- New Prisma migrations: AI Gateway control plane tables (gateway_configs, gateway_ai_connections,
  gateway_api_key_associations) and a nullable sessions_expired_at column on the users table for
  session revocation
- Authentication hardening: password resets bound to one-time codes; sign-in/sign-up pages refactored
  into feature components
- Deprecated API endpoint warning attached to legacy ingestion writes (data may be delayed by about
  10 minutes); existing SDKs continue to work but should migrate
- ClickHouse migration files reorganised into a canonical directory layout; no operator action required
- No breaking changes, no new configuration, no upgrade steps needed

[0.8.0]

- Update langfuse 4.15.0 -> 4.27.0
- Security: prevents SSRF via crafted analytics export URLs, PII exposure in Sentry session replays, credential leakage to unintended endpoints, unauthorised deletion of project API keys, authentication flow bypasses, denial of service via oversized OTLP payloads, unauthorised access to audit-log exports and blob-storage endpoints, prototype-chain clobbering in OTel attribute mapping, customer data leakage to third-party analytics, and unauthorised access to restricted prompts and historical data
- Breaking changes: v4 migration UI now shown by default in dual-write mode; LANGFUSE_AWS_BEDROCK_* env vars replaced by LANGFUSE_AI_*; default JWT session max age reduced to 14 days; in-app agent now gated behind LANGFUSE_IN_APP_AGENT_ENABLED; unstable evaluator API endpoints sunset; LANGFUSE_AI_PROVIDER now required; evaluation RBAC scope names renamed; self-hosted entrypoints now respect DATABASE_PORT
- Other: routine features and fixes across 12 release chunks
- No packaging changes: version and web/worker image digests re-pinned; base and built images digest-pinned

[0.7.0]

- Langfuse 4.15.0 (from 4.14.0), one upstream release
- **Carries a credential-disclosure fix that upstream does not label security.** PR 16300: automation action configs were sanitised on the read path for webhook types only, so a GITHUB_DISPATCH config was returned verbatim with its stored githubToken to any project role down to VIEWER. Upstream backported it to the maintained v3 line the same day, which is the strongest signal available that they consider it serious. Also 16308 (tool payloads redacted from sandbox runtime logs) and 16302 (session-replay content masked)
- **No schema migration.** 21 commits over 122 files with no schema.prisma change, no prisma/migrations, no ClickHouse migration and no .sql. The six files matching "migration" are the in-app v4 upgrade assistant's UI. Gate 3 was therefore run REDUCED — update over populated data, row counts and a content checksum, restore leg skipped
- Checked before publishing: neither production install had ever held an automation action config, so nothing was disclosable here and no token needed rotating

[0.6.0]

- Langfuse 4.14.0 (from 4.6.0), eleven upstream releases
- Carries database migrations: three Prisma migrations land in this span (an always-allowed-tools column for in-app agent conversations, a dropped job_execution configuration foreign key, and PostHog integration error fields), plus a schema.prisma change
- Gate 3 was run in full for this reason: update over populated data, then backup and restore

# Changelog

All notable changes to this package. The community versions channel parses the bracket headings
(`[0.1.0]`) literally, so keep that format.

[0.5.0]

- **Langfuse v4.3.0 to v4.6.0.** Routine upstream minors. One Prisma migration
  (`add_media_association_origin`), proven over a 5958-trace corpus during the update gate with
  count and content checksum identical before and after.
- Bundled ClickHouse pin deliberately unchanged; no new services, no manifest changes beyond the
  version fields.
- Backup, in-place restore and trace ingestion re-verified on the gate fixture at this version.

[0.4.0]

- **Langfuse v4.2.0 to v4.3.0.** A routine upstream minor: no schema migrations, no new required
  configuration, and no change to the bundled ClickHouse or MinIO.
- Fixes to the v4 compatibility surface that this package's `dual` write mode relies on: legacy
  dataset-run GET APIs are detected correctly again, and dashboards keep working against legacy
  v4 traces.
- The sidebar's background-migration indicator no longer lights up for migrations that are
  switched off by configuration and will never run.
- Upstream hardening: the signup API route now rejects non-POST methods with 405 rather than
  returning an empty response.

[0.3.0]

- **Langfuse v3.199.0 to v4.2.0 (major), and bundled ClickHouse 25.3 to 26.4** (langfuse v4's
  recommended version; v4 requires at least 25.12). The ClickHouse store upgrades its on-disk
  format in place on first boot; the v4 schema migrations then create the new `events` tables
  automatically. Nothing to do on update, but take it deliberately, just after a known-good backup.
- **All v3 API and SDK surfaces keep working.** This package pins langfuse's migration write mode
  to `dual` (writes go to both the v3 tables and the new v4 events tables), so old SDKs, the legacy
  ingestion endpoints, and the legacy read APIs all continue to function. Langfuse's own default
  for fresh v4 installs (`events_only`) would reject ingestion from Python SDK 2.x and JS/TS SDK
  3.x and earlier.
- Langfuse's background backfill converts existing traces into the new v4 data model automatically.
- **New: `/app/data/env.sh`** is sourced on every boot, after all package defaults. Use it to cut
  over to the pure v4 data model (`LANGFUSE_MIGRATION_V4_WRITE_MODE=events_only`) once every SDK
  and integration pointing at this install is v4-compatible. Until then the safe `dual` default
  costs a little duplicate write volume and nothing else.
- ClickHouse telemetry bounds re-verified against 26.4: `latency_log` no longer exists there; the
  new `histogram_metric_log` and `background_schedule_pool_log` are disabled, along with the rest
  of 26.4's active-by-default internal log tables (notably `query_views_log`, which would fire on
  every ingest under v4's materialised-view data path).
- **Memory limit raised from 5 GiB to 6 GiB.** Langfuse v4's web process does not fit the v3-era
  768 MB Node heap (it fails at boot); it now gets 1536 MB, and the app's total limit moves up
  with it. Existing installs pick the new limit up automatically on update.

[0.2.1]

- Bounds ClickHouse's own telemetry tables, which previously grew without limit. On a five-week idle
  install they had reached 176 million rows and 3.9 GB against 19.7 kB of application data, starved
  every analytics query of memory (dashboards erroring while the app reported healthy), and burned
  several CPU cores continuously on background merges. Ten internal log tables are now disabled;
  `query_log` and `error_log` are kept with a three-day retention.
- **Updating an existing install needs a one-time cleanup**, done together with the update rather
  than deferred: the removed tables' data is not reclaimed by disabling them, and the two kept tables
  are renamed to `query_log_0`/`error_log_0` when the retention is added. See `docs/KNOWN-ISSUES.md`
  for the exact statements. A fresh install needs nothing.

[0.2.0]

- Fixes a defect where this app could abort the **whole server's** backup run. The bundled ClickHouse
  and MinIO stores move out of `/app/data` into `persistentDirs`, which are excluded from Cloudron's
  filesystem backup walk, so their constant temporary-directory churn can no longer make the backup
  syncer trip. The data stays fully backed up and restorable through `backupCommand`/`restoreCommand`.
- **Updating from 0.1.0 performs a one-time data migration on first boot.** It copies the existing
  ClickHouse store to its new location, verifies the copy, and only then removes the old one, so the
  first boot after updating takes noticeably longer than usual. The migration is resumable: if it is
  interrupted, the next boot continues it rather than starting over or booting on partial data. Take
  the update deliberately, just after a known-good backup, rather than leaving it to run overnight.
- **In-place restore now behaves differently for ClickHouse.** An in-place restore preserves
  `persistentDirs`, so it restores your Postgres data and the ClickHouse dump but leaves the live
  ClickHouse store as it is. See `KNOWN-ISSUES.md` for the recipe that makes an in-place restore
  actually roll ClickHouse back.
- Restores of pre-0.2.0 backups onto 0.2.0 are supported: the migration recognises the restored legacy
  data and relocates it.

[0.1.0]

- Initial Cloudron package of Langfuse v3.199.0 (open-source / MIT).
- Four-process topology under Supervisor: ClickHouse + MinIO bundled; langfuse-web + langfuse-worker.
- PostgreSQL and Redis via Cloudron addons; SSO via the OIDC addon (Langfuse keeps its own login).
- Public ingestion API left open for Langfuse project API keys.
