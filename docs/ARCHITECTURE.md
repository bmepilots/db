# Database architecture

Updated: 2026-10-05.

## Scope and ownership
MariaDB runs exclusively in Docker. This repository supplies development database infrastructure and the canonical Ubuntu deployment under `deploy/`; backend Flyway supplies application schema; frontend never connects to MariaDB. The application repositories own their images. Development and deployment use distinct Compose projects and persistence paths to prevent accidental creation or reuse of the wrong database during path changes. The earlier unversioned deployment draft is superseded by `deploy/`.

## Network boundary
The development base Compose has a single internal `database` network and no published port. Its local override binds TCP 3307 exclusively to IPv4 loopback for a host-run backend and sets the network internal flag to false: Docker Desktop otherwise fails to forward the host port. This development-only bridge allows egress; it does not expose the DB to the LAN. The base remains internal.

The separate `deploy/compose.yml` base publishes no ports. MariaDB joins only the internal database network. The backend joins that database network, a separate internal API network and an egress network for Gmail IMAP. Caddy serves the static frontend and proxies `/api/*` to backend on the internal API network, retaining same-origin browser cookies. `compose.loopback.yml` publishes only Caddy at VM `127.0.0.1:8088` for SSH forwarding and sets non-Secure cookies for HTTP preview. Backend and DB ports remain unpublished. Public HTTPS/Cloudflare must use a reviewed configuration with Secure cookies, deliberate proxy trust and no public HTTP preview binding.

## VM persistence and startup
The VM stores persistent data in `/srv/bmepilots/{mariadb,documents,attachments,logs,backups}` on the mounted application disk. Development continues to use its named database volume. The deployment's bind mounts refuse automatic host-path creation, protecting against an accidental empty database when paths are wrong. `scripts/prepare.sh` verifies the mount, preserves secrets and prepares permissions; it installs a Docker systemd dependency on the data mount for this dedicated VM. `scripts/start.sh` checks the mount again and starts Compose with health checks and a bounded wait.

The backend runtime UID/GID is `10001`. Documents, attachments and logs are writable by that identity; backend-mounted credential files are `root:10001` mode `0640`. The database root credential is `root:root` mode `0600`. Docker secrets are host files mounted under `/run/secrets`; their local permissions must permit the actual container identity to read them. Secret paths and configuration are distinct from secret values. The backend entrypoint reads database/bootstrap files, while the mail adapter reads its password file directly. No secret belongs in Git, an image, expanded diagnostic output or browser build inputs.

MariaDB health checks gate backend startup; backend health gates the gateway. Restart policies support process recovery but do not replace backups or prove availability. Memory sessions are lost when backend restarts. The updater resolves successful main workflows, verifies API compatibility/revision image labels and deploys immutable image digests after a coordinated backup. Health/HTTP failure permits image rollback only when Flyway history remains unchanged. A durable failure/interruption gate pauses later updates pending review. Engine/schema downgrades are never automatic. Actual activation and successful runs are recorded in STATUS.

The updater reads up to 100 recent main push runs per repository without a GitHub status filter. The filtered response can omit a successful retry. Local selection requires a completed, successful run from the expected repository and chooses the greatest workflow run number. A retry of an older run cannot outrank a newer success. If no eligible run is visible, the updater stops before changing containers. When diagnosing an unexpected pair, compare the unfiltered run list and the individual run, then use `sudo python3 scripts/update.py --check` from the installed deployment directory to verify the matching revisions and contracts.

## Data conventions
InnoDB and utf8mb4; the database service uses UTC. SQL migrations, indexes, constraints and UUID representation are documented in backend `docs/ARCHITECTURE.md`. Activity createdAt/updatedAt timestamps are UTC DATETIME values. Calendar startsAt/endsAt deliberately store Europe/Budapest civil time in DATETIME without implicit timezone conversion, with all-day end dates exclusive. Do not convert these calendar columns as if they were UTC instants.

All application tables are managed by Flyway. Never use application root credentials. The optional runtime override gives the main datasource a dedicated `bmepilots_runtime` account with SELECT/INSERT/UPDATE/DELETE, while Flyway uses the original migration account. Provisioning refuses unknown existing credentials. This separates SQL privilege use, but both credentials remain mounted for startup migrations; an independent migration job would provide a stronger boundary. Development and the original preview deployment use one database-scoped account.

## Community schema and storage

Backend migration V5 creates document posts, files and comments, and copies legacy knowledge articles into text-only posts while retaining the original tables. V6 adds calendar events, useful-link author references and a General link category if categories are empty. V7 adds request method, safe route template, status and duration to the audit table. V8 adds private, expiring staged uploads, allowing one file per request before atomic post publication. These are backend-owned migrations; do not add matching init SQL or edit applied migrations in this repository.

MariaDB contains document metadata, comments, ownership, versions and private mail flags, but not uploaded file bytes. Backend `storage/documents` and `storage/attachments` in development, or the VM directories `/srv/bmepilots/documents` and `/srv/bmepilots/attachments`, form part of the persistent data set. File storage and SQL transactions cannot be one atomic unit; the backend handles ordinary rollback/deletion cleanup. Documents now have expiry and conservative orphan reconciliation; mail orphan reconciliation remains deferred. Backup/restore must preserve both stores with the matching database, schema version and application revision. Daily coordinated local backups and an isolated restore rehearsal are implemented; encrypted offsite copies still require a separate destination. Actual activation and rehearsal evidence are recorded in STATUS.

Named user activity and API request metadata are separate views over audit data. No passwords, credentials, cookies, query strings, payloads or document/mail bodies belong in logs. Audit rows have no automatic retention yet; increased request logging will grow the table. Define operational retention and restore testing before production, without deleting audit history ad hoc.

## Public edge and operation ownership

Cloudflared runs from a pinned official image with a token-file secret, non-root UID65532 and no published port. In public mode its edge address is `172.30.26.2`; Caddy is `172.30.26.3` on edge and `172.30.27.2` on the internal API network; backend is `172.30.27.3`. Caddy trusts only the connector /32 and Tomcat trusts only Caddy's API address. Backend retains its separate Gmail egress network; database remains internal. Mode switching recreates Compose containers/networks while preserving bind data. HTTPS terminates at Cloudflare, Secure cookies are enforced, and the zone redirects HTTP to HTTPS.

Root-managed scripts select the machine-local mode, release.env image digests and optional runtime privilege override centrally. Deployment, backup and restore checks share an operation lock. Daily coordinated local backups have bounded retention, but encrypted offsite copies require a separate destination/key policy. Systemd requires the data mount and records failures in its journal. The updater never executes fetched Git scripts or automatically changes MariaDB, cloudflared, Compose or its own code; operators install reviewed infrastructure changes. Image labels explicitly declare API contracts so a frontend requiring a new backend API cannot deploy prematurely.

## Versioning

Backend V10 introduces optional active-member email forwarding with a durable SQL queue and an administrator toggle that defaults to disabled. It reuses the existing Gmail secret and backend egress; database network exposure and file volumes are unchanged. SMTP copies use existing imported attachments. Application database backups include queue/settings/history, but restoring an older snapshot cannot undo externally delivered email: keep `MAIL_ENABLED=false` during recovery and reconcile forwarding before reconnecting. See [MAIL_FORWARDING.md](MAIL_FORWARDING.md) for release and recovery procedures. Backend contract `4` and frontend requirement `4` let the existing image updater guard this API addition.

The MariaDB image is pinned to a patch version. Upgrade deliberately: inspect release notes, make and verify a backup, test schema and app against the new image, and document the new version and verification. Never blindly downgrade a data directory.

## Exam prep — API contract 5

The new Exam prep area provides 38 original engineering exercises, an interactive circuit explorer, Learn/Practice/Mock exam flows and private saved results. Backend Flyway V11 owns study-attempt storage; Docker MariaDB and existing backups are reused. See `STUDY.md` for source analysis, ownership, grading, extension and operational details. Local implementation does not imply deployment; consult STATUS for evidence.

## Shared mail moderation — V12

Backend-owned Flyway V12 stores shared importance, moderation version and deletion timestamp on mail_messages. Deleted portal messages retain provider identities, content and attachments for synchronization deduplication, in-flight forwarding and coordinated backup consistency. There is no new volume, database engine change or automatic purge. See [MAIL_MODERATION.md](MAIL_MODERATION.md) for retention, restore and contract-6 rollout boundaries.

Study contract 7 derives task progress from the existing saved-result JSON, without changing the schema or backup scope. Owner/current-version filtering prevents cross-member leakage and incompatible grading totals. See STUDY for the storage/compatibility boundary.

## Study midterms — V13

Backend-owned V13 adds midterm_id (default 1) and an owner/subject/midterm/history index to study_attempts. Existing result JSON stays immutable. New weighted mechanics attempts, chart snapshots and scoped progress reuse existing SQL storage and backups; no infrastructure service, secret or volume is added. Backend contract 8 and frontend requirement 8 coordinate the rollout. See STUDY_MIDTERM_2 for compatibility and restore details.

## Chemistry study modules

API contract 9 adds subject `chemistry` / midterm `1`, structured lesson modules, four additional bounded answer kinds and a server-validated 15/20-plus-one mock blueprint. The backend owns original generated content and grading; React owns retrieval prompts, confidence, schematic diagrams and practice flow. Subject/midterm/version scoping separates Chemistry from both Engineering banks. V11/V13 attempt snapshots and normal SQL backups are reused without a migration. `lastAttemptAt` adds a UTC per-task review date. Reflection/confidence/unfinished responses remain transient browser state. See [STUDY_CHEMISTRY](STUDY_CHEMISTRY.md).

## Dedicated Chemistry ABCD practice — 2026-11-27

Added 60 new intermediate single-best-answer questions, five per lecture, under stable `chem-abcd-{lecture}-{number}` IDs. Each has four distinct options, one correct key and a reasoning explanation. Situational interpretation, misconceptions and short quantitative reasoning replace implausible distractors. The Chemistry catalog now contains 184 tasks; all previous 124 tasks and saved results remain unchanged.

Chemistry's separate **ABCD practice** tab filters these questions by the selected topic; **Full midterm review** exposes all 60. Start the set or choose a question, evaluate each answer, then use Next Task. Native radio options display A/B/C/D; wire values remain the exact option strings. Each evaluated answer is a standard one-task PRACTICE attempt, with existing private history, Completed and collected best points. This is a sequential practice set, not a new 60-answer mock submission. Existing mixed mocks keep their original theory pool and format.

Contract10 coordinates availability of the new content and frontend tab; no API payload or schema change. Catalog version stays chemistry-2026-v1 because this is an additive bank extension with unchanged old grading. `scripts/chemistry_abcd.py` owns the authored questions; the existing generator appends them using a separate RNG so earlier option orders do not change. Regenerate JSON with Python and maintain this source alongside it. SQL backups already cover saved answers; no new infrastructure is needed. Verification and rollout evidence follows below.


## Chemistry slide refresh — 2026-11-28

Chemistry contract 11 only extends application catalog metadata/content and frontend assets. Schema 13, Docker MariaDB, persistent mounts and backup scope are unchanged. The normal paired-image updater checks frontend requires=11 against backend contracts including 11. See [refresh operations](STUDY_CHEMISTRY_REFRESH.md).

## Aviation reading state (contract13)

Backend-owned FlywayV14 adds private study_reading_state, included in normal MariaDB backups with study_attempts. No new container, port or volume. Source figures/catalogs belong to the backend image. See [STUDY_AVIATION.md](STUDY_AVIATION.md).
