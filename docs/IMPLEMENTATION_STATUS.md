# Implementation status

## Phase checklist

- [x] Phase 1 — inspected the repository and recorded the plan, agent conventions, ADRs, service contracts, schema, threats and invariants.
- [ ] Phase 2 — Command foundation and PostgreSQL acceptance checks.
- [ ] Phase 3 — Privacy, Query, JetStream and projection verification.
- [ ] Phase 4 — Lifecycle, outage/restart verification and core review.
- [ ] Phase 5 — secondary features and measured experiments.
- [ ] Phase 6 — portfolio demo, startup, CI and documentation verification.

## Core verification checklist

| Invariant | Evidence to collect | State |
|---|---|---|
| Write and outbox are atomic, with one winner per expected version | PostgreSQL forced rollback, concurrent conditional write and role isolation | Pending Phase 2 |
| SQL stores authenticated ciphertext under distinct KEKs | Synthetic canary inspection, swapped-context/wrong-key tests, restart and wrapping-budget checks | Pending Phases 2–3 |
| Purpose, resource and current consent constrain disclosure | Identity/scope mismatch, revocation with stale projection, Privacy/Command outage, and denied lists | Pending Phase 3 |
| Projections converge while tolerating lag and at-least-once delivery | Broker outage/recovery, publish and consume ACK crash windows, duplicate/reordered events, and minimum-version read | Pending Phase 3 |
| Restricted notifications and telemetry omit prohibited values | Synthetic canary scans of envelopes, SQL binds, logs and enabled traces | Pending Phases 2–5 |
| Accepted deletion denies new checks and returns the same request | Concurrent update/delete, repeated DELETE and status lookup before event delivery | Pending Phase 4 |
| Erasure completes only after three durable receipts and fences stale work | Privacy outage, Lifecycle restart, repeated erase RPC, concurrent token/projection write and old-event replay | Pending Phase 4 |
| Core startup and demonstrations are reproducible | Run all four services, clean-start Compose, documented demos and tests | Pending Phases 4–6 |

## Verification and environment

| Command or check | Observed result |
|---|---|
| `git status --short --branch`, `git ls-files`, `rg --files --hidden -g '!.git' -g '*.md' -g 'AGENTS.md'` | Initially clean on `main`, tracking `origin/main`. Three tracked design documents and no existing repository `AGENTS.md` or source code. |
| `go version`, `go env GOVERSION GOOS GOARCH GOTOOLCHAIN GOPROXY` | Go 1.27.3 on darwin/arm64 with automatic toolchain selection. The planned build uses 1.27.5. |
| `docker --version`, `docker compose version` | Docker CLI 27.4.0 and Compose v2.31.0-desktop.2. |
| `docker info --format '{{.ServerVersion}}'` | Daemon unreachable at the Docker Desktop Unix socket. Blocks container-backed validation until resolved. |
| `command -v make psql nats protoc sqlc goose govulncheck`, `psql --version`, `protoc --version` | Found Make, psql 15.2 and protoc 3.19.1 on PATH. No PATH entries returned for nats, sqlc, Goose or govulncheck. |
| Markdown link and whitespace checks | Local file links resolve. Changed documents pass whitespace checks. |

Phase 1 provides design documentation. Runtime build, tests, security checks, demos and benchmarks require implementation. Toolchain target versions are recorded in the [plan](IMPLEMENTATION_PLAN.md). Runtime privacy limits and restore risks are in the [threat model](privacy/THREAT_MODEL.md).
