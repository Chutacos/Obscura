# Obscura — System architecture

**Status:** proposed design, not implemented or benchmarked. Companion: `CODEX_PROMPT.md` (implementation authority), `PROJECT_ENGINEERING_GUIDE.md` (rationale). This design uses distributed CQRS without event sourcing, hexagonal architecture, and privacy by design. The four services are independent binaries; a projection worker is part of Query, not a fifth service. All data is synthetic.

Phase 1 design details are in the [implementation plan](docs/IMPLEMENTATION_PLAN.md), [decision records](docs/adr/README.md), [service contracts](docs/architecture/SERVICE_CONTRACTS.md), [logical schema](docs/architecture/SCHEMA.md), and [threat model](docs/privacy/THREAT_MODEL.md). See [implementation status](docs/IMPLEMENTATION_STATUS.md) for verification evidence.

## 1. Context and objectives

Obscura serves authorized applications managing user profiles. Support receives contact information, analytics receives generalized demographics and scoped tokens, and optionally marketing receives contact data only with consent. The system must keep sensitive attributes encrypted at rest, avoid raw attributes in durable messages, synchronize separate read models, and erase copies across service boundaries reliably. Ordinary data freshness may lag; privacy authorization must use current authoritative state. This architecture deliberately favors denial over disclosure when dependencies fail.

```mermaid
flowchart LR
    Client[Authorized applications] -->|REST POST PATCH DELETE| C[Command Service]
    Client -->|REST GET| Q[Query Service]
    C -->|gRPC policy| P[Privacy Service]
    Q -->|gRPC policy and tokens| P
    Q -->|gRPC lifecycle and grants| C
    C --> CD[(Command DB)]
    Q --> QD[(Query DB)]
    P --> PD[(Privacy DB)]
    C -->|Outbox publisher| N[(NATS JetStream)]
    N -->|Durable consumer| W[Projection worker inside Query]
    W -->|Restricted snapshot gRPC| C
    W -->|Scoped token command| P
    W --> QD
    N -->|Deletion notifications| L[Lifecycle Service]
    L --> LD[(Lifecycle DB)]
    L -->|Erase data RPC| C
    L -->|Erase projections RPC| Q
    L -->|Erase privacy data RPC| P
    Q -->|Status RPC| L
```

The Command and Query public HTTP ports are 8080 and 8081 in the suggested Compose setup. A single PostgreSQL instance hosts four logical databases with distinct roles. This is not a high-availability cluster. Internal RPCs, database ports, broker and metrics are restricted. Local service credentials/TLS are preferred; if simplified, explicitly document local-network trust assumptions. A production deployment would require real service authentication, managed key access, TLS, network isolation and HA infrastructure.

## 2. Architecture classifications

| Level | Pattern | Role |
|---|---|---|
| System | Microservices, event-driven architecture | Independent ownership and asynchronous coordination |
| Data/application | CQRS, materialized projections | Separate write invariants and read representations |
| Service | Hexagonal architecture | Domain/application independent of infrastructure |
| Reliability | Transactional outbox, inbox, competing consumers | Durable event delivery and idempotence |
| Workflow | Saga-like orchestration, forward recovery | Distributed erasure without restoring data |
| Security/privacy | PDP/PEP, token vault, envelope encryption | Explicit decision and enforcement boundaries |

CQRS does not inherently require separate stores or event sourcing. We choose separate logical stores and processes for learning and purpose-specific data isolation; current write rows remain the source of truth.

## 3. Service boundaries

| Service | Owns | Exposes | Must not do |
|---|---|---|---|
| Command | User aggregate, grants, authoritative lifecycle, write keys, outbox | Write REST, authorization/status, snapshot and erase RPC | Read Query DB or publish raw attributes |
| Query | Read DTOs, projections, inbox, projection tombstones, read keys | Read REST, projection worker, erase RPC | Trust stale projections as authorization or read Command SQL |
| Privacy | Policy versions, consent, scoped token mappings, privacy tombstones, vault keys | Policy, consent, tokenization, erase RPC | Expose vault mappings publicly or make arbitrary client purpose authoritative |
| Lifecycle | Workflow and step state, inbox, retry leases | Status RPC, retention scheduler, erasure orchestration | Access other DBs or declare completion without acknowledgements |

The support and analytics projections share Query's database for scope reasons; use distinct tables and constrained code paths. Stronger physical or principal separation can be added later. The Privacy Service is the policy decision point (PDP); Command and Query are enforcement points (PEP). Resource grants and subject lifecycle are authoritative in Command. Consent and policy are authoritative in Privacy. The tokenization RPC is a restricted mutation, not a side effect of public GET. Consent commands may be forwarded through Command to Privacy; they are not cross-database atomic transactions.

## 4. Internal service architecture

```mermaid
flowchart LR
    HTTP[HTTP adapter] --> UC[Application use cases]
    RPC[gRPC adapter] --> UC
    Events[Event adapter] --> UC
    UC --> D[Domain rules]
    UC --> Ports[Consumer-defined outbound ports]
    SQL[PostgreSQL adapter] -. implements .-> Ports
    Crypto[Encryption adapter] -. implements .-> Ports
    GRPC[gRPC client adapter] -. implements .-> Ports
    Broker[Messaging adapter] -. implements .-> Ports
    Main[Composition root] --> UC
    Main --> SQL
```

Source dependencies point toward domain/application and ports; runtime calls flow outward through implementations. Command uses aggregate and invariant checks; Query can directly use purpose-specific DTOs and query handlers rather than duplicate a rich aggregate. Each service has its own models; only protobuf/event contracts and technical utilities are shared. Use typed `CreateUserCommand`, `UpdateUserCommand`, `RequestDeletionCommand`, `GetUserQuery`, `ListUsersQuery`, `GetDeletionStatusQuery`. Avoid a generic mediator unless needed. Use direct constructors, repositories tailored to use cases, and explicit transactional operations.

```text
cmd/command-service, query-service, privacy-service, lifecycle-service
internal/command/domain, application/commands, adapters, transport
internal/query/application/queries, projection, adapters, transport
internal/privacy/domain, application, transform, adapters, transport
internal/lifecycle/domain, application, workers, adapters, transport
internal/platform/auth, config, crypto, messaging, observability
api/proto/<service>/v1; api/openapi.yaml; gen/proto
 db/<service>/migrations, queries; deployments; tests; scripts; docs
```

## 5. Data model and boundaries

Conceptual schema, not final migrations. IDs are UUIDs; all timestamps UTC. Use indexed bounded scans and SQL constraints. No cross-service foreign keys.

```mermaid
erDiagram
    USERS ||--o{ RESOURCE_GRANTS : authorizes
    USERS ||--o{ OUTBOX_EVENTS : produces
    USERS ||--o| DELETION_REQUESTS : initiates
    USERS {
        uuid id PK
        bytes name_ciphertext
        bytes email_ciphertext
        bytes age_ciphertext
        bytes zip_ciphertext
        bytes wrapped_dek
        string kek_version
        bigint version
        string status
        timestamp expires_at
    }
    RESOURCE_GRANTS {
        uuid subject_id
        string principal_id
        string scope
    }
    OUTBOX_EVENTS {
        uuid event_id PK
        uuid subject_id
        bigint aggregate_version
        json payload
        timestamp published_at
        timestamp lease_until
    }
    DELETION_REQUESTS {
        uuid request_id PK
        uuid subject_id
        string requester_id
        bigint deletion_version
    }
```

The diagram shows conceptual associations; do not enforce a foreign key from retained outbox/request rows to a user row that will be erased. Keep minimal request mapping and marker independent of erased row. `command.deletion_markers(subject_id PK, deletion_version, erased_at)` prevents reuse/replay. Store nonce/tag and format version with each encrypted field. Country may be encrypted too; document any plaintext exception. Resource grants should be removed as appropriate while preserving minimum deletion status authorization metadata.

```mermaid
erDiagram
    PROJECTION_SUBJECT_STATE ||--o| SUPPORT_PROJECTION : fences
    PROJECTION_SUBJECT_STATE ||--o| ANALYTICS_PROJECTION : fences
    PROJECTION_SUBJECT_STATE {
        uuid subject_id PK
        bigint last_version
        boolean tombstone
    }
    SUPPORT_PROJECTION {
        uuid subject_id PK
        bytes name_ciphertext
        bytes email_ciphertext
        bytes wrapped_dek
        bigint version
    }
    ANALYTICS_PROJECTION {
        uuid subject_id PK
        bytes minimized_profile_ciphertext
        bytes wrapped_dek
        bigint version
    }
    QUERY_INBOX {
        uuid event_id PK
        timestamp processed_at
    }
```

The analytics payload contains only scoped token, age band, ZIP prefix and country, not raw name/email/exact demographics. Encrypt it at rest as a compact payload or individual fields. Internal subject IDs remain linkable and are not returned to analytics unless specifically justified. Query maintains state/tombstone row even if projection never existed; local transaction updates state and projections/inbox together.

```mermaid
erDiagram
    PRIVACY_SUBJECT_STATE ||--o{ SUBJECT_TOKENS : fences
    PRIVACY_SUBJECT_STATE ||--o{ CONSENTS : fences
    PRIVACY_SUBJECT_STATE {
        uuid subject_id PK
        bigint deletion_version
        boolean tombstone
    }
    SUBJECT_TOKENS {
        uuid subject_id
        string scope
        bytes token_ciphertext
        bytes wrapped_dek
        bytes token_uniqueness_index
    }
    CONSENTS {
        uuid subject_id
        string purpose
        string status
        timestamp expires_at
        bigint version
    }
    POLICIES {
        string policy_id
        bigint version
        string principal_id
        string purpose
        json allowed_fields
        json transformations
        boolean consent_required
    }
```

Unique `(subject_id, scope)` ensures stable tokens. Random tokens have high entropy; if enforcing uniqueness on encrypted token values, use an independent keyed digest or high-entropy token digest solely as internal uniqueness index, document leakage. Vault decrypt is only for authorized scoped token retrieval. Consent and token mutations lock local subject state and respect tombstones.

```mermaid
erDiagram
    WORKFLOWS ||--|{ WORKFLOW_STEPS : contains
    WORKFLOWS {
        uuid workflow_id PK
        uuid subject_id
        bigint deletion_version
        string state
        timestamp completed_at
    }
    WORKFLOW_STEPS {
        uuid workflow_id
        string service_name
        string state
        int attempts
        timestamp next_attempt_at
        timestamp lease_until
        string lease_token
        string last_error_code
    }
    LIFECYCLE_INBOX {
        uuid event_id PK
        timestamp processed_at
    }
```

Unique `(workflow_id, service_name)`; three steps Command, Query, Privacy. Index retry due time, lease expiry, unpublished outbox and user expiration. Inbox/markers have retention tied to maximum replay and backup restoration horizon; never retire tombstones while resurrection remains possible. IDs never reused. Metadata is also potentially personal data.

## 6. Encryption architecture

```mermaid
flowchart TD
    Raw[Authorized plaintext fields] --> AEAD[AES-256-GCM with unique nonce and AAD]
    RNG[crypto/rand] --> DEK[Random per-subject per-store DEK]
    DEK --> AEAD
    DEK --> Wrap[Authenticated key wrapping]
    KEK[Store-specific KEK outside database] --> Wrap
    AEAD --> DB[(Ciphertext, nonce, tag, format version)]
    Wrap --> DB2[(Wrapped DEK, KEK ID/version, wrapping nonce)]
```

Command, Query and Privacy have distinct KEKs; never share the Command KEK with Query. Generate DEKs per subject/store as needed, optionally per purpose for stronger separation. Use standard library AEAD for fields and authenticated wrapping with domain-separated AAD. Random nonce per operation under a key, bounded encryption count per DEK, rotate before limits; never intentionally reuse. AAD canonicalizes store, schema, subject, field and cryptographic context; avoid mutable aggregate version unless re-encrypting every bound value. On decrypt, check format, key version and tag; fail closed. No plaintext key in DB, broker, logs or repository. Development KEKs generated outside source control, restricted mounts; production KMS adapter future. Go does not guarantee memory zeroization. TLS and volume encryption are independent controls; Compose itself does not guarantee them.

| Data | At rest | At disclosure |
|---|---|---|
| Command name/email/exact age/ZIP | Field AEAD and wrapped DEK | Only authorized minimized snapshot or write processing |
| Query support contact | Separate read DEK/KEK | Current authorized support/marketing view only |
| Query analytics profile | Encrypted minimized payload | Current authorized scoped token and generalized demographics |
| Privacy token vault | Encrypted token values; minimized lookup metadata | Projection principal only |
| Lifecycle/outbox/broker | Minimal linkable metadata, restricted access; storage encryption deployment concern | Internal operations only |

Optional KEK rotation rewraps DEKs without decrypting field ciphertext. Retain old key until migration and backup requirements resolved; key versions allow mixed records. Crypto erasure is stretch, requires irrecoverable destruction of all usable subject key copies, including backups and caches. Removing wrapped key from live SQL is not enough.

## 7. REST surface and contracts

| Operation | Service | Contract |
|---|---|---|
| POST /api/v1/users | Command | 201 ID/version; strict collection fields |
| PATCH /api/v1/users/{id} | Command | If-Match; 200 ID/version or 412 |
| DELETE /api/v1/users/{id} | Command | 202 request ID and status URL; repeat same request |
| GET /api/v1/users/{id} | Query | Purpose-specific authorized DTO; 409 if authorized projection pending |
| GET /api/v1/users | Query | bounded cursor and authorized rows |
| GET /api/v1/deletion-requests/{id} | Query | authorized workflow status |
| POST/DELETE /api/v1/users/{id}/consents/{purpose} | Command facade | restricted minimal consent example |
| POST /api/v1/dataset-releases | Query | bounded secondary release operation |

Health/readiness and restricted metrics per service. JWT verifies issuer/audience/algorithm/signature/expiry/scopes; server maps principal to allowed purpose. Conceal unauthorized resource existence consistently (404 when appropriate), use 503 for dependency failures, 422 prohibited fields, 400 malformed request. Public GET must not silently create token mappings. Use separate public and internal authentication context. Return IDs/versions from commands rather than raw model. Internal contracts (illustrative RPC names): Command `CheckSubjectAccess`, `GetProjectionSnapshot`, `EraseSubjectData`, `GetDeletionRequest`, `ListExpiredSubjects`; Privacy `EvaluatePolicy`, `GetOrCreateScopedToken`, `GrantConsent`, `RevokeConsent`, `EraseSubjectPrivacyData`; Query `EraseSubjectProjections`; Lifecycle `GetDeletionStatus`. All use typed protobuf, deadlines, restricted caller role and sanitized errors.

## 8. Command and projection sequence

```mermaid
sequenceDiagram
    participant U as Client
    participant C as Command
    participant P as Privacy
    participant DB as Command DB
    participant N as JetStream
    participant W as Query worker
    participant R as Query DB
    U->>C: POST/PATCH + authenticated identity
    C->>P: Evaluate current collection policy
    P-->>C: Allowed fields and policy version
    C->>C: Validate, encrypt sensitive fields
    C->>DB: Atomic write + outbox notification
    DB-->>C: Commit version
    C-->>U: ID/version
    C->>N: Publisher sends minimal event
    N-->>C: Publish ACK
    C->>DB: Mark outbox published
    N->>W: Durable event delivery
    W->>C: Authorized purpose-specific snapshot
    C-->>W: Current version + minimized values
    W->>P: Restricted scoped token command
    P-->>W: Scoped token
    W->>R: Encrypt and apply if newer; inbox in same transaction
    R-->>W: Commit
    W->>N: ACK
```

Event notification payload example:

```json
{"event_id":"evt-uuid","event_type":"user.updated","schema_version":1,"subject_id":"subject-uuid","aggregate_version":2,"occurred_at":"2026-12-10T22:00:00Z","correlation_id":"request-uuid"}
```

Subject IDs are potentially personal; no raw attributes or keys. Separate durable Query and Lifecycle consumers, competing replicas within each group. Outbox publisher leases rows, publishes outside long SQL transaction, marks after broker ACK. Lease expiry recovers crashes; duplicates expected. Projection worker fetches latest snapshot, applies actual returned version only if advancing and no tombstone, records inbox atomically, ACKs afterward. Older events no-op. Source behind event -> retry/alert. Pending/deleted snapshot -> no attributes, deletion state. Purge/rebuild affected read models when policy changes using bounded maintenance command; current policy checks protect during lag. Rebuild from authorized current snapshots under quiesced maintenance or documented high-water/catch-up, not retained notifications alone.

## 9. Query sequence and privacy consistency

```mermaid
sequenceDiagram
    participant U as Client
    participant Q as Query
    participant C as Command
    participant P as Privacy
    participant DB as Query DB
    U->>Q: GET user, authenticated principal
    Q->>C: Authoritative lifecycle + resource grant check
    C-->>Q: Allow/deny, version
    Q->>P: Current policy and consent
    P-->>Q: Authorized fields/transformations
    alt authorized and dependencies available
        Q->>DB: Fetch purpose-specific projection
        Q->>Q: Decrypt only necessary fields; project DTO
        Q->>C: Optional final authoritative check
        Q-->>U: Minimized response or projection-pending
    else denied or unavailable
        Q-->>U: Denial or 503, no personal fields
    end
```

Policy changes can happen while a request is in flight. The guarantee is defined by authoritative checks: requests authorized after committed revocation/pending-deletion cannot disclose; an overlapping request already authorized may finish, with final checks reducing but not eliminating the window. A strict no-disclosure-after-commit guarantee across network response delivery would need stronger coordination and is not claimed. Check consent again near disclosure when appropriate. No stale cache grants; ordinary data versions may lag. List operations use bounded batch grants/lifecycle checks and per-subject applicable consent. A minimum version option can return 409 + Retry-After until projection catches up. No fallback to full write record. Fail closed if current authority unavailable.

## 10. Distributed erasure state machine

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> in_progress
    in_progress --> retrying: transient failure
    retrying --> in_progress: due retry
    in_progress --> requires_attention: permanent failure or exhausted retries
    retrying --> requires_attention: exhausted retries
    requires_attention --> in_progress: authorized redrive
    in_progress --> completed: all three durable confirmations
    completed --> [*]
```

```mermaid
sequenceDiagram
    participant U as Client
    participant C as Command
    participant N as JetStream
    participant L as Lifecycle
    participant Q as Query
    participant P as Privacy
    U->>C: DELETE subject
    C->>C: Authorize; pending + version + request + outbox atomically
    C-->>U: 202 request ID
    Note over C,Q: New normal access denied via authoritative check
    C->>N: deletion_requested
    N->>L: Durable notification
    L->>L: Persist workflow + steps + inbox
    L->>N: ACK
    L->>Q: Erase projections; tombstone
    Q-->>L: Durable confirmation
    L->>P: Erase tokens and consent; tombstone
    alt privacy unavailable
        L->>L: Persist retry schedule
        L->>P: Retry after recovery
    end
    P-->>L: Durable confirmation
    L->>C: Erase encrypted user + keys; marker
    C-->>L: Durable confirmation
    L->>L: Mark completed
    U->>Q: GET deletion status
    Q->>L: Authorized status lookup
    L-->>Q: Completed
    Q-->>U: Completed
```

Step order illustrated, not required; pending state and marker ensure denial regardless of order. Each local erase is atomic with its tombstone and idempotent on workflow/subject/version. Query and Privacy serialize erase with projection/token mutations using durable local subject-state locks. A stale RPC authorized before initial pending state may finish before local tombstone; cannot recreate after local tombstone. Completion waits for all three. Repeated DELETE returns original workflow, including after live user removed. Status before event delivery uses Command's request record and reports pending. Retention scheduler calls same command with trusted identity and expiry preconditions. No compensation restoring PII.

## 11. Failure and consistency matrix

| Failure | Expected behavior | Mechanism |
|---|---|---|
| Broker down | Command may commit authorized mutation; projections lag | durable outbox |
| Publisher crash after ACK | Duplicate publication possible | event ID, inbox/version |
| Consumer crash after commit | Redelivery no duplicate logical effect | atomic inbox and update |
| Update events reorder | latest actual snapshot wins | monotonic versions |
| Query stale after deletion | deny new authorized checks | Command authoritative state |
| Privacy unavailable | deny reads/updates requiring policy; accepted deletion retries | fail closed, durable steps |
| Query/Privacy erase races write | no resurrection after local tombstone | row lock, conditional writes |
| Lifecycle restarts | steps resume | durable leases and schedule |
| Key unavailable/tampered | no plaintext fallback | AEAD and fail closed |
| Read DB unavailable | read unavailable, writes may continue | independent service boundaries |
| DB/broker single-node failure | degraded/unavailable local system | no HA claim |

Strong local transactions enforce invariants; cross-service projection and deletion converge under recovery assumptions. At-least-once messaging, not exactly-once. No global ordering or global ACID. Backpressure via bounded pools, pull batches, deadlines and retry jitter. Poison messages quarantined with minimal metadata and operator redrive. No unbounded retries without visibility.

## 12. Privacy threat boundaries and release

Trust boundaries: public client, service network, databases/backup operators, broker, key mounts and telemetry. Threats include ID guessing, arbitrary purpose, stale consent, database dump, cross-purpose linkage, token vault compromise, message replay, raw PII in traces, partial deletion and restoration resurrection. Controls: signed identity + grants, default-deny policy, authoritative checks, field AEAD and KEK separation, minimized projections/messages, scoped tokens, version/tombstones, durable workflow, sanitized telemetry. Residual risks: compromised authorized process or operator, plaintext in memory/transit without TLS, linkable metadata, auxiliary information, backups and downstream copies. Maintain data inventory and explicit retention; reconcile deletion markers before restored data is served.

Secondary release: authorized bounded dataset, remove names/emails/internal IDs/tokens, generalize age and ZIP, group by all declared quasi-identifiers, suppress classes smaller than k, validate output, no persistent export by default. K-anonymity is a property of the released dataset relative to modeled identifiers, not a guarantee of anonymity or legal compliance. Restrict repeated releases and document residual attacks.

## 13. Deployment and observability

```mermaid
flowchart TB
    Host[Developer host] -->|8080| C[Command container]
    Host -->|8081| Q[Query container]
    subgraph Compose[Private Docker Compose network]
        C
        Q
        P[Privacy container]
        L[Lifecycle container]
        PG[(PostgreSQL: four logical DBs)]
        N[(NATS JetStream persistent volume)]
        O[OTel trace collector/viewer]
        C --> PG
        Q --> PG
        P --> PG
        L --> PG
        C --> N
        Q --> N
        L --> N
        C --> O
        Q --> O
        P --> O
        L --> O
    end
```

Only public HTTP and optional local trace UI exposed; distinct DB credentials and KEK files. Persistent volumes survive normal shutdown; explicit reset separate. Health and readiness documented; startup order not a reliability guarantee. Structured logs allowlist operation, service, trace/request ID and error category. Do not attach raw records, tokens, keys or subject identifiers to spans or metrics. Trace async work via context propagation/span links. Metrics: request latency, outbox age/backlog, projection lag, consumer redelivery, workflow retries/duration, policy denials. Scale stateless Command/Query and workers independently; DB and broker remain bottlenecks. Test replica behavior rather than claim linear scaling.

## 14. Validation and milestones

Core acceptance: encrypted SQL fields and wrapped keys, separate read/write models, authorized CRUD, minimal event envelope, atomic outbox, durable idempotent projections, stale-read denial, complete three-store erasure and restart recovery. Reproduce broker outage, duplicate/reordered events, concurrent update/delete, worker crash and key tamper. Then add retention, bounded release, key rotation, traces and benchmarks. Record actual commands/results; diagrams are intended architecture, not evidence of running software.
