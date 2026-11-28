---
title: "Criteria: Backend and APIs (BAPI)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../types/backend-and-apis.md"
  - "../modules/backend-and-apis.md"
  - "../../02-service-specialties/backend-apis-and-integrations.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
---

# Criteria: Backend and APIs (`BAPI`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for all 35 items in [`../types/backend-and-apis.md`](../types/backend-and-apis.md). Not approved agency policy until marked `status: approved`.

---

## Section 1: API Architecture & Contracts (`BAPI-CNT`)

### BAPI-CNT.01 - Protocol choice (REST, GraphQL, gRPC, WebSockets, or SSE) documented with rationale against consumer and latency requirements
- **Tag:** M — Prevents adopting GraphQL, gRPC, or streaming complexity where standard REST meets consumer and latency needs.
- **Satisfied when:** An architecture decision note in the repo names the chosen API protocol(s), maps them to consumer types and latency constraints from the Project Decisions table, and records why alternatives were not selected.
- **Evidence:** Architecture Decision Record (`ADR`) or `ARCHITECTURE.md` protocol section.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Sec 2). Confidence: `REPO`.

### BAPI-CNT.02 - Machine-readable API contract (OpenAPI 3.1, GraphQL SDL, or Protobuf) maintained in version control and linted in CI
- **Tag:** M — Keeps API schemas synchronized with implementation and catches syntax or style regressions on every PR.
- **Satisfied when:** A versioned schema file (`openapi.yaml`, `*.graphql`, or `*.proto`) exists in the repository and a CI step runs a schema linter/validator (e.g., Spectral, `graphql-inspector`, or `buf lint` — candidate examples) returning exit code `0` on merge.
- **Evidence:** Schema file in repo + passing CI lint job log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2 & 5, OpenAPI 3.1). Confidence: `REPO`.

### BAPI-CNT.03 - Backward-compatibility and breaking-change rules defined (additive-only changes within a major version, or explicit URI/header versioning)
- **Tag:** M — Prevents silent payload or endpoint changes from breaking active mobile apps, frontend builds, or partner integrations.
- **Satisfied when:** Repo documentation specifies the active versioning mechanism (URI path `/api/v{N}/` or version header) and enumerates breaking vs. non-breaking changes, enforced during PR review.
- **Evidence:** API versioning policy note in repo + router/versioning config.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 2). Confidence: `REPO`.

### BAPI-CNT.04 - Deprecation notice headers (`Deprecation` and `Sunset` per RFC 8594) and migration window documented and emitted before retiring endpoints or fields
- **Tag:** C:PUBLICAPI — Gives external API consumers machine-readable advance warning before an endpoint or version is retired.
- **Satisfied when:** Deprecated routes emit `Deprecation` and `Sunset` HTTP headers matching the project-agreed migration window, verified by an automated integration test asserting header presence and format.
- **Evidence:** Integration test output + API changelog/deprecation notice doc.
- **Basis:** RFC 8594 (`https://www.rfc-editor.org/rfc/rfc8594`, IETF, accessed 2026-11-28 — reference, not policy). Confidence: `EXTERNAL`.

### BAPI-CNT.05 - Machine-readable error responses follow RFC 9457 Problem Details (`type`, `title`, `status`, `detail`) without leaking internal stack traces
- **Tag:** M — Standardizes error parsing across all consumers while preventing stack-trace or SQL-error disclosure.
- **Satisfied when:** Integration tests on `4xx` and `5xx` error paths assert `Content-Type: application/problem+json` (or JSON body containing `type`, `title`, `status`, `detail`) and zero stack traces, file paths, or DB error strings in response bodies.
- **Evidence:** Error-handler middleware + negative integration test results.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2, citing RFC 7807, obsoleted by RFC 9457). Confidence: `REPO`.

### BAPI-CNT.06 - Pagination strategy (cursor-based vs. offset) and allowed filter/sort fields enforced with strict page-size caps
- **Tag:** M — Blocks unbounded list queries, memory spikes, and arbitrary-column sort injection.
- **Satisfied when:** List endpoints reject `limit`/`page_size` values above the configured maximum cap, validate `sort`/`filter` keys against an explicit allow-list, and return deterministic pagination metadata (`next_cursor` or `total`/`page`), verified by integration tests.
- **Evidence:** List-endpoint schema/validator + boundary integration test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2, "Pagination"). Confidence: `REPO`.

### BAPI-CNT.07 - Idempotency contract (`Idempotency-Key` header or deterministic deduplication key) enforced on state-changing mutations so network retries cannot duplicate side effects
- **Tag:** M — Prevents duplicate orders, charges, or records when clients or gateways retry timed-out mutation requests.
- **Satisfied when:** State-mutating endpoints require or honor `Idempotency-Key` (or deterministic key), returning the stored result without re-executing side effects on duplicate calls, verified by a double-submit integration test.
- **Evidence:** Idempotency middleware/unique constraint + duplicate-request test pass log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3) & `reliability-and-resilience.md` (Sec 2). Confidence: `REPO`.

---

## Section 2: API Security & Abuse Protection (`BAPI-SEC`)

### BAPI-SEC.01 - Reviewed against OWASP API Security Top 10 (2023) categories (BOLA, BOPLA, BFLA, mass assignment, unrestricted resource consumption, SSRF, unsafe API consumption), documenting each control or N/A reason
- **Tag:** M — Ensures API-specific attack vectors beyond web-page XSS/CSRF are explicitly mitigated before launch.
- **Satisfied when:** A brief 10-line security review note in the PR or docs lists all 10 OWASP API Security Top 10 (2023) categories and records the implemented control (including object-level ownership checks for BOLA and field allow-listing for BOPLA/mass assignment) or N/A reason.
- **Evidence:** Completed OWASP API Top 10:2023 review table + object-level authorization tests.
- **Basis:** OWASP API Security Top 10:2023 (`https://owasp.org/API-Security/editions/2023/en/0x11-t10/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy). Confidence: `EXTERNAL`.

### BAPI-SEC.02 - Service-to-service authentication uses scoped API keys, OAuth 2.1 client credentials, or mTLS with least-privilege scopes per caller
- **Tag:** C:S2S-AUTH — Prevents shared master secrets from granting every internal or partner caller unrestricted admin access.
- **Satisfied when:** Every machine caller authenticates with a distinct scoped credential (or mTLS client certificate) and unauthorized scope/endpoint calls return HTTP `403`, verified by negative auth tests.
- **Evidence:** Auth middleware scope checks + negative `403` integration test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### BAPI-SEC.03 - Zero-downtime key/credential rotation supported with a dual-active overlap window and documented rotation procedure
- **Tag:** C:S2S-AUTH — Allows compromised or scheduled key rotation without dropping live partner or service traffic.
- **Satisfied when:** Verification logic accepts both the current and next active secret/key simultaneously during rotation, and the runbook documents issue, overlap, and revoke steps, tested in staging.
- **Evidence:** Key-verification code supporting multiple active keys + staging rotation test/runbook section.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `REPO`.

### BAPI-SEC.04 - Strict request payload size limits, `Content-Type` allow-listing, and depth/field-count bounds enforced at gateway or parser level
- **Tag:** M — Blocks memory exhaustion and parser DoS from oversized JSON bodies or unexpected media types.
- **Satisfied when:** Requests exceeding the configured max body size return HTTP `413`, unsupported `Content-Type` headers return HTTP `415`, and deeply nested JSON beyond parser bounds is rejected cleanly in tests.
- **Evidence:** Server/gateway body-limit config + `413`/`415` negative test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `REPO`.

### BAPI-SEC.05 - GraphQL query depth, complexity/cost scoring, production introspection controls, and query-batching limits enforced
- **Tag:** C:GRAPHQL — Stops single GraphQL requests from triggering exponential nested resolvers or schema enumeration.
- **Satisfied when:** GraphQL server middleware enforces max query depth, max complexity/cost score, batch-array cap, and disabled/authenticated introspection in production, verified by rejecting an over-depth or over-batch test query.
- **Evidence:** GraphQL validation plugin config + rejected-query integration test log.
- **Basis:** OWASP GraphQL Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html`, OWASP, accessed 2026-11-28 — reference, not policy). Confidence: `EXTERNAL`.

### BAPI-SEC.06 - gRPC per-RPC deadlines propagated end-to-end and server reflection disabled or access-restricted in production
- **Tag:** C:GRPC — Prevents hung RPC calls from exhausting server threads and blocks unauthenticated service discovery.
- **Satisfied when:** Client/gateway stubs attach explicit deadlines propagated via gRPC context to downstream calls, and production server startup config disables `grpc.reflection` (or restricts it to authenticated internal networks).
- **Evidence:** gRPC server/client interceptor config + deadline-cancellation test output.
- **Basis:** gRPC Deadlines & Production Hardening (`https://grpc.io/docs/guides/deadlines/`, gRPC, accessed 2026-11-28 — reference, not policy). Confidence: `EXTERNAL`.

---

## Section 3: Async Queues, Workers & Webhooks (`BAPI-ASY`)

### BAPI-ASY.01 - Durable queue/worker architecture decouples heavy/slow tasks from HTTP handlers with bounded retries (exponential backoff + jitter) and Dead-Letter Queue (DLQ) routing + depth alerts
- **Tag:** C:QUEUES — Prevents HTTP request timeouts and ensures failed jobs are isolated for inspection rather than blocking queues or vanishing silently.
- **Satisfied when:** Heavy tasks enqueue to a persistent broker returning HTTP `202` (or async ack), worker config defines max retry attempts with exponential backoff + jitter, permanently failed jobs move to a DLQ, and an alert fires when DLQ depth exceeds `0` (or configured threshold).
- **Evidence:** Queue/worker retry+DLQ config + fault-test log showing job routed to DLQ.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2–3) & `backend-apis-and-integrations.md` (Sec 2–3). Confidence: `REPO`.

### BAPI-ASY.02 - Worker concurrency, prefetch/rate limits, and backpressure controls prevent downstream provider or DB exhaustion
- **Tag:** C:QUEUES — Stops burst queue drains from saturating database connection pools or triggering third-party `429` bans.
- **Satisfied when:** Worker pools enforce explicit concurrency and per-second/per-minute rate caps aligned with downstream DB pool and vendor limits, documented in queue configuration.
- **Evidence:** Worker concurrency/rate-limiter config + queue burst test output.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 4, "Queue Backup Cascades"). Confidence: `REPO`.

### BAPI-ASY.03 - Concurrent mutation race conditions protected via atomic DB constraints, optimistic locking, or distributed locks
- **Tag:** M — Prevents double-spending, oversold inventory, or lost updates when parallel requests/workers modify the same record.
- **Satisfied when:** Contended state transitions use database `UNIQUE` constraints, `SELECT ... FOR UPDATE` / version-column optimistic locking, or TTL-bounded distributed locks, verified by a parallel-request concurrency test.
- **Evidence:** Migration/locking code + concurrency test log showing zero duplicate/corrupted state.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2). Confidence: `REPO`.

### BAPI-ASY.04 - Outgoing webhooks signed with HMAC-SHA256 + timestamp replay window, delivered via bounded exponential backoff with jitter, and backed by a consumer-visible delivery/replay log
- **Tag:** C:WEBHOOKS-OUT — Lets receiving partners verify authenticity, reject replayed deliveries, and recover missed events after downtime.
- **Satisfied when:** Outgoing webhook payloads include a timestamped HMAC-SHA256 signature header, failed deliveries retry with bounded exponential backoff + jitter, and consumers can inspect recent delivery status codes and trigger replay for failed events.
- **Evidence:** Webhook dispatcher signing/retry code + delivery log / replay endpoint test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2–3). Confidence: `REPO`.

### BAPI-ASY.05 - Incoming webhooks verify cryptographic signature and timestamp freshness before queuing, return HTTP `400` or `403` on invalid signature (per RFC 9110 — never `401`), and deduplicate within a defined replay window
- **Tag:** C:INTEGRATIONS — Blocks spoofed webhook payloads, avoids triggering `WWW-Authenticate` retry confusion from HTTP `401`, and neutralizes replay attacks.
- **Satisfied when:** Webhook receiver validates HMAC signature + timestamp freshness using constant-time comparison before enqueueing, returns HTTP `400` or `403` (never `401`) on invalid/stale signatures, and ignores duplicate event IDs, verified by automated tests.
- **Evidence:** Webhook receiver test log covering valid, invalid-sig (`400`/`403`), stale-timestamp, and duplicate-event cases.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2 & 5, RFC 9110). Confidence: `REPO`.

---

## Section 4: Real-Time & Streaming (`BAPI-RT`)

### BAPI-RT.01 - WebSocket / SSE connections authenticate at handshake and handle token expiry/refresh without silent privilege retention
- **Tag:** C:REALTIME — Prevents revoked users or expired tokens from keeping long-lived streaming connections open indefinitely.
- **Satisfied when:** Handshake rejects unauthenticated requests before upgrading, and active connections either re-validate tokens periodically / on refresh event or close cleanly when session/token expiry or revocation occurs.
- **Evidence:** Handshake auth middleware + revoked/expired-token disconnect test.
- **Basis:** OWASP WebSockets Security Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#websockets`, OWASP, accessed 2026-11-28 — reference, not policy). Confidence: `EXTERNAL`.

### BAPI-RT.02 - Server/client heartbeat or keepalive interval configured to detect dead connections and clear stale state
- **Tag:** C:REALTIME — Reclaims memory/socket descriptors from half-open mobile or proxy connections.
- **Satisfied when:** Server sends periodic `ping`/keepalive frames on a configured interval and terminates connections failing to respond within the timeout window, freeing associated room/session state.
- **Evidence:** Keepalive/heartbeat config + timeout disconnect test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2). Confidence: `REPO`.

### BAPI-RT.03 - Client reconnection protocol specifies exponential backoff with jitter and `Last-Event-ID` / state catch-up
- **Tag:** C:REALTIME — Prevents thundering-herd reconnect storms after server deploys or network blips while avoiding missed events.
- **Satisfied when:** Client/SDK reconnect logic applies exponential backoff with jitter and sends `Last-Event-ID` (or cursor/sequence token) on reconnect so missed messages are replayed or resynced.
- **Evidence:** Reconnect specification/client helper + disconnect-and-catchup integration test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Backoff & Jitter"). Confidence: `REPO`.

### BAPI-RT.04 - Channel, room, or stream subscriptions enforce per-user/per-tenant authorization on subscribe and broadcast
- **Tag:** C:REALTIME — Prevents IDOR/cross-tenant data leaks where an authenticated user subscribes to another user's or tenant's channel ID.
- **Satisfied when:** Subscription handlers verify user/tenant ownership against the target channel ID before joining, and negative tests confirm subscribing to an unauthorized channel fails.
- **Evidence:** Channel-authorization handler + cross-user/cross-tenant negative test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### BAPI-RT.05 - Per-user and global connection limits plus horizontal fan-out mechanism (e.g., pub/sub broker — candidate example, not a decision) tested under multi-instance deployment
- **Tag:** C:REALTIME — Ensures messages reach clients connected to different backend instances and caps socket exhaustion per user.
- **Satisfied when:** Connection caps reject excess sockets per user/IP, and a multi-instance test confirms an event published on instance A is delivered to a client connected to instance B.
- **Evidence:** Connection-limit config + multi-instance pub/sub fan-out test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `REPO`.

---

## Section 5: Performance, Caching & Resilience (`BAPI-RES`)

### BAPI-RES.01 - Explicit connect and read/request timeouts enforced on all upstream HTTP, DB, cache, and queue calls
- **Tag:** M — Prevents hung downstream dependencies from exhausting worker threads or connection pools.
- **Satisfied when:** All HTTP clients, DB drivers, Redis/cache clients, and queue producers specify non-zero connect and read/operation timeouts in code/config, verified by configuration inspection or timeout fault test.
- **Evidence:** Client initialization config + timeout fault-injection test pass log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Strict Network Timeouts"). Confidence: `REPO`.

### BAPI-RES.02 - Circuit breakers or graceful fallback paths (cached/degraded responses) protect critical external dependencies from cascading failure
- **Tag:** M — Stops a failing third-party API from taking down the entire backend via queued timeouts.
- **Satisfied when:** Critical external calls wrap failures in a circuit breaker (fail-fast after threshold during cooldown) or explicit degraded fallback, verified by a fault test simulating downstream failure.
- **Evidence:** Circuit-breaker/fallback wrapper + simulated outage test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 3, "Circuit Breakers" & "Graceful Degradation"). Confidence: `REPO`.

### BAPI-RES.03 - HTTP caching (`ETag`, `Cache-Control`, `Vary`) and server-side cache invalidation / stampede protection documented and verified
- **Tag:** O — Reduces origin load and latency on read-heavy endpoints without serving stale private data across users or tenants.
- **Satisfied when:** Cached endpoints emit explicit `Cache-Control` / `Vary` / `ETag` headers (`private` or `no-store` for user-specific responses), and server-side caches document TTL + invalidation/coalescing rules.
- **Evidence:** Cache middleware/headers + response-header test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `REPO`.

### BAPI-RES.04 - Database connection pooling configured and N+1 query patterns checked on primary API endpoints
- **Tag:** C:DB — Prevents database connection exhaustion under serverless/container scaling and eliminates per-row query loops.
- **Satisfied when:** DB connections route through a configured pool (`PgBouncer` or driver pool with bounded `max_connections`) and primary list/detail endpoints execute bounded query counts (`O(1)` queries per page, not `O(N)`), verified by query-count logging or profiling.
- **Evidence:** Pool config + query-count / EXPLAIN check on top endpoints.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 3) & `performance-and-capacity.md` (Sec 2). Confidence: `REPO`.

### BAPI-RES.05 - Load and stress tests executed against project-agreed peak load expectations before release
- **Tag:** M — Validates throughput, error rate, and pool behavior at agreed peak traffic before real users arrive.
- **Satisfied when:** A load test script targets the peak RPS/concurrency recorded in the Project Decisions table on staging, and results confirm zero unhandled errors, acceptable latency, and clean resource recovery after burst.
- **Evidence:** Load test script + summary report attached to release gate.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 5) & `testing/core-testing-checklist.md` (`CORE-TQLT.09`). Confidence: `REPO`.

### BAPI-RES.06 - Graceful shutdown drains in-flight HTTP requests and active queue jobs before process exit
- **Tag:** M — Prevents dropped client requests and half-processed background jobs during rolling deploys or autoscaling scale-in.
- **Satisfied when:** Process `SIGTERM` handler stops accepting new HTTP/queue work, waits up to the configured grace timeout for in-flight requests/jobs to finish, and closes DB/broker pools cleanly before exiting.
- **Evidence:** `SIGTERM` shutdown hook + deploy/kill test showing zero dropped in-flight requests.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2) & `MOD-API.18`. Confidence: `REPO`.

---

## Section 6: Observability, Consumer DX & Handover (`BAPI-OPS`)

### BAPI-OPS.01 - Structured JSON logs propagate `X-Request-ID` / correlation IDs across HTTP handlers and async worker jobs with secrets/PII redacted
- **Tag:** M — Enables end-to-end debugging of a failed user request through asynchronous background workers without exposing credentials or PII.
- **Satisfied when:** Log records are emitted as structured JSON containing `request_id`/`correlation_id` across both HTTP and worker logs, with authorization headers, tokens, and configured PII fields redacted, verified in staging logs.
- **Evidence:** Logger formatter/redaction config + sample HTTP-to-worker correlated log excerpt.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `REPO`.

### BAPI-OPS.02 - RED metrics (Rate, Errors, Duration) instrumented per route/operation and wired to alerting thresholds
- **Tag:** M — Surfaces route-level latency spikes and `5xx` surges before clients report outages.
- **Satisfied when:** Telemetry collects request rate, error rate (`4xx`/`5xx`), and duration histograms (`p50`/`p95`/`p99`) per normalized route template, and alerts notify on error-rate or latency threshold breaches.
- **Evidence:** Metrics instrumentation/dashboard + alert rule configuration.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2, "RED / USE"). Confidence: `REPO`.

### BAPI-OPS.03 - Distributed tracing spans propagate across service, database, and queue boundaries for multi-service setups
- **Tag:** O — Pinpoints which downstream service, SQL query, or queue hop caused a latency spike.
- **Satisfied when:** Trace context (`traceparent` / W3C Trace Context) propagates across HTTP, DB, and queue calls, rendering a unified multi-hop trace in the observability backend.
- **Evidence:** OpenTelemetry/tracer config + screenshot or trace ID from staging.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `REPO`.

### BAPI-OPS.04 - Consumer developer experience includes rendered API docs, runnable request collection (e.g., OpenAPI/Swagger, Bruno, or Postman — candidate examples, not a decision), and sandbox test credentials
- **Tag:** C:PUBLICAPI — Cuts partner onboarding friction and reduces support tickets during external integration.
- **Satisfied when:** External/partner consumers receive rendered interactive docs from the repo's OpenAPI/SDL spec, an exportable request collection, and isolated sandbox credentials documented in onboarding notes.
- **Evidence:** Published doc URL/artifact + runnable collection file + sandbox test verification.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 7) & `api-and-integration-engineering.md` (Sec 8). Confidence: `REPO`.

### BAPI-OPS.05 - Automated contract / backward-compatibility tests run in CI before releasing API changes
- **Tag:** C:PUBLICAPI — Catches accidental schema drift or breaking response changes before deployment.
- **Satisfied when:** CI executes automated contract tests (schema validation against OpenAPI/SDL/Proto or consumer-driven contract suite) on every PR modifying API routes/schemas and blocks merge on breaking diffs.
- **Evidence:** CI workflow config + passing contract-test run output.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 5) & `testing/core-testing-checklist.md` (`CORE-TLVL.04`). Confidence: `REPO`.

### BAPI-OPS.06 - Operational runbook covers deploy, rollback, DLQ inspection/replay, rate-limit tuning, and API/webhook key rotation
- **Tag:** M — Ensures any on-call engineer on the 20-member team can operate, recover, and rotate credentials safely without tribal knowledge.
- **Satisfied when:** `RUNBOOK.md` (or ops doc) includes copy-pasteable commands/procedures for deploy, rollback, DLQ replay, rate-limit adjustment, and key rotation, verified during pre-handover review.
- **Evidence:** `RUNBOOK.md` sections reviewed by a peer engineer not on the primary build.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2) & `03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `REPO`.
