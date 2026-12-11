# Brainstorm: Add additional metadata fields to entities

Source: Gitea issue #156 (`noah/noahspan-flying`).

## Background

The API workspace is a NestJS + TypeORM application on SQLite (`better-sqlite3`) with
generated migrations. Six entities are in scope: `certificate`, `endorsement`, `log`,
`medical`, `pilot`, and `track`.

Today none of them has timestamp or actor metadata. Deletes in every service are hard
deletes. There is no base entity, mixin, or audit convention to extend. Auth is handled
by `AuthGuard` from `@noahspan/noahspan-modules`; the decoded JWT is available as
`req.user`, and controllers/interceptors already decode tokens with `jwtDecode`.

The issue asks for six separate fields per entity: `created`, `createdBy`, `updated`,
`updatedBy`, `deleted`, `deletedBy`. The fields must remain separate; they must not be
combined into a single class.

## Decision chain

### Q1: What should the fields enable - audit only, or changed delete behavior?

Answer: **soft delete**. Deleting a record should stop showing it in the app instead of
physically removing the row. The metadata is both an audit trail and the mechanism for
soft deletion.

Consequences identified:

- `deleted` maps to `@DeleteDateColumn({ name: 'deleted' })`, so TypeORM excludes
  soft-deleted rows from `find`, `findOne`, query-builder results, and relation loading
  by default.
- `created`/`updated` map to `@CreateDateColumn`/`@UpdateDateColumn`.
- Services switch from hard `delete()` to a soft-delete write. Return types move from
  `DeleteResult` to `UpdateResult`; the client ignores delete response bodies today.
- A plain `@DeleteDateColumn` does not set `deletedBy`, and it does not cascade.

### Q2: Should `createdBy` / `updatedBy` / `deletedBy` be populated now?

Answer: **yes, populate them now**. Leaving them null would make the columns dead
weight and would make a soft delete unable to record who performed it.

Actor source: `req.user` from the validated JWT. Use `email`, falling back to
`preferred_username`, then `sub`.

### Q3: What does deleting a parent do to its children?

Answer: **cascade the soft delete**.

Ownership chains:

- pilot -> logs, certificates, endorsements, medical
- log -> tracks

The same `deleted` timestamp and `deletedBy` are stamped on the parent and all
affected children in one transaction. Without cascade, some endpoints would hide
children through relation filters while others (for example medical `findAll`) would
still return them.

### Q4: How should the actor and cascade be wired?

Answer: **explicit threading** (option 1 below).

## Approaches considered

### 1. Explicit threading - chosen

Controllers extract the actor from `req.user` and pass it into service methods. Each
service writes its own audit fields and cascades through injected child repositories
inside a transaction.

- Pros: no new dependencies; behavior is visible where it happens; unit tests remain
  direct; matches the existing service style.
- Cons: controller/service signatures and their specs change; cascade code is repeated
  per parent.

### 2. Request-scoped `AuditContextService` - dropped

Services inject a provider that reads the current request so signatures barely change.

- Pros: less controller boilerplate.
- Cons: request scope bubbles through the Nest injection tree, complicates mocks, and
  hides where the actor comes from.

### 3. Global TypeORM subscribers + async-local-storage - dropped

A subscriber writes audit fields for all entities, with `nestjs-cls` or similar
providing request context.

- Pros: central and future-proof.
- Cons: new dependency, hidden behavior, harder debugging, and it still does not solve
  cascade semantics. Too much machinery for six entities.

## Agreed shape

- Six separate columns per entity, declared individually with no shared base class,
  mixin, or field group.
- `@CreateDateColumn({ name: 'created' })`
- `@UpdateDateColumn({ name: 'updated' })`
- `@DeleteDateColumn({ name: 'deleted' })`
- Plain nullable string columns for `createdBy`, `updatedBy`, `deletedBy`.
- A new migration adds the columns. Existing rows are backfilled: `created` and
  `updated` get the migration timestamp; `*By` remains null for legacy rows.
- Create and update paths populate `createdBy`/`updatedBy`; timestamps are handled by
  the decorators.
- Delete paths run in a transaction, stamp parent and children with the same
  `deleted`/`deletedBy`, and rely on TypeORM's default filtering afterward.
- Track KML blobs are kept on soft delete so a restore is possible. Blob removal
  becomes a future hard-purge concern.
- No restore endpoint and no with-deleted admin view in this change.

## Non-goals

- Restoring soft-deleted records.
- Hard purge / retention policy.
- An admin or audit UI that lists deleted rows.
- Backfilling actor values for pre-existing rows.

## Assumptions to correct if wrong

- Certificate is included even though its controller/service/module files are currently
  empty; only its entity is real.
- Delete response changes from `DeleteResult` to `UpdateResult` are acceptable because
  the client does not read those bodies.
- Cascade is expected for the ownership chains listed above and nowhere else.

## Acceptance sketch

- Migration applies cleanly to an existing SQLite database.
- Creating a record records `created` and `createdBy`.
- Updating a record refreshes `updated` and `updatedBy`.
- Deleting a record hides it from normal reads and records `deleted`/`deletedBy`.
- Deleting a pilot hides its owned records; deleting a log hides its tracks.
- Entities and services compile, and updated unit tests cover audit writes and cascade.
