---
title: "Type Checklist: Backend and APIs (BAPI)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "../modules/backend-and-apis.md"
  - "../modules/database-and-data.md"
  - "../modules/authentication-and-authorization.md"
  - "../modules/third-party-integrations.md"
  - "../testing/core-testing-checklist.md"
  - "../criteria/type-backend-and-apis.md"
  - "../../02-service-specialties/backend-apis-and-integrations.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
---

# Type Checklist: Backend and APIs (`BAPI`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags and items below are **proposals** for founder review. Not approved company policy until marked `status: approved`. The playbook owns each rule; this checklist only verifies it. If they disagree, fix the checklist.

**Background criteria:** [`criteria/type-backend-and-apis.md`](../criteria/type-backend-and-apis.md) — objective `Satisfied when` pass conditions, concrete evidence artifacts, and references for every `BAPI-*` item.

**Applies when:** The primary deliverable is a standalone backend service, microservice, headless API platform, partner integration hub, webhook/queue pipeline, or real-time streaming backend.

> [!TIP]
> **Zero duplication with `MOD-API`:** Base backend checks—server-side authorization (`MOD-API.01`), basic input validation (`MOD-API.02`), generic error sanitization (`MOD-API.03`), basic pagination (`MOD-API.04`), basic outbound timeouts (`MOD-API.05`), background offloading (`MOD-API.06`), env config (`MOD-API.07`), health checks (`MOD-API.08`), PII-safe logs (`MOD-API.09`), basic rate limits (`MOD-API.10`), and CORS (`MOD-API.11`)—live in [`../modules/backend-and-apis.md`](../modules/backend-and-apis.md) and are **not** repeated here. Items below marked `(extends MOD-API.XX)` deepen those base checks for standalone API platforms.

---

## Layered Assembly Table

| Project Area | Checklist to Assemble |
|---|---|
| Universal engineering, security, environments, release, handover | [`../core.md`](../core.md) (`CORE-*`) |
| Base backend, validation, CORS, health checks, rate limits | [`../modules/backend-and-apis.md`](../modules/backend-and-apis.md) (`MOD-API.01`–`18`) |
| Database, migrations, backups, restore drills (if `DB` active) | [`../modules/database-and-data.md`](../modules/database-and-data.md) (`MOD-DB`) |
| User auth, sessions, RBAC (if `ACCOUNTS` active) | [`../modules/authentication-and-authorization.md`](../modules/authentication-and-authorization.md) (`MOD-AUTH`) |
| Third-party APIs & client account ownership (if `INTEGRATIONS` active) | [`../modules/third-party-integrations.md`](../modules/third-party-integrations.md) (`MOD-INT`) |
| Multi-tenant isolation (if `MULTITENANT` active) | [`../modules/multi-tenancy.md`](../modules/multi-tenancy.md) (`MOD-MTN`) |
| Contract/API tests, load tests, resilience tests | [`../testing/core-testing-checklist.md`](../testing/core-testing-checklist.md) (`CORE-TLVL.04`, `CORE-TQLT.09`, `CORE-TQLT.14`) |

---

## Project Decisions (fill in per project; leave nothing assumed)

| Decision | Value for this project | Who decides |
|---|---|---|
| Consumer types (first-party web/mobile, partner B2B, public third-party developers) | | Client & Project Delivery |
| Primary API protocol(s) (REST, GraphQL, gRPC, WebSockets, SSE) | | Development with Client |
| Versioning strategy and deprecation notice window | | Client & Project Delivery |
| Peak load expectations (expected RPS, burst traffic, payload sizes) | | Client & Development |
| Authentication model (end-user JWT/session, S2S API keys, OAuth 2.1, mTLS) | | Development with Legal/Client |

**Flags (tick every one that applies)** *(registered in [Global Flag Registry](../README.md#4-flag-registry-global-non-colliding))*

- [ ] **PUBLICAPI** — Exposes an API to external or partner consumers
- [ ] **DB** — Service owns or queries a database
- [ ] **ACCOUNTS** — End-user accounts or login
- [ ] **INTEGRATIONS** — Consumes external third-party APIs or incoming webhooks
- [ ] **MULTITENANT** — Serves multiple organizations/tenants from one backend
- [ ] **PII** — Processes or stores personal data
- [ ] **AI** — Includes AI/LLM endpoints or model calls
- [ ] **GRAPHQL** — Exposes a GraphQL endpoint (`BAPI-SEC.05`)
- [ ] **GRPC** — Exposes gRPC services (`BAPI-SEC.06`)
- [ ] **QUEUES** — Uses asynchronous message queues or background workers (`BAPI-ASY.01`–`02`)
- [ ] **WEBHOOKS-OUT** — Delivers outgoing webhooks to consumer URLs (`BAPI-ASY.04`)
- [ ] **REALTIME** — Uses WebSockets or Server-Sent Events (`BAPI-RT.01`–`05`)
- [ ] **S2S-AUTH** — Authenticates service-to-service or machine callers (`BAPI-SEC.02`–`03`)

---

## 1. API Architecture & Contracts (`BAPI-CNT`)

Verifies protocol selection, machine-readable contracts, backward compatibility, RFC 8594 deprecation headers, RFC 9457 Problem Details errors, pagination bounds, and mutation idempotency.

**Source playbooks:** [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 2–3), [`backend-apis-and-integrations.md`](../../02-service-specialties/backend-apis-and-integrations.md) (Sec 2–3), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2).

- [ ] **M** `BAPI-CNT.01` Protocol choice (REST, GraphQL, gRPC, WebSockets, or SSE) documented with rationale against consumer and latency requirements `(extends MOD-API.12)` - [criteria](../criteria/type-backend-and-apis.md#bapi-cnt01)
- [ ] **M** `BAPI-CNT.02` Machine-readable API contract (OpenAPI 3.1, GraphQL SDL, or Protobuf) maintained in version control and linted in CI `(extends MOD-API.12, MOD-API.16)` - [criteria](../criteria/type-backend-and-apis.md#bapi-cnt02)
- [ ] **M** `BAPI-CNT.03` Backward-compatibility and breaking-change rules defined (additive-only changes within a major version, or explicit URI/header versioning) `(extends MOD-API.14)` - [criteria](../criteria/type-backend-and-apis.md#bapi-cnt03)
- [ ] **C:PUBLICAPI** `BAPI-CNT.04` Deprecation notice headers (`Deprecation` and `Sunset` per RFC 8594) and migration window documented and emitted before retiring endpoints or fields `(extends MOD-API.14)` - [criteria](../criteria/type-backend-and-apis.md#bapi-cnt04)
- [ ] **M** `BAPI-CNT.05` Machine-readable error responses follow RFC 9457 Problem Details (`type`, `title`, `status`, `detail`) without leaking internal stack traces `(extends MOD-API.03)` - [criteria](../criteria/type-backend-and-apis.md#bapi-cnt05)
- [ ] **M** `BAPI-CNT.06` Pagination strategy (cursor-based vs. offset) and allowed filter/sort fields enforced with strict page-size caps `(extends MOD-API.04)` - [criteria](../criteria/type-backend-and-apis.md#bapi-cnt06)
- [ ] **M** `BAPI-CNT.07` Idempotency contract (`Idempotency-Key` header or deterministic deduplication key) enforced on state-changing mutations so network retries cannot duplicate side effects - [criteria](../criteria/type-backend-and-apis.md#bapi-cnt07)

---

## 2. API Security & Abuse Protection (`BAPI-SEC`)

Verifies OWASP API Security Top 10 (2023) coverage, service-to-service credentials and rotation, payload limits, and protocol-specific hardening for GraphQL and gRPC.

**Source playbooks:** [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`backend-apis-and-integrations.md`](../../02-service-specialties/backend-apis-and-integrations.md) (Sec 2 & 4).

- [ ] **M** `BAPI-SEC.01` Reviewed against OWASP API Security Top 10 (2023) categories (BOLA, BOPLA, BFLA, mass assignment, unrestricted resource consumption, SSRF, unsafe API consumption), documenting each control or N/A reason `(extends MOD-API.01)` - [criteria](../criteria/type-backend-and-apis.md#bapi-sec01)
- [ ] **C:S2S-AUTH** `BAPI-SEC.02` Service-to-service authentication uses scoped API keys, OAuth 2.1 client credentials, or mTLS with least-privilege scopes per caller - [criteria](../criteria/type-backend-and-apis.md#bapi-sec02)
- [ ] **C:S2S-AUTH** `BAPI-SEC.03` Zero-downtime key/credential rotation supported with a dual-active overlap window and documented rotation procedure - [criteria](../criteria/type-backend-and-apis.md#bapi-sec03)
- [ ] **M** `BAPI-SEC.04` Strict request payload size limits, `Content-Type` allow-listing, and depth/field-count bounds enforced at gateway or parser level `(extends MOD-API.02)` - [criteria](../criteria/type-backend-and-apis.md#bapi-sec04)
- [ ] **C:GRAPHQL** `BAPI-SEC.05` GraphQL query depth, complexity/cost scoring, production introspection controls, and query-batching limits enforced - [criteria](../criteria/type-backend-and-apis.md#bapi-sec05)
- [ ] **C:GRPC** `BAPI-SEC.06` gRPC per-RPC deadlines propagated end-to-end and server reflection disabled or access-restricted in production - [criteria](../criteria/type-backend-and-apis.md#bapi-sec06)

---

## 3. Async Queues, Workers & Webhooks (`BAPI-ASY`)

Verifies durable asynchronous decoupling, DLQ handling, backpressure, concurrency safety, outgoing webhook signing/replay, and RFC 9110-compliant incoming webhook verification.

**Source playbooks:** [`backend-apis-and-integrations.md`](../../02-service-specialties/backend-apis-and-integrations.md) (Sec 2–4), [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 2 & 5), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2–3).

- [ ] **C:QUEUES** `BAPI-ASY.01` Durable queue/worker architecture decouples heavy/slow tasks from HTTP handlers with bounded retries (exponential backoff + jitter) and Dead-Letter Queue (DLQ) routing + depth alerts `(extends MOD-API.06)` - [criteria](../criteria/type-backend-and-apis.md#bapi-asy01)
- [ ] **C:QUEUES** `BAPI-ASY.02` Worker concurrency, prefetch/rate limits, and backpressure controls prevent downstream provider or DB exhaustion - [criteria](../criteria/type-backend-and-apis.md#bapi-asy02)
- [ ] **M** `BAPI-ASY.03` Concurrent mutation race conditions protected via atomic DB constraints, optimistic locking, or distributed locks - [criteria](../criteria/type-backend-and-apis.md#bapi-asy03)
- [ ] **C:WEBHOOKS-OUT** `BAPI-ASY.04` Outgoing webhooks signed with HMAC-SHA256 + timestamp replay window, delivered via bounded exponential backoff with jitter, and backed by a consumer-visible delivery/replay log - [criteria](../criteria/type-backend-and-apis.md#bapi-asy04)
- [ ] **C:INTEGRATIONS** `BAPI-ASY.05` Incoming webhooks verify cryptographic signature and timestamp freshness before queuing, return HTTP `400` or `403` on invalid signature (per RFC 9110 — never `401`), and deduplicate within a defined replay window `(extends MOD-API.15)` - [criteria](../criteria/type-backend-and-apis.md#bapi-asy05)

---

## 4. Real-Time & Streaming (`BAPI-RT` — gated on `C:REALTIME`)

Verifies WebSocket and Server-Sent Events (SSE) authentication lifecycle, keepalives, reconnection backoff, channel authorization, and horizontal fan-out scaling.

**Source playbooks:** [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2).

- [ ] **C:REALTIME** `BAPI-RT.01` WebSocket / SSE connections authenticate at handshake and handle token expiry/refresh without silent privilege retention - [criteria](../criteria/type-backend-and-apis.md#bapi-rt01)
- [ ] **C:REALTIME** `BAPI-RT.02` Server/client heartbeat or keepalive interval configured to detect dead connections and clear stale state - [criteria](../criteria/type-backend-and-apis.md#bapi-rt02)
- [ ] **C:REALTIME** `BAPI-RT.03` Client reconnection protocol specifies exponential backoff with jitter and `Last-Event-ID` / state catch-up - [criteria](../criteria/type-backend-and-apis.md#bapi-rt03)
- [ ] **C:REALTIME** `BAPI-RT.04` Channel, room, or stream subscriptions enforce per-user/per-tenant authorization on subscribe and broadcast `(extends MOD-API.01)` - [criteria](../criteria/type-backend-and-apis.md#bapi-rt04)
- [ ] **C:REALTIME** `BAPI-RT.05` Per-user and global connection limits plus horizontal fan-out mechanism (e.g., pub/sub broker — candidate example, not a decision) tested under multi-instance deployment - [criteria](../criteria/type-backend-and-apis.md#bapi-rt05)

---

## 5. Performance, Caching & Resilience (`BAPI-RES`)

Verifies end-to-end timeouts, circuit breakers, HTTP caching and stampede protection, database pooling/N+1 checks, peak load testing, and graceful shutdown draining.

**Source playbooks:** [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2–3), [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2–3), [`backend-apis-and-integrations.md`](../../02-service-specialties/backend-apis-and-integrations.md) (Sec 3).

- [ ] **M** `BAPI-RES.01` Explicit connect and read/request timeouts enforced on all upstream HTTP, DB, cache, and queue calls `(extends MOD-API.05)` - [criteria](../criteria/type-backend-and-apis.md#bapi-res01)
- [ ] **M** `BAPI-RES.02` Circuit breakers or graceful fallback paths (cached/degraded responses) protect critical external dependencies from cascading failure - [criteria](../criteria/type-backend-and-apis.md#bapi-res02)
- [ ] **O** `BAPI-RES.03` HTTP caching (`ETag`, `Cache-Control`, `Vary`) and server-side cache invalidation / stampede protection documented and verified `(extends MOD-API.17)` - [criteria](../criteria/type-backend-and-apis.md#bapi-res03)
- [ ] **C:DB** `BAPI-RES.04` Database connection pooling configured and N+1 query patterns checked on primary API endpoints - [criteria](../criteria/type-backend-and-apis.md#bapi-res04)
- [ ] **M** `BAPI-RES.05` Load and stress tests executed against project-agreed peak load expectations before release - [criteria](../criteria/type-backend-and-apis.md#bapi-res05)
- [ ] **M** `BAPI-RES.06` Graceful shutdown drains in-flight HTTP requests and active queue jobs before process exit `(extends MOD-API.18)` - [criteria](../criteria/type-backend-and-apis.md#bapi-res06)

---

## 6. Observability, Consumer DX & Handover (`BAPI-OPS`)

Verifies correlated JSON logging across HTTP and async jobs, RED metrics, distributed tracing, consumer DX/sandbox artifacts, CI contract tests, and operational runbooks.

**Source playbooks:** [`observability-and-operational-readiness.md`](../../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2–5), [`technical-documentation.md`](../../04-engineering-standards/technical-documentation.md) (Sec 2), [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 2 & 5).

- [ ] **M** `BAPI-OPS.01` Structured JSON logs propagate `X-Request-ID` / correlation IDs across HTTP handlers and async worker jobs with secrets/PII redacted `(extends MOD-API.09)` - [criteria](../criteria/type-backend-and-apis.md#bapi-ops01)
- [ ] **M** `BAPI-OPS.02` RED metrics (Rate, Errors, Duration) instrumented per route/operation and wired to alerting thresholds - [criteria](../criteria/type-backend-and-apis.md#bapi-ops02)
- [ ] **O** `BAPI-OPS.03` Distributed tracing spans propagate across service, database, and queue boundaries for multi-service setups - [criteria](../criteria/type-backend-and-apis.md#bapi-ops03)
- [ ] **C:PUBLICAPI** `BAPI-OPS.04` Consumer developer experience includes rendered API docs, runnable request collection (e.g., OpenAPI/Swagger, Bruno, or Postman — candidate examples, not a decision), and sandbox test credentials `(extends MOD-API.13)` - [criteria](../criteria/type-backend-and-apis.md#bapi-ops04)
- [ ] **C:PUBLICAPI** `BAPI-OPS.05` Automated contract / backward-compatibility tests run in CI before releasing API changes - [criteria](../criteria/type-backend-and-apis.md#bapi-ops05)
- [ ] **M** `BAPI-OPS.06` Operational runbook covers deploy, rollback, DLQ inspection/replay, rate-limit tuning, and API/webhook key rotation - [criteria](../criteria/type-backend-and-apis.md#bapi-ops06)

---

## Completion summary (fill in per project)

| Section | Items that apply | Done | N/A (reason noted) | Open | Notes |
|---|---|---|---|---|---|
| 1 API Architecture & Contracts | | | | | |
| 2 API Security & Abuse Protection | | | | | |
| 3 Async Queues, Workers & Webhooks | | | | | |
| 4 Real-Time & Streaming | | | | | |
| 5 Performance, Caching & Resilience | | | | | |
| 6 Observability, Consumer DX & Handover | | | | | |
| Companion Core & Modules (`MOD-API`, etc.) | | | | | |

**Proposed go-live gate:** Every `M` item and every active `C` item is `Done`, `N/A` with a one-line reason, or a documented exception accepted in writing.

## Decisions this checklist depends on (not made here)

- Default backend languages and runtimes ([`ENG-Q01`](../../open-questions.md))
- Client-owned vs. agency-managed cloud infrastructure ([`ENG-Q02`](../../open-questions.md))
- Multi-client staging DB/runtime isolation ([`ENG-Q18`](../../open-questions.md))
- Autonomous LLM agent tool guardrails, if AI endpoints exist ([`ENG-Q19`](../../open-questions.md))
- Solo-engineer continuity / vault escrow floor ([`ENG-Q20`](../../open-questions.md))
- Hard monthly AI spend ceilings, if AI endpoints exist ([`ENG-Q21`](../../open-questions.md))
- Contractor repository access lifecycle ([`ENG-Q22`](../../open-questions.md))
- Queue/worker framework and commercial API deprecation notice window ([`backend-apis-and-integrations.md`](../../02-service-specialties/backend-apis-and-integrations.md) Sec 8)

## References to verify during adoption

Named as reference points only, not adopted policy: OWASP API Security Top 10:2023, RFC 9110 (HTTP Semantics), RFC 9457 (Problem Details for HTTP APIs), RFC 8594 (The `Sunset` HTTP Response Header Field), and OpenAPI 3.1 Specification.
