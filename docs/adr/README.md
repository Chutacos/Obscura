# Architecture decision records

These decisions are accepted for the Phase 1 design. Implementation and test evidence is tracked in [implementation status](../IMPLEMENTATION_STATUS.md).

## 001. Service ownership and messaging

**Context.** The project needs to demonstrate distributed failure and privacy boundaries on one local machine.

**Decision.** Run Command, Query, Privacy and Lifecycle separately. Use hexagonal boundaries, one Go module, four logical databases with distinct roles on one PostgreSQL server, public REST for client operations, gRPC for typed internal calls, and durable JetStream pull consumers for asynchronous work. Deploy on Compose with loopback-only public HTTP and authenticated internal channels.

**Alternatives and consequences.** A modular monolith or shared-table CRUD model reduces operational effort. Separate owners make transport failure and privacy boundaries observable, and create duplicated state, extra dependency calls and independent migrations. JetStream provides the durable pull and redelivery mechanics needed for the local workload with a small broker footprint. Kafka's partitioned log and broader operational tooling add scope. Common PostgreSQL and broker instances are local single points of failure. [JetStream pull consumers](https://docs.nats.io/learn/jetstream/pull-consumers)

**Verification.** Service builds, cross-role denial, internal caller restrictions and two-replica consumer tests.

## 002. Current state, notification outbox and projections

**Context.** Projection lag and broker outages must be compatible with durable profile writes and limited propagation of personal data.

**Decision.** Separate authoritative encrypted state from purpose-specific read models. Commit a minimal notification with the write in PostgreSQL. Publish through a leased outbox and apply current scoped snapshots using an inbox and monotonic versions. Rebuild from bounded authoritative snapshots under quiescence.

**Alternatives and consequences.** Full-state events duplicate sensitive attributes in durable infrastructure. Event sourcing adds an authoritative history and replay obligations. Direct publication after SQL commit leaves a dual-write gap. The selected pattern adds a snapshot RPC and retains potentially linkable routing metadata. Clients handle lag explicitly. Consumers handle repeat delivery.

**Verification.** Rollback, broker outage, publisher and consumer crash windows, version reordering, rebuild and canary scans.

## 003. Current authority and scoped disclosure

**Context.** A projection can still exist after a grant or consent is revoked or a deletion is accepted.

**Decision.** Command owns resource authority and lifecycle. Privacy owns policy and consent. Query requires current decisions before decryption and checks them again before disclosure where practical. Privileged projection calls use service identity and typed scope. Query applies explicit DTO field allowlists. Phase 2 uses a local seeded collection policy behind the same narrow port until Privacy is live. Compatibility changes to projection rules use a generation and a gated rebuild.

**Alternatives and consequences.** Cache-based authorization improves latency and availability while extending the stale-disclosure window. Current checks cost RPCs and reduce availability during outages. An authorized request overlapping revocation may finish. Denied resource reads use concealment responses.

**Verification.** Revoked resource/consent, purpose mismatch, incompatible projection generation and dependency outages.

## 004. Envelope encryption and scoped tokens

**Context.** SQL and backup readers should need separate key access to recover protected values. An analytics token should have a limited correlation scope.

**Decision.** Use standard Go AES-256-GCM for fields and DEK wrapping. Encrypt country alongside direct identifiers and exact demographics. Encrypt Query contact fields and its minimized analytics payload separately, and encrypt vault values. Separate store KEKs in restricted development key files. Use fresh DEKs for row rewrites and independently scoped vault entries. Generate high-entropy random tokens and enforce stable issuance with SQL uniqueness. Restrict profile access to opaque IDs and bounded lists. See the [threat model](../privacy/THREAT_MODEL.md) for key usage and restore rules.

**Alternatives and consequences.** Disk encryption protects a different boundary. A global key broadens exposure and couples rotation. Hashed emails are guessable and deterministic search indexes leak equality. Randomized field encryption adds key lifecycle work and leaves searchable plaintext fields outside the MVP. The vault is a sensitive service dependency and scoped pseudonyms can still be linked.

**Verification.** Ciphertext inspection, tamper and field/subject swap tests, key restart and failure, usage budget, and concurrent scoped issuance.

## 005. Forward recovery for erasure

**Context.** Each store commits independently and an authorized request must be fenced even while erase steps retry.

**Decision.** Command commits pending state, version, ownership mapping and outbox together. Lifecycle durably tracks three idempotent erase steps with leases. Each owner erases its data in the same transaction as its denial marker or tombstone. Retain authorized status and minimal fencing state. Prefer sequential Query, Privacy, Command steps initially.

**Alternatives and consequences.** A distributed transaction couples availability and commit coordination. Restoring erased data as compensation can reintroduce disclosure. Forward recovery keeps completed steps and may leave a visible pending or requires-attention workflow during an outage. Linkable markers and recoverable backups remain privacy risks.

**Verification.** Pre-delivery status, stale projection denial, concurrent erase and update/tokenization, partial outage, restart, duplicate confirmation and replay.

## 006. Secondary bounded release

**Context.** Dataset disclosure illustrates residual linkage risk but introduces a separate authorization and utility problem.

**Decision.** After core verification, evaluate a bounded k-anonymity demonstration with fixed quasi-identifiers, small-group suppression, current per-subject authorization and ephemeral output.

**Alternatives and consequences.** A general release framework or differential privacy would expand the project. Fixed grouping reduces utility and remains subject to auxiliary information, homogeneous attributes and differencing across repeated releases.

**Verification.** Verify each released equivalence class, empty releases, exclusion of IDs/tokens, authorization and frequency limits before recording release evidence.
