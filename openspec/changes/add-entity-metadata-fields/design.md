## Context

The API is a NestJS + TypeORM service backed by SQLite (`better-sqlite3`) with generated
migrations. Six entities are in scope: `certificate`, `endorsement`, `log`, `medical`,
`pilot`, and `track`. None carries audit metadata today, and every service performs hard
deletes.

Authentication is provided by `AuthGuard` from `@noahspan/noahspan-modules`. It validates
the bearer JWT and places the decoded payload on `req.user`; controllers and
interceptors already decode tokens locally with `jwtDecode`. There is no current-user
decorator, audit convention, or base entity.

The certificate module/controller/service files exist but are empty; only the entity is
implemented. The client performs delete calls for logs, pilots, and tracks but does not
read the response body.

## Goals / Non-Goals

**Goals:**

- Add `created`, `createdBy`, `updated`, `updatedBy`, `deleted`, and `deletedBy` as six
  independent fields on each in-scope entity.
- Make deletes soft: deleted rows and their owned children disappear from normal reads.
- Record the authenticated actor for create, update, and delete operations.
- Add a migration that preserves existing rows and backfills timestamps.
- Keep changes free of new runtime dependencies.

**Non-Goals:**

- Restore endpoints or a "with deleted" admin view.
- Hard purge, retention policy, or blob cleanup for deleted tracks.
- Backfilling `*By` values for rows created before this change.
- Building out the certificate module beyond its entity and table.

## Decisions

### D1: Six explicit fields per entity, no shared class

**Choice:** Declare all six fields individually on each entity using TypeORM column
decorators.

**Why:** The issue explicitly requires separate fields and forbids combining them into a
single class. Individual declarations also keep each entity readable and avoid an
inheritance or mixin convention the project does not otherwise use.

**Alternatives considered:** A shared `AuditableEntity`, mixin, or embedded column group.
Rejected because it violates the issue constraint and hides the fields from each entity.

### D2: Soft delete with `@DeleteDateColumn`

**Choice:** Map `deleted` with `@DeleteDateColumn({ name: 'deleted', nullable: true })`;
keep `created` and `updated` on `@CreateDateColumn` / `@UpdateDateColumn`, mapped to the
requested column names.

**Why:** TypeORM then excludes deleted rows from `find`, `findOne`, query-builder results,
and relation loading automatically. No custom query filtering is needed.

**Alternatives considered:** A plain timestamp column plus explicit `deleted IS NULL`
predicates in every service. Rejected as error-prone and easy to miss in new queries.

### D3: Explicit actor threading through controllers and services

**Choice:** Extract the actor in each controller from `req.user` and pass it as an
argument to the service method. A small local `CurrentUser` parameter decorator plus an
actor-extraction helper keeps controller code short. Service methods accept
`actor: string | null`.

**Why:** The behavior stays visible and unit-testable. It matches the existing explicit
service style and adds no request-scoped providers.

**Alternatives considered:** Request-scoped audit context service, or global TypeORM
subscribers with async-local storage. Both hide the actor dependency and complicate
testing or add a dependency for little benefit across six entities.

### D4: Actor identity comes from the JWT payload

**Choice:** Use `req.user.email`, falling back to `preferred_username`, then `sub`.
Store the result as a nullable string.

**Why:** `pilot.userId` is already treated as an email in tests and client data, and
Azure AD tokens may expose identity under different claims. The fallback keeps the audit
write from failing when a claim is absent.

**Alternatives considered:** A foreign-key relation to a user table. Rejected because no
user entity exists in this API and identities live in the identity provider.

### D5: Cascade soft deletes in one transaction

**Choice:** Deleting a pilot stamps the same `deleted` timestamp and `deletedBy` on its
logs, certificates, endorsements, and medical rows. Deleting a log stamps its tracks.
Each cascade runs in a single transaction and uses the parent's timestamp for every
affected row.

**Why:** Users expect deleting a pilot or log to remove the owned data. Leaving children
live produces inconsistent visibility because some reads hide them through relation
filters while others list them directly.

**Alternatives considered:** Independent soft delete per row. Rejected because medical
`findAll` and similar direct reads would still expose children of a deleted pilot.

### D6: Create and update populate actor fields

**Choice:** On create, set both `createdBy` and `updatedBy` to the actor. On update, set
`updatedBy`. On delete, set `deletedBy`. Timestamps are handled by the decorators; the
cascade sets `deleted` explicitly so all rows share one value.

**Why:** Every write records who performed it, and a newly created row shows the same
actor for created and updated rather than a misleading null.

**Alternatives considered:** Leaving `updatedBy` null on create. Rejected because the row
already has an `updated` timestamp, so the pair would be inconsistent.

### D7: Migration adds columns and backfills timestamps

**Choice:** Generate a new migration from the entity changes. Existing rows receive the
migration timestamp for `created` and `updated`; `*By` stays null. Because SQLite cannot
add columns with non-constant defaults, the generated migration may need to rebuild
tables; the migration must copy data and preserve row counts.

**Why:** Existing data must survive the schema change, and non-null timestamp columns
need a value for legacy rows.

**Alternatives considered:** Making `created`/`updated` nullable forever. Rejected
because new rows should always carry timestamps and the schema should express that.

### D8: Endorsement mutations require authentication

**Choice:** Add `@UseGuards(AuthGuard)` to endorsement create, update, and delete. Reads
stay as they are.

**Why:** Every other mutable endpoint is guarded, and the `*By` fields need an actor.
Without a guard, endorsement writes would record null actors or trust untrusted input.

**Alternatives considered:** Leaving endorsement mutations public and allowing null
actors. Rejected because it defeats the population requirement and leaves an existing
security gap in place.

## Risks / Trade-offs

- [SQLite table rebuild loses data or breaks foreign keys] → Test the migration against a
  copy of a seeded database, verify row counts per table, and take a Litestream/backup
  snapshot before deployment.
- [A new child relation is added later and forgotten in the cascade] → Keep cascade logic
  next to each parent service and add a unit test per ownership chain; document the
  chains in the service.
- [Retained KML blobs accumulate for soft-deleted tracks] → Accepted for now; a future
  hard-purge feature owns blob deletion.
- [Delete response changes from `DeleteResult` to `UpdateResult`] → Accepted; the client
  ignores delete response bodies. Mention it in the API change notes.
- [Actor missing because a controller is unguarded or a token lacks identity claims] →
  Guard endorsement mutations, use the claim fallback, and store null only if all claims
  are absent.
- [Direct SQL added later bypasses TypeORM's soft-delete filter] → Prefer repository and
  query-builder APIs; review raw SQL additions for explicit `deleted IS NULL`.
- [Legacy rows have null `*By`] → Accepted and documented; timestamps are backfilled.

## Migration Plan

1. Add the entity fields and generate the migration.
2. Run the migration against a copy of the current database; verify all six tables keep
   their row counts, existing rows have `created`/`updated`, and `*By` is null.
3. Build and run the unit tests; run the API against the migrated copy and exercise
   create, update, delete, and list paths.
4. Deploy with the normal migration mechanism (`migrationsRun` or `npm run
   migration:run`). Rollback is `npm run migration:revert`, which restores the old schema;
   soft-deleted rows become visible again because the `deleted` column disappears.
5. Take a database backup before applying and keep it until the new behavior is verified.

## Open Questions

- Confirm keeping track KML blobs on soft delete is acceptable for now; the alternative
  is deleting them immediately, which makes restoration impossible.
- Certificate remains entity-only in this change because its module is empty. Confirm it
  should not be wired up as part of this work.
- Restore and purge are explicitly out of scope; confirm that a soft-deleted record is
  intended to be unrecoverable through the API until a later change.
