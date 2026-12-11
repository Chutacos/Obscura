# Working on Obscura

Read [the project specification](CODEX_PROMPT.md), [architecture overview](ARCHITECTURE.md), and [implementation status](docs/IMPLEMENTATION_STATUS.md) before changing a service. Use [the implementation plan](docs/IMPLEMENTATION_PLAN.md) for phase gates, [the service contracts](docs/architecture/SERVICE_CONTRACTS.md) for interfaces, and [the schema plan](docs/architecture/SCHEMA.md) for persistence. Update affected documents and record design changes in [the ADR index](docs/adr/README.md).

## Build and verification

- Use one root Go module. Put composition roots under `cmd/` and service-owned code under `internal/`. Keep domain logic independent of HTTP, gRPC, SQL, and JetStream. Application code owns small consumer-defined interfaces and explicit transaction boundaries.
- Once the module exists, format changed Go files with `gofmt` and run `go build ./...`, `go vet ./...`, `go test ./...`, and `go test -race ./...` as supported by the environment. Run the documented database and broker suites when changing persistence, concurrency, delivery, or erasure. SQL mocks can exercise error handling. Verify database semantics on PostgreSQL.
- Generate stubs and query bindings with the repository's pinned tools. Check generation for drift. Keep generated files in sync with their sources. Document Make targets as they become runnable.
- Record actual commands, outcomes, and blockers in the status checklist. Keep failure injection deterministic, bounded, and off by default. Use synthetic fixtures. Preserve local volumes and keys during routine shutdown.

## Ownership and privacy invariants

- Command owns authoritative profiles, resource grants, lifecycle, and outbox. Query owns minimized projections and their worker. Privacy owns policy, consent, and the token vault. Lifecycle owns deletion orchestration. Each service connects to its own database with its own role.
- Authenticate callers and bind purpose to trusted identity. Establish current grant, lifecycle, and applicable policy and consent before sensitive disclosure. Fail closed when authority is unavailable. Public reads have no token-creation side effect.
- Encrypt sensitive fields before SQL. Keep KEKs separate and outside the databases. Keep raw data, tokens, keys, credentials, and subject IDs out of telemetry. Use versioned notifications with only the routing and workflow metadata required.
- Commit authoritative changes and their outbox rows together. ACK delivery only after the durable consumer effect. Fence stale projection versions and serialize erase and local writes using durable subject state.
- Accept deletion only after the pending transition, request mapping, and outbox commit. Deny subsequent ordinary access through Command. Keep tombstones through replay and restore, and report completion only after all three data owners confirm durable erasure.
