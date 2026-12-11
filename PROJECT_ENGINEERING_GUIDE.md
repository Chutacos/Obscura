# Obscura — Project engineering guide and architectural rationale

**Status:** design and learning guide. No code, performance results, security audit, or compliance certification is implied. Read alongside `ARCHITECTURE.md` and `CODEX_PROMPT.md`.

## 1. What are we building, and why?

Obscura is a distributed backend for managing synthetic user profiles with privacy enforced throughout collection, storage, retrieval, event propagation and deletion. It exposes familiar CRUD functionality, but the engineering challenge is not CRUD itself. It is answering questions that arise when data, keys, authorization and workflow state are owned by different processes and may temporarily disagree.

The project has three flagship capabilities:

1. **Encrypted privacy-aware CQRS:** authoritative command model, purpose-specific query models, current authorization, application-level field encryption and scoped pseudonyms.
2. **Reliable event-driven projections:** committed changes notify other services through a durable outbox, with duplicate/reordered delivery handled correctly.
3. **Fault-tolerant distributed erasure:** durable forward-recovery workflow deletes authoritative data, projections and token/consent mappings, even when a dependency temporarily fails.

The goal is a resume-quality project for a backend/distributed systems engineer with privacy expertise. We should be able to demonstrate an invariant, deliberately violate an assumption (e.g. take a service offline), observe the behavior, and explain why the design is correct under the documented fault model. Merely listing microservices or cryptographic algorithms does not demonstrate understanding.

The project is not a generic GDPR platform, production identity provider or anonymization certification product. Use synthetic data exclusively. A complete working core is more valuable than a sprawling repository of untested features.

## 2. A concrete use case

Imagine an organization with a customer-support application and an analytics application. Support needs a name and email to respond to a customer. Analytics needs age bands, coarse geography and a stable identifier within its own processing scope. Neither should automatically receive the entire profile. An administrator may create/update profiles or initiate deletion, but access is still scoped to authorized resources. A marketing application optionally demonstrates a purpose requiring consent.

Synthetic input: Jane Doe, jane@example.com, age 28, ZIP 98660, country US. The Command Service stores encrypted sensitive attributes and a wrapped per-subject DEK. The support projection stores only encrypted contact fields. The analytics projection stores an encrypted minimized payload with age range 25–29, ZIP 986**, country US and a scoped random token. An analytics client never receives exact age or raw email. A separate dataset release may remove tokens and suppress small equivalence classes. A deletion command immediately transitions authoritative state to pending, then asynchronous workers erase all applicable stores.

This illustrates that privacy is more than securing a database: collection minimization, purpose-specific storage, authorization, key separation, restricted internal interfaces, safe telemetry, retention, and deletion are different controls addressing different risks.

## 3. How the architecture fits together

| Level | Choice | Why it matters |
|---|---|---|
| System | Microservices | Process/network failures and independent ownership are observable |
| Application | CQRS | Separate mutations from purpose-specific reads |
| Internal | Hexagonal architecture | Test application rules without infrastructure |
| Communication | REST + gRPC + NATS | Match communication mode to operation |
| Reliability | Outbox, inbox, versions, durable workflows | Handle dual-write gaps, redelivery and partial failures |
| Privacy | PDP/PEP, encryption, tokenization, minimization | Make disclosure and storage decisions explicit |

Four services are sufficient: Command, Query, Privacy and Lifecycle. The Query Service contains a projection worker. Each owns its database, although a single PostgreSQL server hosts them locally. Two public HTTP ports avoid an unnecessary API gateway. A separate key management microservice is not needed: a local key manager adapter provides a seam for future KMS integration.

### Alternatives: modular monolith vs microservices

A modular monolith would often be the correct production starting point for a small team and CRUD workload. It reduces network overhead, operational burden and distributed consistency challenges. We choose microservices because the educational objective is distributed failure recovery, not because CRUD inherently benefits from four processes. This decision incurs real costs: deployment coordination, service credentials, additional latency, more integration tests, duplicated data and more failure modes. Keep services few and responsibilities coherent.

### Why not seven services?

Splitting policy, token vault, transformation, audit, API gateway and analytics into separate services increases complexity without improving the core demonstration. Policy and tokenization can coexist within Privacy; lifecycle can own retention; Query can own its projector. Extract a new process only when a distinct scaling, trust, ownership or availability requirement justifies it.

## 4. Why Go?

Go is appropriate for network services: compiled binaries, a small language, explicit error handling, interfaces, a strong standard HTTP library, context cancellation, goroutines and mature database/RPC libraries. Its ecosystem is convenient for cloud and distributed infrastructure.

Compared with Python, Go makes types and error paths explicit and supports lightweight concurrent workers without an application-level async framework. Python remains excellent for fast iteration, data science and analytics. Compared with Rust, Go generally has a smaller learning burden for service development; Rust provides stronger compile-time memory ownership controls but can require more effort for this project. None of these choices guarantees throughput. Benchmark rather than assume.

Learn the distinction between goroutines (concurrent execution), channels (communication), context (cancellation/deadline propagation), mutexes (local coordination), and database locks (coordination across processes). A channel is not a durable distributed queue. A Go mutex does not protect a row from another replica. A goroutine that waits forever on an unavailable dependency is a resource leak. Bound worker count and queue size, propagate cancellation, and prefer simple synchronous code where concurrency is unnecessary.

## 5. CQRS in depth

Command Query Responsibility Segregation separates operations that mutate state from operations that retrieve it. A command expresses intent, enforces invariants and changes authoritative state; a query returns a representation tailored to the caller. Commands can return ID/version/status without becoming queries. Queries should not perform hidden business mutations such as creating token mappings on demand.

CQRS can use a single database and separate code models. It can also use distinct models in one DB, or independent services with asynchronous read stores. None is the uniquely official definition of full CQRS. For this project, distributed CQRS means separate command/query processes, models, repositories and logical databases, synchronized via events. This is a deliberate advanced implementation.

### Why separate models?

The write model cares about validation, version conflicts, lifecycle transitions, authorized collection and transactional invariants. The read model cares about efficient retrieval and data minimization. A single CRUD entity often exposes too much if serialized directly. A dedicated projection makes it natural to store only the fields that support a purpose.

| Command model | Query models |
|---|---|
| Source of truth | Derived, disposable/rebuildable representations |
| Exact sensitive attributes encrypted | Purpose-minimized attributes encrypted as appropriate |
| Version checks and lifecycle transitions | Projection versions and tombstones |
| Transactional outbox | Transactional inbox and projection updates |
| Changes accepted independently of projector | Reads may lag, must check current authorization |

Independent service scaling is possible, but the command-side lifecycle checks performed by queries can create a bottleneck. That is a conscious trade-off rather than a promise of infinite read scalability.

### Why not event sourcing?

Event sourcing persists state transitions as the authoritative history and rebuilds aggregate state by replaying events. CQRS does not require this. Event sourcing provides audit/history and replay capabilities but adds event evolution, snapshotting, migration, replay and privacy lifecycle challenges. Immutable histories containing personal data are particularly challenging to erase. It is possible to build privacy-aware event sourcing using references and carefully managed encryption, but it is beyond the learning scope.

Obscura instead persists current authoritative state in PostgreSQL and publishes minimal notifications through an outbox. Notifications may expire; they are not sufficient to reconstruct every historical state. Read-model rebuild therefore uses current authorized snapshots, not arbitrary replay. For MVP, quiesce writes during a bounded rebuild; later use a high-water mark and catch-up/reconciliation protocol.

### What about read-your-writes?

After PATCH returns version 2, GET may temporarily return version 1 because the projector has not processed the notification. This is expected, not necessarily a bug. The client can poll for minimum version 2 with bounded retries. A version-aware read can return 409 and Retry-After rather than stale data if requested. Do not make the command wait for the query database, because that couples availability and defeats much of the asynchronous design. However, stale privacy permission is never an acceptable substitute for a current authorization check.

## 6. Hexagonal architecture and Go design

Hexagonal architecture (ports and adapters) separates application logic from technologies such as PostgreSQL, gRPC, NATS and HTTP. Domain rules know nothing about transport frameworks. Application use cases depend on narrow interfaces (ports). Infrastructure implements them; main wires implementations into constructors. This overlaps with Clean Architecture and layered architecture, but the focus is dependency direction, not a rigid directory count.

Illustrative code, not a complete implementation:

```go
type UserWriter interface {
    CreateWithEvent(ctx context.Context, user User, event Notification) error
}
type CollectionPolicy interface {
    Evaluate(ctx context.Context, principal Principal, fields []Field) (Decision, error)
}
type CreateUserHandler struct {
    writer UserWriter
    policy CollectionPolicy
}
```

`CreateWithEvent` is intentionally atomic. A generic repository with independent `Save` and `Publish` calls would obscure the dual-write problem. The SQL adapter may use a transaction or a unit-of-work abstraction, but the invariant must be visible. Define interfaces where they are consumed; Go types implement them implicitly. Direct constructor injection avoids service locators and dependency frameworks. Use concrete types when substitution is not useful.

| Pattern | Practical use | Avoid |
|---|---|---|
| Repository | Encapsulate domain-specific SQL | Generic CRUD abstractions hiding transactions |
| Adapter | Translate infrastructure contracts to ports | Wrappers that add no boundary or value |
| Strategy | Select known masking/generalization transforms | Reflection-heavy registry for three simple functions |
| Dependency injection | Explicitly provide policy/repository/key manager | Global mutable singletons |
| State machine | Valid deletion/workflow transitions | Unstructured flags and contradictory statuses |
| Unit of Work | Preserve local atomic invariants | Distributed ACID illusion |

Domain-driven design informs service boundaries, aggregates and language. Full DDD tactical/strategic machinery is not a requirement. Similarly, a separate command bus is optional, not what makes CQRS valid. Query handlers can use simpler models than command aggregates.

## 7. Technology choices and alternatives

| Selected | Alternative | Rationale and limitations |
|---|---|---|
| net/http | Gin, Echo, Chi | Standard library makes handlers/middleware visible; router libraries can improve ergonomics if needed |
| gRPC/Protobuf | Internal JSON REST | Typed contracts, generated clients and deadlines; introduces schema/tooling complexity |
| PostgreSQL | DynamoDB, MongoDB | Transactions, constraints, indexes, row locks and SQL projections; a single local server is a bottleneck |
| pgx + sqlc | ORM, handwritten database/sql | Explicit SQL and typed generated access; requires managing queries/migrations |
| NATS JetStream | Kafka, RabbitMQ | Durable messaging with relatively compact local setup; not automatically a replicated HA log |
| Docker Compose | Kubernetes | Reproducible single-machine demo; no claim of orchestration across hosts |
| Local KEK adapter | AWS KMS, Vault | No external account required; weaker operational trust and key protection than managed systems |
| OpenTelemetry | Vendor-specific SDK | Portable trace instrumentation across services; requires exporter/collector configuration |
| JWT demo identities | Full OAuth/OIDC provider | Demonstrates verified identity and scopes without building IAM; not production authentication |

REST is the external contract because CRUD clients benefit from familiar HTTP methods, status codes and easy curl demos. gRPC is useful internally for policy evaluation, snapshots and erase RPCs where a caller needs a result before proceeding. NATS is used for asynchronous notifications/workflows that do not need the original caller to remain connected. Do not make every operation asynchronous or every internal call an event just to showcase technology.

Kafka would be reasonable for high-throughput retained streams and long replay workloads. RabbitMQ would also suit durable work queues. JetStream is a scope choice: local footprint and relevant durable consumer/ACK behavior. No blanket claim that it outperforms alternatives. PostgreSQL works because the core data is structured and local transactions are essential. Four different database products would add operational complexity without a demonstrated access-pattern benefit. Separate logical databases and credentials teach ownership without requiring four servers.

## 8. Privacy by design: the engineering interpretation

Privacy by design means designing for privacy from the beginning and throughout the lifecycle. Privacy by default means the ordinary configuration discloses the minimum necessary information. Neither is a single algorithm or compliance certification.

| Principle | Concrete design | Limitation |
|---|---|---|
| Data minimization | Strict collection allowlists, purpose-specific projections, minimal events | Some identifiers remain needed for coordination |
| Purpose limitation | Authenticated principal bound to permitted purpose and fields | Cannot prove a downstream client uses data only for its stated purpose |
| Privacy by default | Default deny, fail closed, no raw model serialization | Lower availability during authority outages |
| Storage limitation | Expiration invokes durable deletion | Backups and external copies need separate lifecycle controls |
| Accountability | Document policy versions, data inventory, workflows, sanitized telemetry | Audit metadata may itself be personal |
| Confidentiality/integrity | AEAD, key separation, scoped access | Authorized processes see plaintext during use |

Privacy principles can conflict with other objectives. A read-model replica improves retrieval but increases data copies. More detailed logs improve debugging but can expose personal information. Stable tokens enable longitudinal analytics but increase linkability. The engineering task is to choose proportional controls, document assumptions and validate what can be validated.

### Authentication, authorization, purpose, consent

Authentication answers who the principal is. Authorization answers whether it may perform an operation on a resource. Purpose restricts why a particular set of attributes may be processed. Consent is a possible basis or condition for processing, not a universal replacement for authorization. A valid JWT alone does not permit access to all users. Never accept a user-supplied `purpose=admin` or trust an opaque UUID as permission. Verify signature, issuer, audience, expiration, algorithm and scopes; map principal to authorized purposes and resource grants. The Privacy Service evaluates current policy and optional consent. Command/Query enforce it. A policy decision point without enforcement is not useful.

### Threat modeling

Draw data flows and identify assets, actors, trust boundaries, threats, controls and residual risk. Use STRIDE ideas for spoofing/tampering/disclosure and LINDDUN ideas for linkability, identifiability and other privacy threats. Keep the model concise and tied to tests.

| Threat | Mitigation | Residual risk |
|---|---|---|
| Resource ID guessing | Resource grants, concealment, scoped status access | Compromised authorized principal |
| Database dump | Application AEAD, separate KEKs | Process or key compromise, metadata exposure |
| Cross-purpose tracking | Scoped random tokens | Correlation through demographics or auxiliary data |
| Stale consent/deletion | Authoritative checks, fail closed | Overlapping in-flight requests and prior disclosures |
| Raw PII in broker/logs | Minimal notification, allowlisted telemetry, canary tests | Linkable IDs and unforeseen instrumentation |
| Replay after deletion | Version checks, durable tombstones | Incorrect backup restoration or premature marker expiry |
| Partial erasure | Per-store confirmations, durable forward retry | Unavailable store, external copies, backup retention |

## 9. Encryption at rest — what we are actually demonstrating

Disk encryption protects against certain physical storage loss scenarios. Database storage encryption protects covered files/backups at the storage layer. Neither necessarily prevents a user who can query a running database from seeing plaintext. Application-level encryption encrypts before persistence. A database dump without corresponding keys contains ciphertext rather than raw sensitive fields. It still exposes schema, row counts and potentially linkable metadata.

CQRS does not enable encryption in a way a monolith cannot. It helps create distinct purpose-specific read stores and key boundaries. A compromised analytics read database need not contain raw names or emails; a compromised Query KEK does not automatically decrypt Command data if keys are separated. This is defense in depth, not immunity to process compromise.

### Why AES-256-GCM?

AES-GCM is authenticated encryption with associated data (AEAD). It provides confidentiality and detects unauthorized changes to ciphertext and authenticated context when used correctly. AES-256 uses a 256-bit key; the security of GCM also depends critically on nonce uniqueness and usage bounds. Encryption without authentication (e.g. raw CBC) is not an appropriate default. ChaCha20-Poly1305 is a valid alternative; we choose AES-GCM for standard library support and familiar envelope encryption demonstration. Do not write custom primitives.

For each field, generate a fresh nonce using a cryptographically secure random source under a DEK. Never deliberately reuse a nonce with the same key. Bound the number of random-nonce encryptions per key and rotate before unsafe limits. Persist nonce, ciphertext/tag and format/key metadata. AAD binds ciphertext to canonical store, subject, field and cryptographic context so copying an email ciphertext into a name field or another subject fails authentication. AAD is authenticated, not encrypted. Avoid putting secrets there. Avoid binding mutable aggregate version unless every affected encrypted field is re-encrypted when the version changes.

Illustrative Go structure:

```go
type EncryptedField struct {
    FormatVersion uint8
    Nonce         []byte
    Ciphertext    []byte // includes authentication tag
}
```

Use vetted AEAD APIs, validate formats and authenticate before interpreting plaintext. Test wrong key, tampering, swapped field/subject, malformed input and successful restart. Never fall back to plaintext on failure. Sensitive fields should be encrypted before being passed as SQL bind parameters. Memory and transport require separate considerations; Go does not promise reliable zeroization of all plaintext copies.

### Envelope encryption

A DEK encrypts actual data. A KEK wraps the DEK. The wrapped DEK is stored alongside ciphertext or key metadata, and the plaintext KEK stays outside the database. A separate DEK per subject per store (or scope) reduces how much data one DEK can decrypt. Separate Command, Query and Privacy KEKs reduce cross-store blast radius. The local adapter loads restricted development keys; a managed KMS would enforce stronger access/audit controls and reduce key exposure in application configuration.

Why not one global AES key? It is simpler but all protected fields share a large blast radius and rotating it requires re-encrypting data. Envelope encryption enables KEK rotation by rewrapping DEKs without touching every field. It introduces metadata, lifecycle and operational complexity, so use a small interface instead of building a custom KMS. Key rotation is secondary; demonstrate mixed key versions, interruption recovery and key retention until verification. Losing a KEK can make data permanently inaccessible. Never commit keys or silently regenerate on restart.

### Search and encryption

Randomized ciphertext does not support ordinary equality predicates on plaintext. For MVP, use opaque ID lookups and bounded lists, not email search. If exact lookup is required later, a blind index can store `HMAC(independent_index_key, normalized_email)`. It supports equality checks but leaks equality/frequency and may enable guesses if the index key is compromised. A bare SHA-256 email hash is vulnerable to dictionary attacks. Deterministic encryption also exposes equality. Do not advertise encrypted search as free of leakage. Range/prefix search requires more complex approaches with further leakage or cost.

### Cryptographic erasure

Destroying all usable copies of a data encryption key can make encrypted data computationally inaccessible. Deleting a wrapped DEK from a live database is not sufficient if a backup still contains it and the KEK can unwrap it. Cached keys, replicated stores, plaintext exports and restoration policies must be considered. A local demonstration can disable live key access and remove wrapped DEKs as part of deletion, but must not claim irreversible cryptographic erasure. True per-subject key destruction requires independently destroyable key material and a backup-aware key lifecycle. Keep it as stretch; physically delete application records too, without claiming media sanitization.

## 10. Pseudonymization and anonymization

A pseudonym replaces direct identifying information with a token or other representation while retaining some possibility of reidentification/linkage. A random scoped token is stable within an authorized purpose, different across purposes, and stored in a restricted mapping vault. Generate it with `crypto/rand`, enforce unique `(subject,scope)` and token uniqueness, serialize concurrent creation and erase with local state locks. Encrypt token values at rest; any uniqueness digest/index and subject IDs still carry metadata risks.

Why not hash an email? Emails have limited entropy and may be guessed. Even a stable keyed pseudonym can allow cross-context linkage if the same scope/key is reused. Random tokens provide independent mappings and straightforward scope separation, at the cost of vault state and a service dependency. Tokens are not anonymous. A vault compromise can reveal associations; a token combined with age/ZIP can remain identifying.

### K-anonymity secondary demonstration

For a bounded authorized release, remove all direct identifiers and persistent tokens. Generalize ages to five-year bands and ZIPs to three-digit prefixes, then group by the complete chosen quasi-identifier tuple `(age_band, zip_prefix, country)`. Suppress every class with fewer than k members. Revalidate remaining classes. Example with k=3:

| Generalized tuple | Count | Decision |
|---|---:|---|
| 25–29, 986**, US | 4 | Release group |
| 30–34, 986**, US | 2 | Suppress group |
| 25–29, 841**, US | 3 | Release group |

9 input, 7 released, 2 suppressed, minimum released class size 3. These are synthetic illustrative counts, not benchmarks. This addresses some singling-out risk relative to declared quasi-identifiers; it does not guarantee anonymity. Homogeneous sensitive values can leak attributes. Auxiliary knowledge can link individuals. Repeated releases and differencing can reveal information. Generalization reduces utility. Bound releases and frequency, document residual risks and avoid persistent exports by default. Differential privacy would add formal neighboring-dataset guarantees and budget accounting, but it is deliberately outside the MVP. It would complement rather than magically replace these controls.

## 11. Event-driven CQRS and the dual-write problem

Suppose a handler commits user version 2 and then calls NATS. If the broker fails, the database says version 2 but the read store may never learn it. Reversing the order is also unsafe: the event can publish before a failed DB commit. There is no ordinary local SQL transaction that atomically commits both PostgreSQL and NATS.

**Transactional outbox:** write the user update and event notification row in one local transaction. Either both commit or neither does. A separate publisher claims pending rows, sends the message, waits for broker ACK and marks it published. Broker outage leaves durable pending work. This is not exactly-once delivery: a crash between ACK and published marking can send the same event again. A DB lease/claim token avoids unsafe overlapping workers; expired leases recover crashes. Keep transactions short rather than holding locks across slow network calls.

**Inbox/idempotent consumer:** insert processed event ID and apply local projection/workflow state in one transaction. ACK only after commit. If the worker crashes after commit before ACK, redelivery becomes a no-op. If it crashes before commit, the transaction rolls back and redelivery applies the effect. A unique event ID alone does not prevent stale events or make remote RPCs exactly once. Use aggregate version checks and idempotent remote operations too.

| Failure window | Durable state | Recovery |
|---|---|---|
| Before command commit | neither user change nor event | retry command according to idempotency contract |
| After commit before publish | user + pending outbox | publisher recovers |
| After broker ACK before marking | user + pending row + broker message | duplicate possible, consumer deduplicates |
| Consumer before commit | no durable projection/inbox effect | redelivery |
| Consumer after commit before ACK | durable projection/inbox | duplicate no-op |
| Erase RPC succeeded before workflow step recorded | remote tombstone/erase committed | retry same idempotent operation |

### Event notification versus event-carried state transfer

A full-state event might contain name, email, exact age and ZIP. It can make consumers independent of a subsequent RPC, but duplicates personal data in outbox, broker storage, dead-letter queues, logs, replicas and backups. Obscura sends minimal event type, subject ID, version, timestamp and correlation metadata. Projector then requests latest purpose-specific snapshot from Command via gRPC. This creates an additional dependency and RPC cost, but reduces exposure and simplifies retention. Subject IDs still count as potentially personal; broker must be access controlled and retained only as needed.

An event for version 2 can lead to fetching version 3. Apply actual snapshot version 3, then ignore a later-arriving version 2 event. No need to recreate intermediate versions because events are notifications, not an authoritative history. If a deletion marker exists, reject every old create/update notification regardless of version; IDs never reused. If Command says pending/deleted, do not fetch or project PII. Use local transactional subject state to fence racing writes and erases.

### Consumer groups and backpressure

Query and Lifecycle have different durable consumers; each receives relevant events. Multiple instances within one group compete for work rather than every replica receiving a separate copy. Limit pull batch, pending acknowledgements, worker count, database connections and retry rate. A slow consumer creates lag; monitor it. Retry transient failures with exponential backoff and jitter, not tight loops. Invalid schema is not cured by retrying; quarantine minimal metadata, surface alerts and provide controlled redrive. A dead-letter queue is not a garbage bin for indefinite personal data retention.

## 12. Consistency, availability and privacy

Strong local transactional consistency is not the same as global atomicity. Separate services cannot assume they observe the same moment. Ordinary profile changes converge asynchronously. Authorization changes must not be inferred from stale projection data. Query checks authoritative lifecycle/grants at Command and policy/consent at Privacy before decrypting/returning. If an authority is unavailable, deny or return 503. Encryption alone does not solve stale authorization because an authorized process may still have decryption ability.

### Important precision: in-flight requests

Suppose a read is authorized at t1, deletion commits at t2, and the read response is delivered at t3. An earlier authorization can overlap deletion. Checking again immediately before disclosure reduces the window but cannot make a network response atomic with a remote deletion. Our guarantee is that a normal read whose authoritative check happens after accepted deletion/revocation cannot disclose. Already authorized overlapping requests may finish; document this. A stricter guarantee would require a coordinated protocol, such as fencing access leases and draining in-flight operations before acknowledging revocation, with substantial availability and complexity cost. Do not promise instant universal deletion.

Similarly, a token generation request authorized before pending state could reach Privacy after that transition. Privacy local tombstones serialize token creation with erase. The workflow cannot complete until erase is durable, and no new token can be created after the vault tombstone. Stale projections are never served after authoritative denial. These are specific testable invariants rather than vague promises of strong consistency.

### CAP and trade-offs

Under a network partition, a distributed system cannot simultaneously guarantee availability for every request and strong consistency in the formal CAP sense. Obscura is not a single replicated database to label simplistically CP or AP. Instead we define behavior per operation: privacy-sensitive requests sacrifice availability when authority cannot be established; authorized local mutations may proceed during broker outage because outbox is durable; query freshness is eventual. PostgreSQL/NATS are single-node in the demo, so no multi-node consensus or partition tolerance claim is warranted. Explain these concrete decisions rather than memorizing acronyms.

## 13. Distributed erasure: saga-like forward recovery

A distributed deletion cannot rely on a single ACID transaction across four logical stores. Command first authorizes DELETE, locks the user, transitions pending, increments version, and persists workflow request/outbox atomically. Return 202 Accepted, not 200 completed. New normal reads and updates are denied through authoritative checks. The Lifecycle Service consumes the notification, durably creates workflow and steps, and acknowledges only after commit.

Three steps: remove Query projections and set tombstone; remove Privacy token/consent data and set tombstone; remove Command encrypted user/keys and keep minimum deletion marker/request mapping. The order is flexible given the invariants. Each RPC returns durable confirmation, not just scheduling success. If Privacy is offline, Query/Command steps may already be finished; Lifecycle retries only incomplete steps with persisted backoff. Completion requires all three. If retries exhaust, retain unresolved state for operator redrive. Status lookup is authorized, including the interval before Lifecycle receives the event.

Traditional saga patterns coordinate local transactions, sometimes using compensating transactions to undo successful steps. For privacy deletion, restoring erased data is the wrong compensation. Use forward recovery: keep completed steps, retry incomplete ones, escalate if necessary. This is a saga-like durable workflow rather than an assertion that all sagas must compensate. Two-phase commit would introduce distributed transaction coupling, blocking and coordination complexity; it is unnecessary for asynchronous erasure with explicit pending state.

### Prevent resurrection

Concurrent update/delete: Command uses row locks or optimistic versions and checks active status in the same transaction as update. Concurrent projection/delete: Query uses a subject-state row lock and durable tombstone; if erase wins, stale projection cannot insert; if projection wins, erase removes it. Privacy uses the same local pattern for token/consent mutations. Duplicate DELETE returns same durable request; duplicate erasure RPCs return existing successful result safely. Never reuse subject IDs. Do not retire tombstones while old messages or backups could restore state. Before serving restored databases, reconcile against authoritative deletion records; a quiesced restoration procedure is sufficient to document for MVP.

### Retention, backups and scope

Retention scheduler queries indexed expiration candidates through Command API and calls same deletion use case with trusted identity and current expiry check. Avoid separate deletion implementation. Bounded batches and idempotency protect concurrent schedulers. Data retention also applies to outbox, broker, inbox, markers, status and traces. A marker can itself be personal; retain only necessary metadata and document horizon. Database row deletion is not instant removal from WAL, snapshots, backups or physical media. External clients may already possess copies. Do not claim erasure beyond controlled live stores and documented backup policy.

## 14. Observability and performance

Use structured logging with allowlisted operation, outcome, duration, service, trace/request ID and sanitized error category. No raw request/response body, SQL parameters, credentials, keys, tokens or unnecessary subject IDs. Automatic instrumentation may capture URL paths, exception strings or SQL; configure and test it. Trace HTTP to gRPC and async events using trace context/span links rather than holding one HTTP span open for an entire deletion workflow. Metrics use bounded labels, not per-user IDs. Measure projection lag, outbox backlog/age, policy failures, event redelivery, deletion duration and retry counts.

Observability should answer: Is the broker down? Is the projector lagging? Are workflows stuck? Did a key error cause fail-closed behavior? Can we trace a single operation without exposing the subject? Logs are not a substitute for durable workflow state.

### Benchmark design

Use k6 for end-to-end latency/throughput and Go benchmarks for isolated transforms. Test one vs two Command/Query replicas with explicit load distribution and fixed DB/broker resources. Report machine, Go version, dataset size, concurrency, duration, connection pools, p50/p95/p99, throughput, errors and projection/deletion lag. Separate request acceptance from workflow completion latency. Scaling may worsen throughput if DB locks, connection pools, encryption or authorization RPCs dominate. An honest negative scaling result with bottleneck explanation is valuable. Do not invent numbers or claim production SLA from local experiments.

## 15. Testing: evidence of engineering competence

Unit tests validate pure rules quickly; integration tests validate actual DB/broker semantics; end-to-end tests verify contracts and workflows; failure injection verifies recovery. Mocking SQL cannot prove transaction rollback or row locking. Race detector detects some Go memory races, not distributed races; use concurrent integration tests and invariant assertions for those.

| Demonstration | Evidence to collect |
|---|---|
| Encrypted persistence | SQL inspection shows ciphertext and wrapped keys; tamper test denies decrypt |
| Purpose-specific access | Same synthetic user yields contact view vs minimized analytics view |
| Unauthorized access | Invalid principal/resource/purpose denied; no sensitive response |
| Broker outage | Command commit with pending outbox; recovery publishes and projects |
| Duplicate/reordered notification | Stable projection version; no duplicate logical effect |
| Stale read after delete | Paused projector still contains row, API denies via authoritative check |
| Privacy outage during erasure | Workflow stays incomplete, retries after restart, all three confirm |
| Concurrent token/erase | Tombstone prevents recreation after local erase |
| Worker crash | Durable state survives restart and redelivery |
| Privacy leak regression | Synthetic canary values absent from prohibited DB columns/events/logs/traces |

Run formatting, go vet, unit/race tests, integration/e2e and dependency scan in CI where supported. Use deterministic fault hooks disabled by default, bounded polling and explicit timeouts. Do not rely on sleep alone for correctness. Document exactly which tests ran, environment limitations, and what remains unverified.

## 16. Decision records to write as implementation proceeds

These are proposed ADR summaries, not substitutes for implementation evidence.

| ADR | Decision | Rejected/deferred alternative | Consequence |
|---|---|---|---|
| 001 | Four services | Monolith or many tiny services | Real network boundaries, more operational burden |
| 002 | Distributed CQRS | Shared CRUD model | Minimized projections, eventual consistency |
| 003 | No event sourcing | Immutable authoritative history | Simpler erasure, snapshot-based rebuild |
| 004 | Hexagonal architecture | Infrastructure-centric handlers | Testability, disciplined interfaces |
| 005 | One PostgreSQL server, four DBs | Shared tables or multiple products | Ownership without local infrastructure sprawl |
| 006 | REST/gRPC/JetStream | All synchronous or all asynchronous | Appropriate communication semantics, multiple contracts |
| 007 | Minimal event notification | Full-state event transfer | Reduced PII duplication, extra snapshot RPC |
| 008 | Outbox/inbox | Direct dual write | Durable recoverability, duplicates expected |
| 009 | Current authorization | Cached projection grants | Fail-closed behavior, latency and availability costs |
| 010 | AES-GCM and envelope encryption | Disk-only/global key | Field protection and key separation, key lifecycle burden |
| 011 | Scoped random tokens | Plain email hash/global token | Reduced cross-purpose linkage, vault dependency |
| 012 | Forward erasure recovery | Restore compensation/2PC | Durable pending states, retry and escalation |
| 013 | Compose and local KEK | Kubernetes/managed KMS | Accessible demo, explicitly limited trust/HA |
| 014 | Bounded k-anonymity later | General release framework/DP | Focused privacy demonstration, residual risk |

Each actual ADR should contain context, chosen decision, alternatives, consequences, status and links to tests or implementation. Change it when reality changes rather than preserving an obsolete architecture diagram.

## 17. Recommended implementation sequence and scope control

**Core milestone A:** Command service with Go interfaces, HTTP, PostgreSQL, authentication/resource grants, encrypted persistence, version checks and atomic outbox. Verify ciphertext and transaction rollback. **Milestone B:** Privacy and Query, gRPC, policy evaluation, scoped tokens, minimized encrypted projections, JetStream and reliable synchronization. Verify duplicate/reorder handling and fail-closed reads. **Milestone C:** Lifecycle, authoritative pending state, three-step durable erasure, tombstones and restart/failure demo. At this point the flagship project is usable. **Milestone D:** secondary features, retention, bounded k-anonymity release, traces, load tests and optional key rewrap. **Milestone E:** polish docs, CI, reproducible demo and interview explanations.

Do not spend days designing an enterprise platform before a single vertical slice works. A four-to-six-week schedule is illustrative, not a guarantee; learning Go and debugging distributed races may take longer. If time is constrained, postpone secondary release/rotation/scale experiment rather than compromise authorization, encryption or deletion correctness. Differential privacy, KMS/Vault, blind indexes, crypto erasure, Kubernetes and consensus are explicitly future work.

## 18. Interview questions and suggested answers

**Why did you use CQRS?** The write model enforces domain/lifecycle invariants, while the read models are purpose-specific and minimize stored attributes. Separate services/stores make synchronization and failure behavior demonstrable. CQRS is not required for encryption or microservices; we deliberately used distributed CQRS for this project.

**Why not event sourcing?** Current encrypted state is authoritative. Minimal notifications avoid keeping a permanent history of personal attributes and reduce complexity. Rebuild from current authorized snapshots rather than claiming complete replay.

**How do you avoid losing a message if the broker is down?** Commit user mutation and outbox row in one PostgreSQL transaction; a durable publisher retries pending rows and marks them after broker ACK. Duplicate delivery remains possible; consumer inbox/version checks make logical effects safe.

**Why not exactly once?** Producer/consumer crashes can occur between durable state changes and acknowledgement. Even broker deduplication cannot make external side effects globally atomic. At-least-once delivery plus idempotent local/remote effects is the explicit design.

**What happens when GET follows PATCH immediately?** Projection may lag. Return its documented version or projection-pending/minimum-version response. Current authorization remains mandatory. No fallback to unfiltered command data.

**What if deletion is accepted and projection is stale?** Command pending state is authoritative. Query checks it before disclosure and fails closed if unavailable. Physical erase follows asynchronously. Already-authorized in-flight reads are a documented limitation.

**How do you prevent data resurrection?** Never reuse IDs; version checks and local durable tombstones serialize deletion with projection/token mutations. Retry remote erase idempotently. Reconcile restored backups before serving data. Do not expire markers before the replay/restore horizon.

**Why envelope encryption?** Per-subject/store DEKs reduce key blast radius and separate data encryption from KEK lifecycle. Rewrapping DEKs can rotate a KEK without re-encrypting every field. A local KEK adapter is development-only, not a managed security boundary.

**What does AAD do?** Authenticates contextual metadata such as subject and field, preventing ciphertext substitution between contexts without tag failure. It does not hide the AAD. Unique nonces under a key are essential.

**Can encryption prevent an authorized process from leaking data?** No. It primarily protects against storage compromise without keys. Runtime authorization, least privilege, process security, TLS, telemetry minimization and trust assumptions remain necessary.

**Why not store hashes as anonymous IDs?** Low-entropy PII hashes are guessable and stable IDs can link records. Scoped random tokens reduce cross-purpose linkage, but remain pseudonymous personal data.

**Does k-anonymity guarantee anonymity?** No. It ensures a modeled equivalence-class size for a given release; auxiliary data, homogeneity and repeated releases can still disclose information. Document residual risk.

**How does your saga differ from traditional compensation?** Privacy deletion should not restore erased data. The workflow persists completed steps and retries incomplete ones until all stores confirm or operator attention is needed.

**Why are databases separate if on one server?** Logical ownership, separate credentials and no cross-service SQL dependencies are the architectural point. One physical instance limits local complexity and is a single point of failure, not HA.

**What would you change for production?** Managed identity and service TLS, KMS/HSM-backed keys, replicated DB/broker, formal threat assessment, backup/restore reconciliation, operational alerting, policy/consent governance, capacity testing and stronger trust isolation. Evaluate whether all four services are justified at actual scale.

## 19. Resume and portfolio presentation

Suggested bullets only after implementation and verification:

- Architected an event-driven Go backend with distributed CQRS and hexagonal architecture, separating authoritative writes from asynchronous purpose-specific read projections.
- Implemented privacy-by-design controls using AES-256-GCM field encryption, envelope key management, scoped pseudonymization and current purpose/resource authorization.
- Designed durable distributed erasure with transactional outbox, idempotent consumers, lifecycle fencing and forward-recovery orchestration across three data-owning services.
- Validated resilience and consistency using concurrent integration tests, failure injection, distributed tracing and measured workload benchmarks.

Replace or omit unimplemented claims. Add real quantitative results only when measured with documented methodology. A strong README should make the architecture, quickstart, privacy controls, failure demo and limitations visible without requiring the reader to parse all source files. A short demo recording showing a broker outage, stale projection denied after deletion, recovery and ciphertext inspection is more persuasive than dozens of framework badges.

## 20. Final learning checklist

Before presenting the project, be able to explain without relying on generated code: transaction boundary; difference between CQRS and event sourcing; why notifications omit raw attributes; each ACK/crash window; idempotency versus ordering; goroutine cancellation; database lock versus local mutex; authority and stale-state semantics; AES-GCM nonce/AAD/key lifecycle; pseudonymization versus anonymization; deletion state machine and resurrection prevention; backup limitations; why local deployment is not high availability; and what measured performance actually shows.

The intended outcome is not a claim of complete privacy or distributed correctness in every possible environment. It is a cohesive system with explicit assumptions, narrowly defined guarantees, observable behavior, validated failure handling and thoughtful trade-offs. Those are the qualities worth demonstrating in a distributed systems and privacy engineering portfolio.
