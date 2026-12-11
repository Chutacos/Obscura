# Obscura — Master Codex implementation prompt

## 1. Mission and operating instructions

Act as a senior Go backend engineer, distributed systems architect, and privacy engineer. Build **Obscura**, a production-inspired, privacy-aware distributed CRUD backend. The audience is an engineer familiar with CQRS and Python backend development who is learning Go and wants a portfolio project demonstrating distributed systems and privacy engineering. Optimize for understandable, tested engineering depth rather than feature count. This is a synthetic-data demonstration, not a certified compliance product.

Read `ARCHITECTURE.md` and `PROJECT_ENGINEERING_GUIDE.md` if present. Treat this specification and those documents as a baseline; record any necessary deviations in ADRs and keep documents aligned with implementation. Inspect the repository and existing changes before editing. Never overwrite unrelated work, commit secrets, or run destructive cleanup without authorization. Select a supported stable Go release and compatible pinned tool/dependency versions based on the execution environment; record them. Do not fabricate test, benchmark, or security results. If tooling, Docker, networking, or execution permissions prevent validation, record the exact blocker and reproduction command.

Work incrementally. First produce a plan and `AGENTS.md` with build/test conventions, service boundaries, privacy invariants and verification rules; maintain `docs/IMPLEMENTATION_STATUS.md` with completed, pending, blocked, and verified tasks. Then implement successive vertical slices. Each phase must compile and be tested before moving on. Preserve usable intermediate states. Explain important choices in ADRs and prefer concrete typed Go functions and small consumer-defined interfaces over framework-like abstractions. Do not ask about minor implementation choices; resolve them with documented defaults. Escalate genuinely conflicting requirements or destructive operations.

## 2. Scope and priorities

**Core:** four independently runnable Go services (Command, Query, Privacy, Lifecycle); distributed CQRS with separate command and query models/stores; REST, gRPC, PostgreSQL, NATS JetStream; field-level authenticated encryption and envelope encryption; purpose-specific minimized projections; scoped tokenization; current policy/consent/resource authorization; durable outbox and versioned projections; asynchronous deletion; automated tests, failure demonstration, local deployment, documentation.

**Secondary, after core is verified:** bounded k-anonymity-oriented dataset release, automatic retention worker, KEK rewrapping demonstration, distributed tracing, modest load tests and replica scaling experiment. Keep these small; do not postpone core validation for them. Retention and observability are target deliverables even if implemented after the MVP.

**Stretch only:** blind indexes, managed KMS/Vault adapter, cryptographic erasure with independently destroyable keys, more advanced anonymization. Do not implement full event sourcing, Kafka, Kubernetes, Redis, service mesh, custom consensus, multi-region replication, frontend, full identity provider, regulatory certification, or differential privacy unless separately requested.

The project must not assert that CQRS requires multiple databases, that pseudonymization equals anonymity, or that deleting a live wrapped key guarantees cryptographic erasure. Demonstrate the stronger privacy controls that CQRS makes convenient, not claims of perfect privacy.

## 3. Stack and engineering conventions

- Go standard library `net/http`, `context`, `log/slog`, `crypto/aes`, `crypto/cipher`, `crypto/rand`; use vetted JWT and gRPC libraries. No custom cryptographic algorithms.
- PostgreSQL, pgx, sqlc, explicit migrations (choose Goose or golang-migrate); one local server may host four separate logical databases, with distinct least-privilege roles and credentials.
- NATS JetStream with persistent storage, explicit ACKs and durable consumers; use the supported client API.
- Protobuf definitions and generated gRPC stubs; OpenAPI for public REST; version contracts independently.
- Docker Compose, multi-stage Dockerfiles, health checks, persistent volumes, restricted network exposure; no cloud account required.
- OpenTelemetry and lightweight trace viewer (e.g. Jaeger), Prometheus-compatible metrics; k6 for system load tests, Go benchmarks for isolated algorithms.
- Standard Go testing, httptest, integration tests using real PostgreSQL and NATS (Testcontainers or isolated Compose), race detector, GitHub Actions, govulncheck.
- UTC timestamps; bounded payloads, pagination, worker concurrency, DB pools, retries and deadlines. Explicit constructors, cancellation, graceful shutdown, meaningful errors, sanitized response bodies. Use one root module unless compelling reasons arise.

## 4. Domain and trust model

Synthetic user profile: generated UUID, name, email, age, five-digit US ZIP, country, version, lifecycle state, created/updated timestamps, expiration. Direct identifiers and exact demographics are sensitive. IDs, tokens, country and generalized demographics can remain personal/linkable. Do not log or publish them unnecessarily. No real PII in seed data, examples, fixtures, traces or benchmarks.

Model authenticated application principals with issuer, audience, subject/client ID, expiry and scopes; explicit resource grants or ownership constrain access to subjects. Purposes are bound to principals and scopes, not arbitrary client headers. Support collection/admin, customer support, analytics, and a minimal consent-dependent marketing purpose if useful. Use explicit seeded grants and policies; avoid a generic policy language or full consent platform. Never confuse authentication, resource authorization, legal basis and purpose limitation. The consent demo is not a claim that all processing requires consent.

Lifecycle: active -> pending_deletion -> erased (represented by minimal durable marker). No transition back to active. IDs never reused. Maintain monotonic aggregate versions, conditional writes and deletion fencing. Define privacy invariant: a normal request whose authoritative authorization/lifecycle check occurs after revocation or accepted deletion must not disclose the subject. Requests already authorized and in flight may finish under documented semantics; cannot retract prior disclosures. Use a final authoritative check before disclosure where practical, but do not claim it makes response delivery atomic with revocation. Define equivalent guarantees for token creation and projection updates below.

## 5. Services and data ownership

### Command Service

Own authoritative user write model, subject grants, lifecycle and outbox. Expose public POST/PATCH/DELETE, internal projection snapshot, authoritative lifecycle/resource authorization lookup, idempotent local erase, bounded retention candidate lookup. Apply current collection/update policy through Privacy Service, strict validation, optimistic concurrency (ETag/If-Match or explicit version), and transactions. Encrypt sensitive fields before SQL persistence. Creation and mutation must commit with the corresponding outbox notification. No raw personal attributes in event payloads. Deletion authorization is explicitly owned by Command via trusted deletion scope and resource grant; it must not bypass authorization merely because Privacy is down. If the implemented authorization depends on unavailable Privacy, return 503 rather than accept. Return 202 only after durable pending-deletion transition and outbox insertion.

### Query Service

Own purpose-specific read models, projection worker, inbox and projection tombstones. Expose GET by ID and bounded cursor pagination, status lookup via Lifecycle RPC, optional bounded dataset release. Never read Command DB directly. All personal-data retrieval must first establish current identity, resource grant/lifecycle, and privacy policy/consent via authoritative services; check before decrypting or emitting data. Fail closed on uncertainty or dependency outage. Store encrypted support contact fields and minimized analytics fields; never put raw contact details or exact demographics in analytics projection. Marketing can reuse a limited authorized contact view; no extra store required. No lazy token creation on public GET: projection processing creates tokens through a controlled internal command. Read model synchronization is asynchronous and may lag. Return documented projection-pending response for an authorized subject whose projection is not ready; never fall back to raw write model. Optionally accept a minimum version and return 409/Retry-After when stale; do not promise read-your-writes without this contract. List authorization must be bounded and per-resource or batched; no unbounded disclosure.

### Privacy Service

Own policy versions, minimal consent state, scoped token vault and tombstones. Expose internal gRPC EvaluatePolicy, Grant/RevokeConsent (restricted), GetOrCreateScopedToken (projection principal only), EraseSubjectPrivacyData and appropriate health RPCs. Policy decision includes allowed operations, collection/retrieval fields, transforms, version, reason code, consent requirement, retention. Default deny; unknown policy, transform or operation fails closed. Bind caller identity and resource context securely. A policy evaluation is not sufficient resource authorization by itself. Apply consent changes immediately at the authoritative service; stale projections never override current policy. Do not log sensitive claims or data. Seed policies using migrations or explicit admin tool; avoid full policy administration UI.

### Lifecycle Service

Own deletion workflows, steps, inbox and retry leases. Consume deletion_requested from JetStream; persist workflow/inbox atomically before ACK. Orchestrate idempotent gRPC erase steps in Command, Query, Privacy. Mark completed only after durable confirmations from all three; never restore deleted data as compensation. Expose GetDeletionStatus to Query with resource authorization tied to durable request ownership. A status lookup before event arrival must use Command's durable request mapping and return pending, not a false 404/completed. Add bounded retention scheduler after core; candidate IDs are obtained through Command API, and expiration invokes the same deletion command. Use database work claiming and bounded concurrency across replicas.

### Storage ownership

`command_db`: users (ciphertext columns, version, state, expires_at), resource_grants, deletion_requests, deletion_markers, outbox_events, optional create idempotency keys. `query_db`: support_projection, analytics_projection, projection_subject_state/tombstones, processed_events. `privacy_db`: policies, consents, subject_tokens, subject_state/tombstones. `lifecycle_db`: workflows, workflow_steps, processed_events. Separate logical DBs/roles; no cross-service SQL joins. Include indexes, uniqueness and foreign keys only within ownership boundaries. Do not rely on cross-database transactions.

## 6. REST and gRPC contract

Expose via two local ports (Command :8080, Query :8081) rather than adding a gateway. Document clients' base URLs. Public endpoints:

| Method | Path | Owner / result |
|---|---|---|
| POST | /api/v1/users | Command; 201 ID/version, optional idempotency key |
| PATCH | /api/v1/users/{id} | Command; If-Match version; 200 ID/version |
| DELETE | /api/v1/users/{id} | Command; 202 request ID/status URL; repeat same workflow |
| GET | /api/v1/users/{id} | Query; authorized purpose-specific DTO |
| GET | /api/v1/users | Query; bounded cursor/page, scoped rows |
| GET | /api/v1/deletion-requests/{id} | Query; authenticated, request-owner status |
| POST/DELETE | /api/v1/users/{id}/consents/{purpose} | Command facade to Privacy; optional minimal consent demo, no distributed atomicity claim |
| POST | /api/v1/dataset-releases | Query-side release command; secondary, bounded authorized operation, no persistent release by default |
| GET | /healthz, /readyz | Each service, no sensitive details |
| GET | /metrics | Internal/restricted |

Do not expose internal gRPC to arbitrary public clients. Use service-authenticated RPCs with TLS and service credentials where practical; otherwise local-only network and documented explicit trust assumptions, never claim production security. Validate JWT signature, algorithm, issuer, audience, expiry, scopes; use development-only signed token generator. Distinguish public principal from internal service principal. No arbitrary impersonation. Set deadlines, gRPC size limits and status codes. Internal contracts should be typed and narrow, including projection purpose, subject/version and authorization context. Snapshot response contains only permitted fields, current version and lifecycle; no raw full record endpoint. Prefer batching status checks for list pages with bounded sizes. Document command idempotency policy; duplicate DELETE required, duplicate create optional. Use 400 malformed, 401 unauthenticated, 403 denied or 404 concealment, 409 projection lag/conflict, 412 stale If-Match, 422 prohibited fields, 503 unavailable dependencies, 500 generic internal. No SQL errors or secrets in external messages.

## 7. Encryption and key management

Implement application-level AES-256-GCM field encryption using standard library AEAD. Encrypt name, email, exact age and ZIP in Command; consider country sensitive in context and document any plaintext exceptions. Encrypt support contact fields independently in Query and protect analytics pseudonymous attributes at rest as appropriate (application-level encryption for token and generalized profile is preferred; keep only necessary routing/version metadata plaintext). Encrypt reversible token mapping values in Privacy; retain only minimum indexing metadata and document linkability. Do not claim disk encryption is provided by Compose. Document disk/volume/backups and TLS as separate controls.

Use a fresh cryptographically random 256-bit DEK per subject per data store/scope as appropriate; wrap it under a separate KEK, with distinct KEKs for Command, Query and Privacy. Persist wrapped DEK, key ID/version, algorithm/version, nonce and ciphertext/tag, not plaintext keys. Use random nonces with bounded per-key encryption counts (rotate DEK before unsafe usage; document limit) and ensure nonces are never intentionally reused. Bind canonical AAD to schema/version, store/scope, subject ID, field name, and relevant key/version context; avoid binding mutable aggregate versions unless all affected fields are re-encrypted on every version change. Reject malformed ciphertext, AAD mismatch, wrong keys or unknown formats. Use vetted AEAD for key wrapping with separate context and nonce; do not invent a key wrapping algorithm. Avoid plaintext logs, SQL parameters containing raw sensitive fields, unencrypted temp files, broad decrypt APIs, and unbounded plaintext key caches. Do not promise memory zeroization in Go.

Define small `FieldCipher` and `KeyManager` ports, with a local-development key manager using externally generated KEKs mounted as restricted files or injected securely. Never commit keys; `.env.example` contains placeholders, scripts generate local-only keys and preserve them across restarts. Each service gets only its own KEK. Test missing/wrong keys, tampering, swapped fields/subjects, nonce uniqueness behavior, authorized decrypt, ciphertext in database and restart persistence. Local KEK is not a production KMS. Secondary rotation demonstration: versioned keyring, new writes use active KEK, rewrap DEKs under new KEK without decrypting user fields; validate restart, mixed versions, and interruption. Keep old key until verified migration and backup policy. Do not claim crypto erasure from deletion of wrapped DEKs while recoverable backups and KEKs exist.

No encrypted field search in MVP; lookup by authorized opaque subject ID. Optional blind index uses independent HMAC key, normalized values and explicit leakage analysis. Do not use bare hashes of low entropy PII or deterministic encryption as a shortcut.

## 8. CQRS and projection protocol

Use explicit command types/handlers and write repository, and query types/handlers and read repository. Command model enforces invariants; query DTOs are optimized and minimized. Projection worker belongs to Query; it is not a fifth required service. No event sourcing: authoritative PostgreSQL rows are source of truth; events are notifications rather than permanent reconstruction log.

Outbox transaction: update authoritative row/version and insert notification in same SQL transaction. Worker claims rows using short transactions and lease/fencing token or `FOR UPDATE SKIP LOCKED`; publish outside long DB transaction, wait for JetStream publish ACK, then conditionally mark published. Crash after publish before marking produces duplicates. Retry with exponential backoff and jitter, bounded concurrency, metrics and operator visibility. Do not silently drop committed events; after retry threshold retain unresolved rows for redrive. Prune acknowledged outbox entries according to documented retention.

Versioned event envelope: event_id UUID, event_type (`user.created`, `user.updated`, `user.deletion_requested`), schema_version, subject_id, aggregate_version, occurred_at, correlation_id and minimal deletion_request_id when applicable. These IDs remain potentially personal; restrict broker access, retention and logs. Do not serialize full user DTOs, names, emails, keys or ciphertext. Use durable separate consumer groups for Query and Lifecycle; one group per purpose of delivery, competing replicas within group. Explicit ACK only after durable effects. Invalid schema -> sanitized quarantine with controlled retention, alert and redrive policy; do not endlessly retry poison events.

Projection worker handles created/updated by requesting current restricted snapshot over gRPC, not event-carried personal state. Command returns latest authorized snapshot and actual version (not blindly event version); if pending/deleted, return tombstone/current deletion version and no PII. Query applies snapshot transactionally only if version advances and no deletion tombstone exists. Duplicate and reordered notifications must be safe. Store processed event ID and projection changes atomically; ACK after commit. If snapshot version is newer than event, record actual version; later older events no-op. If source version unexpectedly behind notification, retry/alert. Protect support and analytics projections with local locks/conditional writes per subject; use one transaction for subject state and updates. For analytics, obtain purpose-scoped token through Privacy's restricted operation, then project generalized age/ZIP and country. Use purpose-specific snapshot authorization and generation rules; never expose raw exact demographics to a worker that only requires generalized values. If policies change, enforce current policy at read time and purge/rebuild affected projections (document mechanism and limitations; a bounded maintenance command suffices for core). Materialized read models are not authorization sources.

Rebuild from bounded authoritative snapshots through authenticated service API, not replay of incomplete/expired notification history. Document maintenance window or high-water mark plus catch-up/reconciliation procedure; for core a quiesced rebuild is acceptable. Ensure deleted records are never rebuilt. Track projection lag, backlog, last progress and errors; do not assume global ordering. No read-your-writes by default; version-aware clients can wait/retry.

## 9. Privacy transformations and policies

Support policy allowlists for collection and retrieval; reject unknown/disallowed JSON fields rather than silently collecting. Purpose-specific output types must omit forbidden fields entirely. Support contact view returns name/email only plus authorized reference if needed; analytics view returns scoped token, age range (five-year bins), ZIP prefix (three digits plus `**`), country. Do not conflate transformed records with anonymous data. Use typed transformer functions, small strategy registry only if policy selects algorithms at runtime; unknown transformations deny. Never return original data as fallback.

Tokenization: generate random 128-bit or stronger tokens with `crypto/rand`; stable per subject and scope, different across scopes; unique constraints and race-safe insertion. Mapping is reversible via controlled vault, not exposed publicly. Handle concurrent token creation/erase transactionally using local subject-state row lock and tombstone. Check authoritative Command lifecycle before generation; stale in-flight token creation can race initial remote revocation, so guarantee no new token requests authorized after pending state, no resurrection after local Privacy tombstone, and no deletion completion until vault erase commits. Do not claim instantaneous cross-store revocation atomicity. Query similarly rejects writes after local tombstone, and no stale projection may be returned after authoritative denial. Delete consent and token data in Privacy erase step. Subject markers retained at least through replay/backup horizons; IDs never reused; document residual metadata privacy and safe marker retirement.

Optional bounded dataset release after core: authorize dataset scope and every included subject; enforce current policy and lifecycle; apply fixed quasi-identifiers age range, ZIP prefix, country; remove direct IDs and tokens, suppress groups smaller than k (default 5), validate remaining equivalence class sizes, report input/released/suppressed and minimum class size internally or to authorized admin only. Empty release explicitly reported. Cap input, output and frequency; no public exports or arbitrary filters. Avoid persistent releases by default; clarify prior disclosed copies are outside system deletion. Document linkage, homogeneity, differencing, repeated releases, auxiliary data, attribute disclosure and utility loss; k-anonymity is not proof of anonymity. If generating tokens or tracking releases mutates state, model it as command, not pure query.

## 10. Distributed erasure and retention

Deletion command locks authoritative user row, checks authorization, transitions to pending_deletion, increments version, writes durable request mapping and outbox event in same transaction. Reject new normal updates and authorization checks after commit. Return 202 and workflow ID/status location. Repeat DELETE returns original workflow. Handle concurrent deletion/update via row version/locking. Never reuse erased IDs. No dependency outage may cause authorization bypass.

Lifecycle consumes event, atomically creates workflow plus three durable steps and inbox receipt, then ACKs. Worker claims steps with lease/fencing, calls idempotent erase RPCs using workflow/step IDs and deletion version, records results durably. Query erase transaction deletes both projections and establishes tombstone even if no row existed. Privacy erase transaction deletes token mappings/consents and establishes tombstone under the same subject lock used by token creation. Command erase removes encrypted personal fields and wrapped keys, grants as appropriate, keeps minimized deletion marker and request authorization mapping. Command pending state remains denied even after row removal (marker). Steps can run sequentially for simplicity or bounded parallel if justified; final completion requires all three confirmations. Repeated remote calls are safe after crash between remote success and local recording. Do not compensate by restoring data. Status states: pending, in_progress, retrying, requires_attention, completed. Durable retry schedule, error category (no PII), attempts, completion time, explicit operator redrive. Keep workflow IDs protected and status access scoped to original requester/admin authorization.

Retention worker (secondary) queries bounded indexed expiration candidates through Command, triggers same authorized internal deletion path, uses concurrency-safe idempotent command, respects expiry checks against current state, and cannot create duplicate workflows. Define retention for outbox, broker, inbox, status, markers and backups. Preserve markers long enough to fence old messages and restored data; document quiesced restore/reconcile before serving traffic. No claim of physical media sanitization, backup purge or erasure of data previously disclosed externally.

## 11. Reliability and observability

Every remote call deadline/cancellation; retry only transient/idempotent operations, exponential backoff with jitter, no retry storms. Limit worker concurrency, pull batches, maximum pending ACKs and connection pools. Graceful shutdown stops intake, drains bounded work and releases or expires leases; durable work resumes. Use explicit state machine and SQL invariants; process-local mutex cannot coordinate replicas. NATS single node and PostgreSQL single instance are development single points of failure, not HA. Fail closed for unavailable authorization/key dependencies; permit ordinary projection lag within documented boundaries. No exactly-once transport claims.

Use `slog` structured allowlisted metadata: service, operation, trace/request ID, latency, error category. No raw records, subject IDs/tokens, JWTs, keys, SQL binds, arbitrary errors or URLs with sensitive path components in logs/spans. Trace HTTP/gRPC/outbox/event processing using context propagation and span links, not long-lived HTTP spans. Restrict metrics endpoints and labels (no per-subject cardinality). Measure requests, p95 latency, policy denials, RPC failures, outbox backlog/age, projection lag, redelivery, deletion duration, retry counts and suppression ratio. Use synthetic canaries to test logs/events/traces. Readiness semantics must be documented separately from liveness; broker outage may allow durable commands if authorization and DB available.

## 12. Repository and design patterns

Suggested structure (adapt to real needs; no empty boilerplate):

```text
cmd/{command-service,query-service,privacy-service,lifecycle-service}/main.go
internal/command/{domain,application/commands,adapters,transport}/
internal/query/{application/queries,projection,adapters,transport}/
internal/privacy/{domain,application,transform,adapters,transport}/
internal/lifecycle/{domain,application,workers,adapters,transport}/
internal/platform/{auth,config,crypto,observability,messaging}/
api/proto/{command,query,privacy,lifecycle}/v1/
api/openapi.yaml
gen/proto/
db/{command,query,privacy,lifecycle}/{migrations,queries}/
deployments/compose.yaml
scripts/{seed,demo}/
tests/{integration,e2e,failure}/
benchmarks/{k6,results}/
docs/{adr,privacy,architecture}/
AGENTS.md  Makefile  go.mod  go.sum  sqlc.yaml  README.md  .env.example
```

Hexagonal architecture: domain pure Go; application coordinates use cases and owns narrow ports; outbound adapters implement repositories, transactions, crypto, gRPC clients and broker; inbound adapters map REST/RPC/events into use cases; composition root wires dependencies. Query need not duplicate domain aggregate. Repository interfaces reflect operations and transactional invariants, not generic CRUD. Unit of Work or explicit atomic repository methods protect outbox transaction. Strategy for transformations if justified, state machine for deletion, publish/subscribe and competing consumers, idempotent inbox. Avoid generic command bus or reflection if direct handler dispatch is clearer. Shared packages contain technical utilities and contracts, not shared cross-service domain entities.

## 13. Tests and demonstrations (required unless marked secondary)

- Unit: validation, policy default deny, purpose binding, scope/resource checks, consent revocation, projection DTO allowlist, transforms, state transitions, retry classification, crypto roundtrip and tamper/AAD/wrong key, token scope behavior, k-anonymity if implemented.
- Integration with real DB/broker: migration/roles, rollback of user+outbox, conditional version conflict, concurrent token creation, outbox leases, publish ACK failure window, inbox/ACK failure window, duplicate and out-of-order events, latest snapshot version, transactional projection tombstones, concurrent erase/update/tokenization, restart persistence, durable workflow claims, duplicate erase RPCs.
- API: strict JSON, unauthorized fields/purpose/resource, invalid JWT, concealed resource existence, pagination, 202 repeat DELETE, status before consumer sees event, projection pending/version-aware read, fail closed on Privacy/Command outage, key unavailable.
- Privacy regression: seed distinctive synthetic name/email/exact demographics; scan DB sensitive columns for ciphertext rather than raw canaries, event payloads and captured logs/traces for prohibited values, analytics projections for absence of raw fields, no stale disclosure after deletion or consent revocation, no projection/token resurrection after tombstone. Verify no raw SQL parameters or leaked signing material. Tests are evidence within modeled scope, not formal proof.
- E2E: create, poll projection, read support and analytics, compare scoped token, deny unauthorized access, patch with version, observe projection lag/convergence, delete, verify immediate authoritative denial, wait for all three steps, inspect DBs through test-only credentials, replay older event, verify no resurrection.
- Failure demos: broker offline during committed mutation; publisher crash after publish before mark; consumer crash after commit before ACK; projector paused while deletion accepted; Privacy outage during erase; Lifecycle restart mid-workflow; out-of-order updates; two workers competing; wrong/missing encryption key. Use bounded polling and deterministic fault hooks disabled by default. Never expose production fault injection endpoints. Document expected/observed results.
- Secondary: retention expiry, bounded k-anonymity release, KEK rotation, traces across async boundaries; k6 mixed workload and one vs two Command/Query replicas (use explicit local load balancer or clients targeting both), measure throughput, p50/p95/p99, error rates, projection/deletion lag, machine and pool configuration. Report real results, not targets as achievements.

## 14. Development workflow and deliverables

Provide reproducible `make help`, `setup`, `generate`, `build`, `fmt`, `vet`, `test`, `test-race`, `test-integration`, `test-e2e`, `up`, `down`, `migrate`, `seed`, `demo`, `benchmark` as actually supported. `down` preserves volumes and keys; destructive reset separate and explicit. Provide multi-stage non-root images where practical, scoped service networks, healthchecks, stable local key persistence, pinned tooling, CI formatting/vet/unit/race/build/integration/generated checks/vulnerability scan. Document exact prerequisites, ports, configuration, and startup commands. No fictitious targets or credentials.

Phases:
1. **Plan:** inspect, ADRs, threat model, service contracts, schema, invariants, checklist.
2. **Command foundation:** Go module, migrations, authentication/grants, encrypted CRUD writes, atomic outbox, local seeded policy if needed; no unrestricted fallback. Validate DB ciphertext and concurrency.
3. **Privacy + Query:** gRPC policy/token vault, purpose-specific projections, query APIs, current authoritative authorization, encrypted read data. Integrate durable NATS/outbox and snapshot synchronization; test lag, replay, failures.
4. **Lifecycle:** pending deletion, status, durable workflow, three erase RPCs, tombstones, restart and outage tests. Demonstrate deletion when projection stale. Core milestone: stop and review correctness before secondary features.
5. **Secondary:** retention, bounded k-anonymity release, key rewrap demo if time, privacy-safe telemetry, benchmarks and replica experiment.
6. **Portfolio finish:** README with quickstart and curl examples, accurate Mermaid architecture/sequence diagrams, OpenAPI/protos, data inventory, threat model (STRIDE/LINDDUN-inspired), ADRs, consistency/failure matrix, benchmark evidence or unverified status, interview guide, known limitations. Remove dead code and misleading claims.

Acceptance gate for core: independently buildable four services; one-command documented local startup; separate logical stores/roles; encrypted sensitive fields and wrapped keys; purpose-minimized read models; valid CRUD; current policy/lifecycle denial; atomic outbox; durable idempotent projections; no raw PII in notifications; deletion survives outages and restart; all three stores acknowledge erase; stale events cannot recreate erased projections or tokens; tests and demos reproducible. Secondary features tracked separately, not blockers for a usable portfolio MVP.

## 15. Required explanation and final response

Explain why distributed CQRS rather than shared model; why no event sourcing; why event notification instead of event-carried PII; why NATS instead of Kafka for local scale; why separate logical PostgreSQL DBs; why AES-GCM + envelope encryption and separated KEKs; why no encrypted search in MVP; why default-deny and authoritative checks despite latency; why forward recovery instead of compensation; how local locks, versions and tombstones work; what privacy risks remain in metadata, backups and disclosed copies. Document alternatives and trade-offs, including reduced availability and storage duplication.

Final report must identify files created, commands actually run and results, implemented vs pending features, reproducible demonstrations, and residual risks. Resume bullets must describe only implemented and verified features; never invent throughput or compliance. Focus the showcase on three capabilities: encrypted privacy-aware CQRS, reliable event-driven projections, and fault-tolerant distributed erasure. Begin by inspecting the repository and implementing the first verified phase.
