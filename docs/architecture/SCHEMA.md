# Logical PostgreSQL schema

Use four logical databases with separate non-owner runtime roles, per-database migration credentials and no cross-service SQL. Revoke default public database access where applicable and grant each runtime role only the local operations it uses. Use UUID identifiers, `timestamptz` with UTC API values, constrained status and type values, and positive `bigint` versions. Each list or worker scan needs a matching index and a bounded limit. This schema guides future Goose migrations.

## Command

| Relation | Keys, columns and constraints |
|---|---|
| `users` | PK `subject_id`; ciphertext columns for name, email, age, ZIP and country; wrapped DEK envelope; version, state (`active` or `pending_deletion`), created/updated/expiry times. Partial index on `(expires_at, subject_id)` for active subjects. |
| `resource_grants` | PK `(subject_id, issuer, principal_id, scope)`; local FK to user. Grant and mutation changes for existing subjects serialize on the user row. |
| `deletion_requests` | PK `request_id`; unique `subject_id`; requester issuer and ID, deletion version, accepted time. Supports authorized duplicate DELETE and status lookup after user-row erase. |
| `deletion_markers` | PK `subject_id`; deletion version and erased time. Request mapping and marker survive profile deletion and fence ID reuse. |
| `outbox_events` | PK `event_id`; unique `(subject_id, aggregate_version)`; typed notification metadata, optional deletion request ID constrained by event type, publication timestamp, attempts, due time, lease token/expiry, sanitized error code and redrive state. Partial due index for unresolved work. Retained rows have no user FK. |

POST creates user, creator grants and first outbox row together. PATCH rechecks active state, resource grant and version inside the write transaction, then updates the row and inserts its notification. DELETE locks the same row, rechecks authorization, and commits pending state, next version, durable request and outbox. Erase verifies the pending tuple and commits profile, key and grants removal with the marker. Publisher claims work with short row locks and leases, publishes outside SQL, then marks published only with the same live lease token after a broker ACK.

## Query

| Relation | Keys, columns and constraints |
|---|---|
| `projection_subject_state` | PK `subject_id`; last applied version, tombstone flag, deletion request ID and deletion version when fenced, update time. The row exists even if only erase was observed. |
| `support_projection` | PK/local FK `subject_id`; version and generation; encrypted contact fields and wrapped DEK envelope. |
| `analytics_projection` | PK/local FK `subject_id`; version and generation; encrypted minimized payload and wrapped DEK envelope. |
| `processed_events` | PK `event_id`; completion time. Timestamp index supports prunable receipts. |

Apply each subject's purpose projections and inbox receipt in one local transaction under the state-row lock. The worker fetches both purpose views and retries if their source versions or generation revisions differ. The shared generation revision identifies the projection rules for both views. An erase removes both projections and persists the tombstone. Workers create the state row safely under concurrency, and every projection update checks it before writing.

## Privacy

| Relation | Keys, columns and constraints |
|---|---|
| `policies` | PK `(policy_key, version)`; typed binding to principal, operation and purpose; validated field allowlist, transforms, generation, consent rule and retention. One active revision per policy key. |
| `subject_state` | PK `subject_id`; tombstone, deletion version and request ID when erased. Shared lock for consent mutations, issuance and erase. |
| `consents` | PK `(subject_id, purpose)`; local state FK, current decision, optional expiry, monotonic version. |
| `subject_tokens` | PK `(subject_id, scope)`; local state FK, token ciphertext and wrapped DEK envelope; unique SHA-256 digest of the random 256-bit token for collision handling. Digest is internal metadata. |

Resolve concurrent token requests by locking subject state, reading the existing scoped mapping or inserting one. On a digest collision, retry with fresh randomness. Erase removes token and consent rows and commits a tombstone even when no child rows exist.

## Lifecycle

| Relation | Keys, columns and constraints |
|---|---|
| `workflows` | PK `request_id`; unique `subject_id`; deletion version, state and timestamps. |
| `workflow_steps` | PK `(request_id, service_name)`; local workflow FK; constrained Command, Query or Privacy service; state, attempts, due time, lease token/expiry, last safe error code and completion time. Partial due index for claimable steps. |
| `processed_events` | PK `event_id`; completion timestamp. |

Insert the workflow, three steps and inbox receipt in one transaction. Claim steps with short leases. Complete a step only for the live lease token. Transition workflow status under its row lock and mark completed only when all three receipts are durable.

## Common storage rules

Command, Query and Privacy each keep a local key usage table keyed by KEK ID/version with a monotonic reservation counter. Reserve wrapping budget durably before encrypting and account for abandoned work. Format each ciphertext with a version, nonce and authentication tag. Store wrapped DEK key identifiers and wrap format alongside the ciphertext. Separate encryption domains even within a service. Any quarantine record holds a sanitized error category, receipt time and limited broker reference. Protect routing and status metadata as linkable data. See the [threat model](../privacy/THREAT_MODEL.md) for purge and restore conditions.
