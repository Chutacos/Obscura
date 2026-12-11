# Service contracts

Phase 1 design for REST v1, internal protobuf v1 and event schema v1. OpenAPI, protobuf definitions and generated code land with their implementing phases.

## Public HTTP

Use Command at `http://127.0.0.1:8080` and Query at `http://127.0.0.1:8081` locally. Require a signed access token with the expected algorithm, issuer, audience, expiration, subject and operation scope. Grant keys include issuer and subject. Resolve purpose from seeded identity and scope bindings. Use synthetic identities, a development signing key outside source control, and a pinned verification key. Public identity and service identity have separate audiences and credentials.

| Method and path | Owner | Contract and first phase |
|---|---|---|
| `POST /api/v1/users` | Command | Phase 2. Accept `name`, `email`, `age`, `zip`, `country` subject to the collection allowlist. Generate UUID and creator grants in the write transaction. Return 201 with `id`, `version` and a strong numeric ETag in quotes. Retrying an ambiguous POST can create a second profile. |
| `PATCH /api/v1/users/{id}` | Command | Phase 2. Require one strong numeric `If-Match` ETag. Apply explicitly present allowed fields. Return 200 with `id`, `version` and the new ETag, or 412 for a stale version on an authorized active resource. |
| `GET /api/v1/users/{id}` | Query | Phase 3. Return current authorized DTO and projection version. Optional `min_version` requires at least that version. Return 409 with `Retry-After` when an authorized projection is missing, incompatible or behind the requested version. |
| `GET /api/v1/users` | Query | Phase 3. Return an authorized page with default size 20 and maximum 100. Scan at most 100 candidate rows in a request. The continuation advances over examined candidates, so a page can be short or empty with a next cursor. Bind an opaque authenticated cursor to the caller and purpose. Return 503 for failed authority checks on the scanned batch. |
| `DELETE /api/v1/users/{id}` | Command | Phase 4. Require deletion scope and resource authorization. Return 202 with `request_id` and Query's status URL after commit. An authorized repeat returns the original mapping, including after live-row erase. |
| `GET /api/v1/deletion-requests/{id}` | Query | Phase 4. Owner or explicit status grant only. Return request ID and state (`pending`, `in_progress`, `retrying`, `requires_attention`, `completed`). Consult Command's request mapping even before Lifecycle has a workflow row. |
| `POST/DELETE /api/v1/users/{id}/consents/{purpose}` | Command | Optional consent demonstration. Check consent scope and subject grant, forward the restricted mutation to Privacy, and return 204 after durable success there. |
| `POST /api/v1/dataset-releases` | Query | Phase 5. Bounded admin-scoped release with current per-subject authorization. |
| `GET /healthz`, `GET /readyz`, `GET /metrics` | Each | Liveness checks the running process. Readiness reflects availability to serve the service's primary API. Command can accept otherwise authorized writes during a broker outage. Expose metrics internally. |

Limit request bodies to 16 KiB initially. Decode one JSON object and reject duplicate keys, unknown or disallowed fields, and trailing content. Treat ZIP as a five-digit string with leading zeroes preserved. Validate age as an integer from 0 to 120 and restrict the initial US ZIP schema to country `US`. Derive expiry server-side from collection policy. Disallow empty PATCH and null field values in v1. Start with 400 for malformed input, 401 for invalid identity, 403 for missing operation scope, 404 for absent or concealed resource, 413 for oversized bodies, 422 for prohibited or invalid fields, 428 for missing PATCH precondition, 503 for unavailable dependencies, and generic 500 for internal faults. Return stable error codes without echoing input.

Support responses disclose only authorized name/email and version. Analytics discloses only authorized scoped token, five-year age band, ZIP prefix with `**`, country and version. Marketing, if added, uses a restricted subset of the support projection with current consent. List uses the same DTO and field rules per row. Resolve projection generation compatibility and current authority before decrypting authorized fields. Use generic pending/denial responses without exposing subject state.

## Internal gRPC

Authenticate peer services with local mTLS and authorize each RPC against service identity. For calls acting for an application, forward the original public credential only to trusted authorities that verify it, including the originating audience and operation binding. The service principal controls RPC access. The validated public principal controls application access. Give each call a deadline and limit message size and batch length.

| Owner | RPCs | Caller and effect |
|---|---|---|
| Command | `CheckSubjectAccess`, `BatchCheckSubjectAccess` | Query API for current grant and lifecycle. Privacy may use a separate lifecycle-only lookup restricted to tokenization. |
| Command | `GetProjectionSnapshot`, `ListProjectionSubjects` | Query worker only. Typed support or analytics view, actual version, and generation. Command verifies current generation policy and applies required transformations before reply. Pending or erased returns only state and version. Bounded enumeration supports quiesced rebuild. |
| Command | `GetDeletionRequest` | Lifecycle, acting for the authenticated requester. Returns the durable identity mapping and deletion version after status authorization. |
| Command | `EraseSubjectData`, `ListExpiredSubjects`, `RequestExpiredSubjectDeletion` | Lifecycle worker only. Erase requires matching request, subject and deletion version. Expiry calls are Phase 5 and recheck expiry during deletion. |
| Privacy | `EvaluatePolicy` | Command for collection and projection generation, Query API for retrieval. Typed context includes operation and derived purpose, plus subject where applicable. Returns decision, fields, transforms, policy version, consent requirement, retention and approved generation. |
| Privacy | `GetOrCreateScopedToken` | Query worker only, for seeded projection scope. Check current Command lifecycle and Privacy scope policy before mutation. Serialize issuance against the local tombstone. |
| Privacy | `GrantConsent`, `RevokeConsent`, `EraseSubjectPrivacyData` | Consent commands require Command facade authorization and local subject fencing. Erase requires Lifecycle worker. |
| Query | `EraseSubjectProjections` | Lifecycle worker only. Confirm after both projections are erased and the fence is durable. |
| Lifecycle | `GetDeletionStatus` | Query API only. Verify status authorization via Command, then report workflow status or `pending` for a known request awaiting ingestion. |

Lifecycle authenticates delete notifications through broker authorization and passes request ID, subject ID and deletion version to all erase steps. Query and Privacy bind local confirmations to that tuple. Treat tuple conflicts as invariant failures and surface them for operator attention. Use sanitized gRPC status codes for invalid input, unauthenticated callers, forbidden operations, unavailable dependencies and failed preconditions.

## Notifications and recovery

Use the same v1 event ID across publication retries. The envelope contains `event_id`, `event_type`, `schema_version`, `subject_id`, `aggregate_version`, `occurred_at`, `correlation_id`, and `deletion_request_id` for deletion only. Use `user.created`, `user.updated`, `user.deletion_requested`. Keep all profile attributes, ciphertext, tokens and authentication material out of the broker. Give Command publish rights and give Query and Lifecycle access to their own filtered durable pull consumers.

Query consumes create/update notifications and requests the latest restricted snapshot. Retry and surface a source version below the notification version. Apply the actual active snapshot version if it advances and a tombstone is absent. An authoritative pending/deleted snapshot ends the notification as a durable no-op. The erase RPC establishes the local deletion fence and clears projections. ACK after a durable effect, a durable no-op, or a durable sanitized quarantine record for invalid messages. Lifecycle filters deletion notifications and commits the inbox, workflow and all three steps before ACK. Bound batch size, pending ACKs and retries. Surface exhausted attempts for redrive and keep unresolved deletions durable.

When a generation changes, block disclosure from incompatible projections. Pause projector and profile mutations during a bounded rebuild. Drain or reconcile the outbox, populate from current authorized snapshots, preserve all tombstones, then resume processing. Permit a same-version replacement only for an authorized rebuild of a changed generation under the same local subject lock.
