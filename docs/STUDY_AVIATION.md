# Aviation study release — persistence and operation

The Aviation textbook is delivered by the existing backend/frontend images. No new
service, network port, volume or secret is introduced. Frontend contract13 requires
backend support1–13. Backend Flyway **V14** exclusively owns the new
`study_reading_state` table; never duplicate its DDL in this repository.

The table stores each user’s textbook location, private notes, completion, bookmarks
and suggested review dates, with optimistic versioning. Existing `study_attempts`
continues to store private graded exercise snapshots. Both are part of the ordinary
full MariaDB dump in coordinated backups. Original curated figure assets and the
versioned textbook/question bank live in the backend image/Git, not uploaded storage.
Uploaded community documents, mail storage and configuration backup scope is unchanged.

The normal updater must create a completed backup before applying this migration.
It must retain its compatibility and health gates. A post-migration schema fingerprint
will differ from the prior V13 fingerprint; do not treat an automatic binary rollback
as a schema downgrade. This additive migration does not remove existing data, but
the established failure/rollback policy still applies. Never reset volumes to resolve
a failed application update.

Local verification:77 backend tests passed on a dedicated tmpfs MariaDB published
only at127.0.0.1:13308 (3308 belongs to another project), including V14, ownership,
optimistic conflict, CSRF and all88-question mock submission. Persistent3307 and the
unrelated3308 project were not used for tests. Frontend110 tests passed. No production
mail was sent and no forwarding configuration was changed.

Released and verified on 2026-12-12 at 13:43:33 Europe/Budapest. The completed pre-update backup, successful V14 migration, new schema fingerprint and healthy application pair are recorded in [STATUS.md](STATUS.md).
Existing uncommitted Proxmox backup drafts are unrelated and must not be staged
as part of this feature.
