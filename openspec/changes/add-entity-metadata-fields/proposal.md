## Why

The API currently hard-deletes records and keeps no record of who created, changed, or
removed them. A mistaken delete is unrecoverable, and there is no way to audit changes.
Adding lifecycle metadata and switching to soft delete preserves history while keeping
deleted records out of normal reads.

## What Changes

**Audit metadata on six entities**
- From: `certificate`, `endorsement`, `log`, `medical`, `pilot`, and `track` have no
  timestamp or actor fields.
- To: each entity declares six separate fields — `created`, `createdBy`, `updated`,
  `updatedBy`, `deleted`, `deletedBy` — individually, with no shared base class or
  combined field group.
- Reason: establish a consistent audit trail without coupling the entities.
- Impact: non-breaking schema addition; existing rows are backfilled for timestamps and
  left null for actors.

**Delete behavior**
- From: services call `delete()` and physically remove rows; deleting a pilot or log
  removes its owned records.
- To: services soft-delete rows, record who deleted them, and cascade the soft delete
  down the ownership chains (pilot → logs, certificates, endorsements, medical;
  log → tracks). Normal reads exclude deleted rows.
- Reason: make deletes recoverable and auditable.
- Impact: **BREAKING** for API delete responses (`DeleteResult` becomes `UpdateResult`);
  the client does not read these bodies today. Track KML blobs are retained on soft
  delete.

**Actor capture**
- From: controllers do not use the authenticated identity for data writes.
- To: create, update, and delete operations take the actor from `req.user` (JWT `email`,
  falling back to `preferred_username`, then `sub`) and write it into the `*By` fields.
- Reason: the audit fields must record the real actor.

**Migration**
- From: one initial migration exists.
- To: a new migration adds the columns to all six tables and backfills `created` and
  `updated` for existing rows with the migration timestamp.
- Reason: preserve existing data while making the new columns usable.

## Capabilities

### New Capabilities

- `entity-audit-trail`: lifecycle metadata and soft-delete behavior for API entities,
  including actor capture, cascade rules, and default exclusion of deleted records.

### Modified Capabilities

None.

## Impact

- Affected code: the six entity files, their services/controllers/modules, and unit
  tests; one new TypeORM migration.
- API behavior: delete responses change type, and deleted records disappear from normal
  reads, including cascaded children.
- Dependencies: none added.
- Data: SQLite schema gains 36 columns; existing rows are backfilled only for
  `created`/`updated`.
- Out of scope: restore endpoints, hard purge, and an admin view of deleted records.
