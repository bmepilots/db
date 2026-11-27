# Chemistry preparation operations

Chemistry adds a subject to the existing Exam prep system. It reuses Docker MariaDB, the backend's V11/V13 study-attempt storage and the coordinated backup. **There is no new migration, database, container, port, credential or volume.** Flyway remains at schema13. The database repository continues to own infrastructure only; original learning content and grading are maintained in the backend.

## Storage and backups

- Submitted Chemistry practice/checkpoint/mock attempts are normal `study_attempts` rows, scoped by owner, subject `chemistry`, midterm `1` and catalog version. SQL backups already include them and their immutable question/result snapshots.
- Current teaching content is bundled in the versioned backend image, reproducible from committed catalog generator sources. Preserve the deployed source revision/image digest for recovery.
- The user's original ZIP/PDFs and temporary source-analysis images are not deployed, not committed, and not added to shared-document storage or application backups.
- Unfinished browser responses, confidence and free-written reflections are not persisted and therefore are not backed up. Only explicitly submitted checkpoint/practice/mock results are durable.
- Existing mail/document file backups, retention, mount guards and restore procedures are unchanged. Chemistry adds SQL rows, not large binary uploads.

## Release compatibility

The backend image supports contracts 1–9 and the frontend requires9. The installed updater continues to wait for successful main workflows and a compatible pair, verify commit labels/digests, create a coordinated backup, record schema history and perform health checks. Do not bypass its failure gate or deploy frontend 9 with backend 8. No runtime SQL privilege change is needed; reads/inserts use existing permissions.

Full local verification used a disposable tmpfs MariaDB at **127.0.0.1:13308** in the separate `bmepilots-chemistry-tests` project because an unrelated diku database occupies canonical test3308. Only an ignored test-source copy changed that JDBC port; production code and migrations were identical. Persistent development3307 and unrelated containers were untouched. The temporary container and network were removed without any volume deletion. Hosted CI uses the repository's normal3308 configuration.

Check the actual release status in STATUS. Production verification should inspect exact OCI revisions, container health, updater/backup timers and the completed coordinated backup, then test public HTML and anonymous API rejection. Do not create real member study attempts, send mail or change moderation settings for a release smoke test. Full browser verification is distinct from these operational checks.

## Maintenance map

- [Backend Chemistry guide](../../backend/docs/STUDY_CHEMISTRY.md): all 12 source decks, factual corrections, calculation conventions, generation, API and grading.
- [Frontend Chemistry guide](../../frontend/docs/STUDY_CHEMISTRY.md): learning interactions, diagrams, mock selection and retry behaviour.
- [Deployment runbook](../deploy/README.md): paired updates, backup, restoration and health procedures.
- [Operations](OPERATIONS.md): storage, retention and local/deployment separation.

Preserve existing Engineering attempts and source banks. Resetting the database is never required for a content addition. An intentional catalog-version change separates new best-score aggregation while retaining historical result snapshots.

## Dedicated Chemistry ABCD practice — 2026-11-27

Added 60 new intermediate single-best-answer questions, five per lecture, under stable `chem-abcd-{lecture}-{number}` IDs. Each has four distinct options, one correct key and a reasoning explanation. Situational interpretation, misconceptions and short quantitative reasoning replace implausible distractors. The Chemistry catalog now contains 184 tasks; all previous 124 tasks and saved results remain unchanged.

Chemistry's separate **ABCD practice** tab filters these questions by the selected topic; **Full midterm review** exposes all 60. Start the set or choose a question, evaluate each answer, then use Next Task. Native radio options display A/B/C/D; wire values remain the exact option strings. Each evaluated answer is a standard one-task PRACTICE attempt, with existing private history, Completed and collected best points. This is a sequential practice set, not a new 60-answer mock submission. Existing mixed mocks keep their original theory pool and format.

Contract10 coordinates availability of the new content and frontend tab; no API payload or schema change. Catalog version stays chemistry-2026-v1 because this is an additive bank extension with unchanged old grading. `scripts/chemistry_abcd.py` owns the authored questions; the existing generator appends them using a separate RNG so earlier option orders do not change. Regenerate JSON with Python and maintain this source alongside it. SQL backups already cover saved answers; no new infrastructure is needed. Verification and rollout evidence follows below.
