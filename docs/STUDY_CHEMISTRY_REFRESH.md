# Chemistry November refresh: operational handoff

This release changes the frontend and backend only. There is no Flyway migration: schema remains at V13. MariaDB continues to run in Docker with the same private network, persistent storage and credentials. Do not recreate volumes or change the database configuration for this feature.

The new Chemistry catalog has 216 tasks, preserving all 184 earlier records. Source calculations, embedded lesson checkpoints and mock answers are ordinary private study attempts. Their persistence is covered by the existing SQL dump and coordinated backup. Authored lessons, questions, TeX and bundled KaTeX fonts are application source/image assets. The user's original ZIP/PDFs and unsubmitted browser answers/reflections are not application storage and are not included in its backup.

## Deployment compatibility

Backend Docker label supports API contracts `1,2,3,4,5,6,7,8,9,10,11`; frontend requires `11`. The normal VM updater must select a compatible image pair, observe its settling period and take its coordinated backup. An old frontend remains compatible with the new backend; the new frontend must not pair with backend10 because its new source exercises and metadata would be absent. Preserve the normal preflight, mount guards, rollback/failure gates, schema fingerprint checks and health checks.

No new port, external CDN, Cloudflare rule, Gmail setting, systemd unit or volume is needed. Mathematics renders with locally bundled frontend assets. Source metadata is authenticated alongside the existing study catalog. Do not create production study attempts or send mail just to test this release.

## Verification and recovery

Verify both running image revision labels, all four container health states, updater failure-gate state, completed coordinated backup marker and unchanged schema fingerprint. Public `/study` should deliver the new study bundle; unauthenticated `/api/v1/study/subjects` must remain protected. This read-only smoke check does not establish a complete authenticated browser workflow.

Local integration tests may use an isolated temporary Docker project on loopback13308 when another project's service already occupies3308. The persistent development database on3307 and unrelated containers must remain untouched. Stop only that named temporary test project after verification.

Backend `docs/STUDY_CHEMISTRY_REFRESH.md` owns the detailed old/new slide comparison, corrected numeric solutions and content-extension procedure. Frontend's same-named document owns rendering and UI maintenance. This repository's STATUS records actual test and rollout evidence. Unrelated Proxmox backup drafts remain separate from this release.
