# Entity Audit Trail Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add per-entity create/update/delete metadata to six API entities and make deletes soft with cascading records.

**Architecture:** Each entity declares six independent columns. TypeORM date decorators supply timestamps, while controllers resolve the JWT actor and pass it to services. Deletes run in a transaction that stamps the parent and its owned rows with one `deleted` timestamp and actor.

**Tech Stack:** NestJS 11, TypeORM, better-sqlite3, Jest, TypeScript.

**Spec:** `openspec/changes/add-entity-metadata-fields/specs/entity-audit-trail/spec.md` and `openspec/changes/add-entity-metadata-fields/design.md`

## Global Constraints

- The six fields MUST be declared individually per entity; no base class, mixin, or embedded group.
- Column names MUST be exactly `created`, `createdBy`, `updated`, `updatedBy`, `deleted`, `deletedBy`.
- Do not add runtime dependencies.
- `deleted` MUST be a nullable timestamp mapped by `@DeleteDateColumn`.
- Actor precedence MUST be `email` → `preferred_username` → `sub` → null.
- Track KML blobs MUST remain on soft delete.
- Existing rows MUST be preserved by the migration; `created`/`updated` backfilled, `*By` left null.
- Restore/purge endpoints and certificate module wiring are out of scope.
- Run commands from `api/` unless a step says otherwise.

## Review Focus

- `Repository.update()` bypasses soft-delete filters, so update/delete paths MUST first load the row through a normal repository read and treat a missing row as not found.
- Cascade updates target raw foreign-key columns (`pilotId`, `logId`); verify the SQL column names after the migration.
- Every mutable endorsement endpoint MUST be guarded before actor capture, otherwise `*By` is silently null.
- Soft-deleting a pilot must stamp all four child tables in the same transaction, not just logs.
- SQLite migrations may rebuild tables; row counts and foreign keys must survive.

---

### Task 1: Audit actor helpers

**Files:**
- Create: `api/src/audit/jwt-payload.interface.ts`
- Create: `api/src/audit/resolve-actor.ts`
- Create: `api/src/audit/current-user.decorator.ts`
- Test: `api/src/audit/resolve-actor.spec.ts`

**Interfaces:**
- Produces: `JwtPayload { email?: string; preferred_username?: string; sub?: string }`
- Produces: `resolveActor(user: JwtPayload | null | undefined): string | null`
- Produces: `CurrentUser` parameter decorator returning the request user

- [ ] **Step 1: Write the failing test**

```typescript
import { resolveActor } from './resolve-actor';

describe('resolveActor', () => {
  it('prefers email', () => {
    expect(resolveActor({ email: 'a@example.com', preferred_username: 'b', sub: 'c' })).toBe('a@example.com');
  });

  it('falls back to preferred_username', () => {
    expect(resolveActor({ preferred_username: 'b', sub: 'c' })).toBe('b');
  });

  it('falls back to sub', () => {
    expect(resolveActor({ sub: 'c' })).toBe('c');
  });

  it('returns null when no claim exists', () => {
    expect(resolveActor(undefined)).toBeNull();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `npx jest resolve-actor.spec.ts --runInBand`
Expected: FAIL because `./resolve-actor` does not exist.

- [ ] **Step 3: Implement the helper, type, and decorator**

Create `jwt-payload.interface.ts` with the three optional claims. Create `resolve-actor.ts` returning the first non-empty claim or null. Create `current-user.decorator.ts` with `createParamDecorator` reading `ctx.switchToHttp().getRequest().user`.

- [ ] **Step 4: Run the test and verify it passes**

Run: `npx jest resolve-actor.spec.ts --runInBand`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add api/src/audit
git commit -m "feat(api): add audit actor helpers"
```

---

### Task 2: Entity lifecycle fields

**Files:**
- Modify: `api/src/certificate/certificate.entity.ts`
- Modify: `api/src/endorsement/endorsement.entity.ts`
- Modify: `api/src/log/log.entity.ts`
- Modify: `api/src/medical/medical.entity.ts`
- Modify: `api/src/pilot/pilot.entity.ts`
- Modify: `api/src/track/track.entity.ts`
- Test: `api/src/database/entity-audit-fields.spec.ts`

**Interfaces:**
- Produces: every in-scope entity has `created: Date`, `createdBy: string | null`, `updated: Date`, `updatedBy: string | null`, `deleted: Date | null`, `deletedBy: string | null`

- [ ] **Step 1: Write the failing metadata test**

```typescript
import { getMetadataArgsStorage } from 'typeorm';
import { CertificateEntity } from '../certificate/certificate.entity';
import { EndorsementEntity } from '../endorsement/endorsement.entity';
import { LogEntity } from '../log/log.entity';
import { MedicalEntity } from '../medical/medical.entity';
import { PilotEntity } from '../pilot/pilot.entity';
import { TrackEntity } from '../track/track.entity';

const entities = [CertificateEntity, EndorsementEntity, LogEntity, MedicalEntity, PilotEntity, TrackEntity];

describe('entity lifecycle metadata', () => {
  it.each(entities)('%p declares all six columns', (entity) => {
    const columns = getMetadataArgsStorage()
      .columns.filter((column) => column.target === entity)
      .map((column) => column.options.name ?? column.propertyName);

    expect(columns).toEqual(expect.arrayContaining(['created', 'createdBy', 'updated', 'updatedBy', 'deleted', 'deletedBy']));
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `npx jest entity-audit-fields.spec.ts --runInBand`
Expected: FAIL listing the missing column names.

- [ ] **Step 3: Add the six fields to each entity**

Import `CreateDateColumn`, `UpdateDateColumn`, and `DeleteDateColumn`. In every entity add:

```typescript
@CreateDateColumn({ name: 'created' })
created: Date;

@UpdateDateColumn({ name: 'updated' })
updated: Date;

@DeleteDateColumn({ name: 'deleted', nullable: true })
deleted: Date | null;

@Column({ nullable: true })
createdBy: string | null;

@Column({ nullable: true })
updatedBy: string | null;

@Column({ nullable: true })
deletedBy: string | null;
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `npx jest entity-audit-fields.spec.ts --runInBand`
Expected: PASS for all six entities.

- [ ] **Step 5: Commit**

```bash
git add api/src/*/*.entity.ts api/src/database/entity-audit-fields.spec.ts
git commit -m "feat(api): add lifecycle fields to entities"
```

---

### Task 3: Database migration

**Files:**
- Create: `api/src/database/migrations/<timestamp>-add_entity_lifecycle_metadata.ts`

**Interfaces:**
- Consumes: the entity fields from Task 2
- Produces: a migration adding the 36 columns and backfilling timestamps

- [ ] **Step 1: Generate the migration**

Run: `npm run migration:generate -- src/database/migrations/AddEntityLifecycleMetadata`
Expected: a new timestamped migration file in `api/src/database/migrations/`.

- [ ] **Step 2: Review SQLite table rebuilds**

Open the generated file and confirm each table copy lists every existing column and the six new ones. SQLite cannot add non-constant defaults, so table rebuilds are expected.

- [ ] **Step 3: Add the timestamp backfill**

In `up`, after the new columns exist, set legacy rows with a constant captured at the top of the method:

```typescript
const migratedAt = new Date().toISOString();
await queryRunner.query(`UPDATE "pilots" SET "created" = ?, "updated" = ? WHERE "created" IS NULL`, [migratedAt, migratedAt]);
```

Repeat for `certificates`, `endorsements`, `logs`, `medical`, and `tracks`. Do not backfill any `*By` field.

- [ ] **Step 4: Build and inspect the migration output**

Run: `npm run build`
Expected: SUCCESS with `dist/database/migrations/<timestamp>-add_entity_lifecycle_metadata.js`.

- [ ] **Step 5: Verify against a database copy**

Copy the configured `DB_PATH` file to a scratch path, set `DB_PATH` to the copy, run `npm run migration:run`, then compare row counts and confirm `created`/`updated` are non-null and `*By` is null. Restore the original path afterward.

- [ ] **Step 6: Commit**

```bash
git add api/src/database/migrations
git commit -m "feat(api): migrate lifecycle metadata columns"
```

---

### Task 4: Pilot create and update audit

**Files:**
- Modify: `api/src/pilot/pilot.service.ts`
- Modify: `api/src/pilot/pilot.controller.ts`
- Test: `api/src/pilot/pilot.service.spec.ts`
- Test: `api/src/pilot/pilot.controller.spec.ts`

**Interfaces:**
- Produces: `PilotService.create(pilot: PilotDto, actor: string | null): Promise<PilotDto>`
- Produces: `PilotService.update(id: string, pilotDto: PilotDto, actor: string | null): Promise<PilotDto>`
- Consumes: `resolveActor`, `CurrentUser`, `JwtPayload` from Task 1

- [ ] **Step 1: Add the failing service tests**

In `pilot.service.spec.ts`, update create to call `service.create(pilotDto, 'actor@example.com')` and assert the saved object contains `createdBy` and `updatedBy` equal to the actor. Update the update test to call `service.update(id, pilotDto, 'actor@example.com')` and assert `updatedBy` is set.

- [ ] **Step 2: Run the service tests and verify they fail**

Run: `npx jest pilot.service.spec.ts --runInBand`
Expected: FAIL because the service signatures still take one or two arguments.

- [ ] **Step 3: Implement actor writes**

In `create`, save `{ ...pilot, createdBy: actor, updatedBy: actor }`. In `update`, after `Object.assign`, set `pilotEntityUpdated.updatedBy = actor` before save.

- [ ] **Step 4: Thread the actor through the controller**

Import `CurrentUser`, `resolveActor`, and `JwtPayload`. Change create to `create(@Body() pilotDto: PilotDto, @CurrentUser() user: JwtPayload)` and call `this.pilotService.create(pilotDto, resolveActor(user))`. Do the same for update.

- [ ] **Step 5: Update controller tests and run them**

Change calls to `controller.create(pilotDto, { email: 'actor@example.com' })` and `controller.update(id, pilotDto, { email: 'actor@example.com' })`; assert the service receives the resolved actor.

Run: `npx jest pilot.service.spec.ts pilot.controller.spec.ts --runInBand`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add api/src/pilot
git commit -m "feat(api): audit pilot create and update"
```

---

### Task 5: Pilot soft-delete cascade

**Files:**
- Modify: `api/src/pilot/pilot.service.ts`
- Test: `api/src/pilot/pilot.service.spec.ts`

**Interfaces:**
- Produces: `PilotService.delete(id: string, actor: string | null): Promise<UpdateResult>`
- Consumes: `PilotEntity`, `LogEntity`, `CertificateEntity`, `EndorsementEntity`, `MedicalEntity`

- [ ] **Step 1: Add the failing cascade test**

Add a test that stubs `pilotRepository.manager.transaction` to invoke its callback with a mock manager. The mock manager's `getRepository` returns `{ findOneBy: () => pilot, update: jest.fn().mockResolvedValue({ affected: 1 }) }` for `PilotEntity`, and `createQueryBuilder` returns a chain whose `execute` resolves `{ affected: 1 }`. Assert `service.delete(id, 'actor@example.com')` stamps the pilot and calls a child update for `LogEntity`, `CertificateEntity`, `EndorsementEntity`, and `MedicalEntity` with the same `Date` instance and actor.

Add a second test where `findOneBy` resolves null and assert `CustomError` with status 404 and no update calls.

- [ ] **Step 2: Run the test and verify it fails**

Run: `npx jest pilot.service.spec.ts --runInBand`
Expected: FAIL because delete is still a hard delete.

- [ ] **Step 3: Implement the transactional soft delete**

Use `const deleted = new Date();` then `this.pilotRepository.manager.transaction`. Inside, load the pilot with `findOneBy({ id })`; throw `new CustomError('Pilot not found', 'Not found', 404)` when missing. Call `update` on the pilot with `{ deleted, deletedBy: actor }`, then for each child entity run:

```typescript
await manager
  .createQueryBuilder()
  .update(LogEntity)
  .set({ deleted, deletedBy: actor })
  .where('pilotId = :id', { id })
  .execute();
```

Repeat for certificates, endorsements, and medical. Return the pilot update result.

- [ ] **Step 4: Run the tests and verify they pass**

Run: `npx jest pilot.service.spec.ts --runInBand`
Expected: PASS for the cascade and not-found cases.

- [ ] **Step 5: Commit**

```bash
git add api/src/pilot
git commit -m "feat(api): cascade pilot soft delete"
```

---

### Task 6: Log create and update audit

**Files:**
- Modify: `api/src/log/log.service.ts`
- Modify: `api/src/log/log.controller.ts`
- Test: `api/src/log/log.service.spec.ts`
- Test: `api/src/log/log.controller.spec.ts`

**Interfaces:**
- Produces: `LogService.create(logDto: LogDto, actor: string | null): Promise<LogDto>`
- Produces: `LogService.update(id: string, logDto: LogDto, actor: string | null): Promise<LogDto>`

- [ ] **Step 1: Add the failing service tests**

Change the create test to call `service.create(logDto, 'actor@example.com')` and assert the saved object contains both actor fields. Change the update test to pass the actor and assert `updatedBy` is set while `createdBy` is unchanged.

- [ ] **Step 2: Run the tests and verify they fail**

Run: `npx jest log.service.spec.ts --runInBand`
Expected: FAIL on the changed signatures.

- [ ] **Step 3: Implement the actor writes**

In `create`, save `{ ...logDto, createdBy: actor, updatedBy: actor }`. In `update`, set `updatedBy` on the merged entity before save.

- [ ] **Step 4: Thread the actor through the controller**

Add `@CurrentUser() user: JwtPayload` to create and update and pass `resolveActor(user)` to the service. Update the controller spec calls to include `{ email: 'actor@example.com' }`.

- [ ] **Step 5: Run the tests and verify they pass**

Run: `npx jest log.service.spec.ts log.controller.spec.ts --runInBand`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add api/src/log
git commit -m "feat(api): audit log create and update"
```

---

### Task 7: Log soft-delete cascade to tracks

**Files:**
- Modify: `api/src/log/log.service.ts`
- Modify: `api/src/log/log.module.ts`
- Test: `api/src/log/log.service.spec.ts`
- Test: `api/src/log/log.controller.spec.ts`

**Interfaces:**
- Produces: `LogService.delete(id: string, actor: string | null): Promise<UpdateResult>`
- Consumes: `TrackEntity`

- [ ] **Step 1: Add the failing cascade test**

Replace the hard-delete assertion with a test that stubs `logRepository.manager.transaction` and a mock manager. Assert the log update and a track update receive the same `deleted` Date and actor. Assert `fileService.deleteFolder` is **not** called and the KML file remains.

Add a not-found test where the log lookup returns null.

- [ ] **Step 2: Run the test and verify it fails**

Run: `npx jest log.service.spec.ts --runInBand`
Expected: FAIL because the service still calls `deleteFolder` and `delete`.

- [ ] **Step 3: Implement the transactional soft delete**

Load the log with `findOneBy({ id })`, throw `CustomError('Log not found', 'Not found', 404)` when missing, update the log with `{ deleted, deletedBy: actor }`, then update `TrackEntity` rows with `.where('logId = :id', { id })`. Return the log update result.

- [ ] **Step 4: Remove the unused file deletion**

Delete the `fileService.deleteFolder` call. If `FileService` is no longer used by `LogService`, remove the constructor injection and its provider from `LogModule`; keep `FileService` in `TrackModule`.

- [ ] **Step 5: Thread the actor through the controller**

Add `@CurrentUser()` to `LogController.delete` and pass the resolved actor. Update controller spec calls.

- [ ] **Step 6: Run the tests and verify they pass**

Run: `npx jest log.service.spec.ts log.controller.spec.ts --runInBand`
Expected: PASS, including the assertion that the blob is retained.

- [ ] **Step 7: Commit**

```bash
git add api/src/log
git commit -m "feat(api): cascade log soft delete to tracks"
```

---

### Task 8: Medical and endorsement audits

**Files:**
- Modify: `api/src/medical/medical.service.ts`
- Modify: `api/src/medical/medical.controller.ts`
- Modify: `api/src/endorsement/endorsement.service.ts`
- Modify: `api/src/endorsement/endorsement.controller.ts`
- Test: `api/src/medical/medical.service.spec.ts`
- Test: `api/src/medical/medical.controller.spec.ts`
- Test: `api/src/endorsement/endorsement.service.spec.ts`
- Test: `api/src/endorsement/endorsement.controller.spec.ts`

**Interfaces:**
- Produces: medical and endorsement `create(dto, actor)`, `update(id, dto, actor)`, `delete(id, actor)`
- Produces: endorsement mutations guarded by `AuthGuard`

- [ ] **Step 1: Write failing service tests**

For each service, assert create calls `insert` with `createdBy`/`updatedBy`; update resolves the row first and calls `update` with `updatedBy`; delete resolves the row first and calls `update` with `deleted`/`deletedBy`. Assert a missing row throws `CustomError` 404 and no write occurs.

- [ ] **Step 2: Run the tests and verify they fail**

Run: `npx jest medical.service.spec.ts endorsement.service.spec.ts --runInBand`
Expected: FAIL because the specs and signatures do not exist or do not match.

- [ ] **Step 3: Implement the service changes**

Add actor parameters, use normal reads for existence checks, write `updatedBy`/`deletedBy`, and throw the existing `CustomError` shape when a row is missing. Use a single `const deleted = new Date()` per delete.

- [ ] **Step 4: Thread actors and guard endorsements**

Add `@CurrentUser()` to medical and endorsement mutations and pass `resolveActor(user)`. Add `@UseGuards(AuthGuard)` and the `AuthGuard` import to endorsement `@Post`, `@Put`, and `@Delete`; leave reads unchanged.

- [ ] **Step 5: Add controller tests**

Update the new controller specs to pass `{ email: 'actor@example.com' }` and assert the service receives it. Add an endorsement controller test that verifies the guard metadata or that the mutation method is decorated.

- [ ] **Step 6: Run the tests and verify they pass**

Run: `npx jest medical endorsement --runInBand`
Expected: PASS.

- [ ] **Step 7: Commit**

```bash
git add api/src/medical api/src/endorsement
git commit -m "feat(api): audit medical and endorsement records"
```

---

### Task 9: Track audit and retained blob

**Files:**
- Modify: `api/src/track/track.service.ts`
- Modify: `api/src/track/track.controller.ts`
- Test: `api/src/track/track.service.spec.ts`
- Test: `api/src/track/track.controller.spec.ts`

**Interfaces:**
- Produces: `TrackService.create(logId: string, order: number, file: Express.Multer.File, actor: string | null): Promise<InsertResult>`
- Produces: `TrackService.update(id: string, track: TrackDto, actor: string | null): Promise<UpdateResult>`
- Produces: `TrackService.delete(id: string, actor: string | null): Promise<UpdateResult>`

- [ ] **Step 1: Add the failing service tests**

Update create to pass the actor and assert the inserted track has `createdBy`/`updatedBy`. Update update to pass the actor and assert `updatedBy`. Replace delete with a test asserting the track row is updated with `deleted`/`deletedBy` and `fileService.deleteFile` is **not** called. Add a check that a missing track throws `CustomError` 404.

- [ ] **Step 2: Run the tests and verify they fail**

Run: `npx jest track.service.spec.ts --runInBand`
Expected: FAIL on signatures and the missing blob-retention behavior.

- [ ] **Step 3: Implement the service changes**

Add actor to create, update, and delete. In delete, load the track by id, throw 404 when absent, then update `{ deleted: new Date(), deletedBy: actor }`. Do not call `fileService.deleteFile`.

- [ ] **Step 4: Thread the actor through the controller**

Add `@CurrentUser()` to create and delete. Keep the route parameters for client compatibility but call `service.delete(id, resolveActor(user))`. Update controller tests accordingly.

- [ ] **Step 5: Run the tests and verify they pass**

Run: `npx jest track.service.spec.ts track.controller.spec.ts --runInBand`
Expected: PASS, including the assertion that no file is deleted.

- [ ] **Step 6: Commit**

```bash
git add api/src/track
git commit -m "feat(api): audit tracks and retain blobs on soft delete"
```

---

### Task 10: Full verification

**Files:**
- Review: all modified API files
- Review: `openspec/changes/add-entity-metadata-fields/`

- [ ] **Step 1: Run the full API test suite**

Run: `npm test -- --runInBand`
Expected: PASS with no skipped audit or cascade tests.

- [ ] **Step 2: Run the API build**

Run: `npm run build`
Expected: SUCCESS.

- [ ] **Step 3: Verify migration on a database copy**

Copy the configured `DB_PATH`, point `DB_PATH` at the copy, run `npm run migration:run`, then confirm: all six tables keep their row counts, all existing rows have `created`/`updated`, and all `*By` fields are null.

- [ ] **Step 4: Exercise the running API on the copy**

Start the API against the copy and, with a valid token, create, update, and delete a pilot and a log. Confirm deleted rows and cascaded children disappear from normal reads; confirm a deleted track's blob still downloads with its original URL.

- [ ] **Step 5: Validate the OpenSpec change**

Run from the repository root: `openspec validate "add-entity-metadata-fields"`
Expected: `Change 'add-entity-metadata-fields' is valid`.

- [ ] **Step 6: Commit the final fixes**

```bash
git add -A
git commit -m "test(api): verify entity audit trail behavior"
```
