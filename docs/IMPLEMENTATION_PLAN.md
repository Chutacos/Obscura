# Implementation plan

The repository started with three tracked Markdown files and a clean worktree. This phase records implementation decisions and acceptance checks for the four-service synthetic-data demo. The API and schema documents are design contracts for the phases that produce OpenAPI, protobuf and migrations.

| Phase | Work in order | Exit evidence |
|---|---|---|
| 1. Plan | Inspect the repository and toolchain. Record decisions, trust boundaries, service contracts, schema and invariants. | Review cross-references and verify that each core invariant has a planned test. |
| 2. Command foundation | Create the module, migrations, Command binary and isolated PostgreSQL test setup. Implement authenticated POST/PATCH with grants, strict validation, local seeded collection decisions, encrypted persistence and transactional outbox. Reserve deletion for Phase 4. | Build and unit/race checks. With PostgreSQL, verify role isolation, ciphertext and restart persistence, rollback of profile plus outbox, and one winner on a concurrent versioned PATCH. |
| 3. Privacy and Query | Deploy authoritative Privacy and replace the seeded Command policy adapter. Add restricted gRPC, JetStream publication, durable Query consumption, scoped tokens, minimized projections and currently authorized reads. | Verify ACK crash windows, duplication and reordering, policy/consent changes, pending reads and fail-closed behavior. Scan persistence, notifications and telemetry for synthetic canaries. |
| 4. Lifecycle | Add durable deletion acceptance, authorized status, idempotent erase RPCs, local tombstones and durable retry/redrive. | Verify the pre-consumption status window, stale projection denial, duplicate DELETE, partial outage/restart, and replay or concurrent token/projection writes after erase. Review the core gate before secondary work. |
| 5. Secondary | Add bounded retention and dataset release, privacy-safe traces and metrics, and measured load and replica tests. Add KEK rewrapping if time permits. | Verify expiry through the same deletion path, release group sizes and suppression, trace sanitization and measured results. If rewrapping ships, verify mixed key versions and interruption recovery. |
| 6. Portfolio | Publish the reproducible quickstart, CI checks, failure demos, architecture rationale and limitations. | Run documented startup, tests, demos and checks from a clean setup. Report only observed results. |

## Phase 2 toolchain targets

| Component | Selected target |
|---|---|
| Go | 1.27.5 for development, CI and build images. The installed ARM64 toolchain reports 1.27.3. [Go downloads](https://go.dev/dl/) |
| PostgreSQL | 18.7 in local Compose and integration tests. The detected `psql` 15.2 is a client version. [PostgreSQL version policy](https://www.postgresql.org/support/versioning/) |
| PostgreSQL adapter | `github.com/jackc/pgx/v5` v5.13.0, with sqlc targeting pgx/v5. [pgx release](https://pkg.go.dev/github.com/jackc/pgx/v5@v5.13.0) |
| Migrations and generation | Goose v3.30.2 and sqlc v1.31.1. [Goose release](https://pkg.go.dev/github.com/pressly/goose/v3@v3.30.2), [sqlc release](https://github.com/sqlc-dev/sqlc/releases/tag/v1.31.1) |
| JWT and dependency scan | `github.com/golang-jwt/jwt/v5` v5.4.0 and `govulncheck` v1.11.0. [JWT release](https://pkg.go.dev/github.com/golang-jwt/jwt/v5@v5.4.0), [govulncheck release](https://pkg.go.dev/golang.org/x/vuln@v1.11.0/cmd/govulncheck) |

The published modules declare Go 1.26 or earlier as their minimum. Verify transitive requirements, tool installation and the selected pins together with the first build. Record the image digests when Compose is added. Choose exact NATS, grpc-go, protobuf compiler and plugin versions when their contracts are implemented in Phase 3, and pin observability and load tools in Phase 5.

## Core gate

Run four independently built services in the documented local environment. Demonstrate scoped CRUD and minimized disclosure, encrypted storage and separate database roles, a durable outbox and idempotent projections, denial after authoritative revocation or pending deletion, and completion after three durable erase receipts. Recover from broker outage, duplicate/reordered delivery and workflow restart. Verify stale work cannot recreate erased projections or tokens. Track observed evidence in [implementation status](IMPLEMENTATION_STATUS.md).
