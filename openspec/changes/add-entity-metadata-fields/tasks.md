## 1. Audit plumbing

- [ ] 1.1 Add a `CurrentUser` parameter decorator that returns `req.user`
- [ ] 1.2 Add an `resolveActor` helper that returns `email`, then `preferred_username`, then `sub`, or null
- [ ] 1.3 Define a minimal JWT payload type for the actor fields

## 2. Entity lifecycle fields

- [ ] 2.1 Add the six individual lifecycle fields and imports to `CertificateEntity`
- [ ] 2.2 Add the six individual lifecycle fields and imports to `EndorsementEntity`
- [ ] 2.3 Add the six individual lifecycle fields and imports to `LogEntity`
- [ ] 2.4 Add the six individual lifecycle fields and imports to `MedicalEntity`
- [ ] 2.5 Add the six individual lifecycle fields and imports to `PilotEntity`
- [ ] 2.6 Add the six individual lifecycle fields and imports to `TrackEntity`

## 3. Migration

- [ ] 3.1 Generate a migration from the entity changes
- [ ] 3.2 Review the generated SQL for SQLite table rebuilds and confirm data is copied column by column
- [ ] 3.3 Backfill `created` and `updated` for existing rows with the migration timestamp
- [ ] 3.4 Verify the migration adds all 36 columns and changes no row counts on a seeded database copy
- [ ] 3.5 Verify the down migration restores the previous schema and row visibility

## 4. Create and update paths

- [ ] 4.1 Thread the actor through `PilotController` and populate `createdBy`/`updatedBy` in `PilotService`
- [ ] 4.2 Thread the actor through `LogController` and populate `createdBy`/`updatedBy` in `LogService`
- [ ] 4.3 Thread the actor through `MedicalController` and populate `createdBy`/`updatedBy` in `MedicalService`
- [ ] 4.4 Thread the actor through `EndorsementController` and populate `createdBy`/`updatedBy` in `EndorsementService`
- [ ] 4.5 Thread the actor through `TrackController` and populate `createdBy`/`updatedBy` in `TrackService`
- [ ] 4.6 Add `AuthGuard` to endorsement create, update, and delete endpoints
- [ ] 4.7 Make update paths treat soft-deleted rows as not found and leave them unchanged

## 5. Soft delete and cascade

- [ ] 5.1 Replace `PilotService.delete` with a transactional soft delete that cascades to logs, certificates, endorsements, and medical records
- [ ] 5.2 Replace `LogService.delete` with a transactional soft delete that cascades to tracks
- [ ] 5.3 Replace `MedicalService.delete` with a soft delete that records `deleted` and `deletedBy`
- [ ] 5.4 Replace `EndorsementService.delete` with a soft delete that records `deleted` and `deletedBy`
- [ ] 5.5 Replace `TrackService.delete` with a soft delete that records `deleted` and `deletedBy` and does not remove the KML blob
- [ ] 5.6 Make delete paths treat already-deleted rows as not found and preserve their existing values
- [ ] 5.7 Wire any additional repositories or entity imports required by the pilot and log cascades

## 6. Tests

- [ ] 6.1 Update existing service and controller mocks for the new method signatures and repository calls
- [ ] 6.2 Add tests for create setting `createdBy`/`updatedBy` and timestamps
- [ ] 6.3 Add tests for update setting `updatedBy` and treating deleted rows as absent
- [ ] 6.4 Add tests for pilot delete cascading to all four child entities
- [ ] 6.5 Add tests for log delete cascading to tracks
- [ ] 6.6 Add tests for leaf soft deletes and blob retention
- [ ] 6.7 Add tests for actor claim precedence and unauthenticated endorsement mutations

## 7. Verification

- [ ] 7.1 Run the API build and unit test suite
- [ ] 7.2 Run the migration against a copy of a populated database and exercise create, update, delete, and list flows
- [ ] 7.3 Confirm deleted records and cascaded children disappear from normal reads while their rows and track files remain
- [ ] 7.4 Confirm legacy rows have backfilled timestamps and null actor fields
- [ ] 7.5 Run `openspec validate "add-entity-metadata-fields"`
