## ADDED Requirements

### Requirement: Entity lifecycle metadata

The `certificate`, `endorsement`, `log`, `medical`, `pilot`, and `track` entities SHALL
each persist six independent lifecycle fields: `created`, `createdBy`, `updated`,
`updatedBy`, `deleted`, and `deletedBy`. The fields MUST NOT be combined into a shared
base class, mixin, or composite type.

#### Scenario: All six entities expose the lifecycle fields

- **WHEN** the API schema is inspected after migration
- **THEN** each of the six tables has the columns `created`, `createdBy`, `updated`, `updatedBy`, `deleted`, and `deletedBy`
- **AND** each entity declares those fields individually

### Requirement: Create records lifecycle metadata

The API SHALL record timestamps and the authenticated actor when a record is created.
`created` and `updated` MUST be populated, `createdBy` and `updatedBy` MUST equal the
actor, and `deleted` and `deletedBy` MUST remain null.

#### Scenario: Authenticated create records the actor and timestamps

- **WHEN** an authenticated user creates a pilot, log, medical record, endorsement, or track
- **THEN** the stored row has non-null `created` and `updated`
- **AND** `createdBy` and `updatedBy` equal the actor identity from the JWT
- **AND** `deleted` and `deletedBy` are null

#### Scenario: Unauthenticated create is rejected

- **WHEN** a request reaches a guarded create endpoint without a valid bearer token
- **THEN** the API responds with 401
- **AND** no row is created

### Requirement: Update records lifecycle metadata

The API SHALL refresh `updated` and set `updatedBy` to the authenticated actor when a
record is updated. `created` and `createdBy` MUST NOT change, and `updated` MUST be at
least as recent as the previous value.

#### Scenario: Authenticated update records the actor and refresh timestamp

- **WHEN** an authenticated user updates an existing record with a valid payload
- **THEN** `updated` is refreshed and `updatedBy` equals the actor identity from the JWT
- **AND** `created` and `createdBy` are unchanged
- **AND** `deleted` remains null

#### Scenario: Updating a deleted record has no effect

- **WHEN** an authenticated user attempts to update a record whose `deleted` is set
- **THEN** the API responds as if the record does not exist
- **AND** the stored row is unchanged

### Requirement: Soft delete behavior

Deleting a record SHALL mark it as deleted instead of removing the row. The API MUST set
`deleted` and `deletedBy`, and MUST exclude the record from normal reads and lists.

#### Scenario: Deleting a record marks it instead of removing it

- **WHEN** an authenticated user deletes an existing record
- **THEN** the row still exists with non-null `deleted` and `deletedBy` equal to the actor
- **AND** subsequent normal reads and lists do not return the record

#### Scenario: Deleting an already deleted record has no effect

- **WHEN** an authenticated user deletes a record that is already soft-deleted
- **THEN** the API responds as if the record does not exist
- **AND** the stored `deleted` and `deletedBy` values are unchanged

#### Scenario: Deleted tracks retain their stored file

- **WHEN** a track is soft-deleted
- **THEN** its KML blob remains in storage
- **AND** the track row is excluded from normal reads

### Requirement: Cascading soft delete

Deleting a parent record SHALL soft-delete its owned records in the same transaction with
the same `deleted` timestamp and `deletedBy` value. Deleting a pilot MUST cascade to its
logs, certificates, endorsements, and medical records; deleting a log MUST cascade to its
tracks.

#### Scenario: Deleting a pilot cascades to owned records

- **WHEN** an authenticated user deletes a pilot
- **THEN** the pilot and all of its logs, certificates, endorsements, and medical records receive the same `deleted` timestamp and `deletedBy`
- **AND** none of those records appear in normal reads

#### Scenario: Deleting a log cascades to its tracks

- **WHEN** an authenticated user deletes a log
- **THEN** the log and all of its tracks receive the same `deleted` timestamp and `deletedBy`
- **AND** the tracks are excluded from normal reads

#### Scenario: Deleting a child does not affect the parent

- **WHEN** an authenticated user deletes a track or a medical record directly
- **THEN** only that record is soft-deleted
- **AND** its parent log or pilot remains active

### Requirement: Audit actor identity

Audited writes SHALL use the authenticated identity from the JWT. The actor MUST be
resolved from `email`, falling back to `preferred_username`, then `sub`. Endorsement
create, update, and delete endpoints MUST require authentication so that the actor can be
recorded.

#### Scenario: Actor resolves from email

- **WHEN** a write is performed with a JWT that contains an `email` claim
- **THEN** the `*By` field records the email value

#### Scenario: Actor falls back to another claim

- **WHEN** a write is performed with a JWT that lacks `email` but contains `preferred_username` or `sub`
- **THEN** the `*By` field records the first available fallback claim

#### Scenario: Endorsement mutations require authentication

- **WHEN** an unauthenticated request attempts to create, update, or delete an endorsement
- **THEN** the API responds with 401
- **AND** no endorsement row is written

### Requirement: Migration preserves existing data

The change SHALL include a migration that adds the lifecycle columns to all six tables
without losing existing rows. Pre-existing rows MUST receive the migration timestamp for
`created` and `updated`, and their `createdBy`, `updatedBy`, `deletedBy`, and `deleted`
values MUST remain null.

#### Scenario: Migration runs against a populated database

- **WHEN** the migration is applied to a database containing existing pilots, logs, tracks, certificates, endorsements, and medical records
- **THEN** every existing row remains present
- **AND** each row has non-null `created` and `updated`
- **AND** each row has null `createdBy`, `updatedBy`, `deleted`, and `deletedBy`

#### Scenario: Migration can be reverted

- **WHEN** the migration is reverted
- **THEN** the six lifecycle columns are removed
- **AND** previously soft-deleted rows are present again under the old schema
