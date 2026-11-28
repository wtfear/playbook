---
title: "Criteria: Backend and APIs Module (MOD-API)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/backend-and-apis.md"
  - "./type-backend-and-apis.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
---

# Criteria: Backend and APIs (`MOD-API`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-API.01`–`MOD-API.18`. Not approved agency policy until marked `status: approved`.

---

### MOD-API.01 - Every endpoint checks authorization on the server, never relying on the front end
- **Tag:** M *(when `MOD-API` is activated)* — Prevents unauthenticated or unauthorized API calls from bypassing UI-only route guards.
- **Satisfied when:** Server middleware/handlers enforce authentication and object/role authorization on every non-public endpoint, verified by negative `401`/`403` integration tests bypassing the UI.
- **Evidence:** Route guard middleware + negative `401`/`403` API test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "Broken Access Control"). Confidence: `HIGH`.

### MOD-API.02 - All input validated on the server (type, length, format, range)
- **Tag:** M *(when `MOD-API` is activated)* — Prevents malformed payloads, injection, and type-coercion bugs from reaching business logic or the DB.
- **Satisfied when:** Every endpoint parses request params, headers, and JSON bodies through an explicit server-side schema validator rejecting invalid types, lengths, or ranges with HTTP `400`/`422`.
- **Evidence:** Request schema definitions + negative `400`/`422` validation test results.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.03 - Consistent error responses with correct HTTP status codes, without leaking internals
- **Tag:** M *(when `MOD-API` is activated)* — Gives clients predictable error handling while hiding stack traces, SQL errors, and file paths.
- **Satisfied when:** Global error handler maps domain/validation/auth errors to standard `4xx`/`5xx` HTTP codes with a consistent JSON structure (see `BAPI-CNT.05` for RFC 9457 Problem Details) and zero internal stack traces in production responses.
- **Evidence:** Global error-handler middleware + negative `4xx`/`5xx` response test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.04 - Lists paginated and results limited, so one request cannot return everything
- **Tag:** M *(when `MOD-API` is activated)* — Prevents unbounded `SELECT *` queries from exhausting memory or timing out responses.
- **Satisfied when:** All collection endpoints enforce a default and maximum page size limit, rejecting or clamping oversized `limit` parameters in automated tests.
- **Evidence:** Pagination helper/schema + max-limit boundary test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2, "Pagination"). Confidence: `HIGH`.

### MOD-API.05 - Outbound calls to other services have timeouts
- **Tag:** M *(when `MOD-API` is activated)* — Prevents slow external APIs from hanging server worker threads indefinitely.
- **Satisfied when:** Every outbound HTTP/SDK client specifies explicit non-zero connect and read/request timeouts (see `BAPI-RES.01` for standalone multi-service endpoints).
- **Evidence:** HTTP client configuration + timeout fault test or config review note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Strict Network Timeouts"). Confidence: `HIGH`.

### MOD-API.06 - Slow work (emails, reports, image processing) moved to background jobs
- **Tag:** M *(when `MOD-API` is activated)* — Keeps user-facing HTTP requests responsive and avoids gateway timeouts on long tasks.
- **Satisfied when:** Heavy tasks (email/SMS dispatch, PDF/report generation, media transforms, multi-step webhooks) enqueue to an async worker/queue returning immediately rather than blocking the HTTP handler.
- **Evidence:** Async queue producer/worker code + endpoint integration test log.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.07 - Configuration comes from the environment, not hard-coded values
- **Tag:** M *(when `MOD-API` is activated)* — Keeps staging/production endpoints, ports, and secrets portable and out of source code.
- **Satisfied when:** All environment-specific URLs, feature flags, and credentials load from environment variables with `.env.example` documenting required keys and zero hardcoded secrets/URLs.
- **Evidence:** `.env.example` + config loader inspection / secret-scan pass.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.08 - Health-check endpoint or equivalent for monitoring
- **Tag:** M *(when `MOD-API` is activated)* — Enables load balancers, container orchestrators, and uptime monitors to detect unhealthy instances.
- **Satisfied when:** Service exposes `/health` (or `/healthz` + `/readyz`) verifying process liveness and critical dependency readiness without leaking sensitive config details.
- **Evidence:** Health-check route code + `curl`/probe `200 OK` output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2, "Probes"). Confidence: `HIGH`.

### MOD-API.09 - Logs include request context and never include passwords, tokens, or full personal data
- **Tag:** M *(when `MOD-API` is activated)* — Supports incident debugging while preventing credential or PII leakage into log aggregators.
- **Satisfied when:** Request logs record method, route, status, latency, and `request_id` (see `BAPI-OPS.01`), while redacting `Authorization` headers, cookies, passwords, tokens, and raw PII fields.
- **Evidence:** Logger redaction config + sample staging log excerpt.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.10 - Rate limits on sensitive or expensive endpoints (login, forms, search, APIs)
- **Tag:** M *(when `MOD-API` is activated)* — Shields DB connections, third-party quotas, and auth endpoints from brute-force or scraping bursts.
- **Satisfied when:** Auth, public form, search, and expensive API endpoints enforce rate-limiting middleware returning HTTP `429` when thresholds are exceeded.
- **Evidence:** Rate-limit config + `429` burst test output.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.11 - CORS configured to the minimum needed
- **Tag:** M *(when `MOD-API` is activated)* — Prevents arbitrary third-party websites from making credentialed cross-origin requests to the API.
- **Satisfied when:** CORS middleware restricts `Access-Control-Allow-Origin` to explicit allow-listed frontend origins (never `*` alongside `Allow-Credentials: true`) and allowed methods/headers.
- **Evidence:** CORS config + negative cross-origin header check.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.12 - API style and contract designed before building
- **Tag:** C:PUBLICAPI — Prevents frontend/mobile/partner rework caused by ad-hoc changing endpoint shapes.
- **Satisfied when:** Endpoints, auth mechanism, and request/response schemas are agreed and documented before implementation begins (see `BAPI-CNT.01`–`02` for standalone APIs).
- **Evidence:** Reviewed API design doc or OpenAPI/SDL draft in repo.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.13 - API documented: endpoints, inputs, outputs, errors, authentication
- **Tag:** C:PUBLICAPI — Enables internal, mobile, or external consumers to integrate without reading backend source code.
- **Satisfied when:** API documentation covers auth headers, endpoints, request/response schemas, and error formats (see `BAPI-OPS.04` for consumer sandbox/collections).
- **Evidence:** Published API docs or rendered OpenAPI spec link.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.14 - Versioning approach decided so changes do not break consumers
- **Tag:** C:PUBLICAPI — Protects existing mobile apps and partner clients when API fields or behaviors evolve.
- **Satisfied when:** API uses explicit URI/header versioning or backward-compatible additive rules documented in the repo (see `BAPI-CNT.03`–`04`).
- **Evidence:** Versioning policy note + route prefix/header config.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.15 - Incoming webhooks verified (signature check) and safe to receive twice
- **Tag:** C:INTEGRATIONS — Blocks spoofed webhook calls and prevents duplicate processing on provider retries.
- **Satisfied when:** Webhook receiver verifies cryptographic HMAC signature + timestamp freshness before processing, rejects invalid signatures with HTTP `400` or `403` (per RFC 9110 — never `401`), and deduplicates re-delivered event IDs (`BAPI-ASY.05`).
- **Evidence:** Webhook handler code + automated tests for invalid signature (`400`/`403`) and duplicate delivery.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2 & 5, RFC 9110). Confidence: `HIGH`.

### MOD-API.16 - OpenAPI description kept in the repository
- **Tag:** O — Keeps machine-readable API contracts versioned alongside the code.
- **Satisfied when:** An `openapi.yaml`/`openapi.json` (3.1) file is committed in the repository and updated in PRs that change routes.
- **Evidence:** Versioned OpenAPI file in repo.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.17 - Caching strategy for expensive reads
- **Tag:** O — Reduces database load and latency on read-heavy endpoints.
- **Satisfied when:** Expensive read endpoints document cache keys, TTLs, and invalidation triggers (and `Cache-Control: private`/`no-store` for user-specific responses).
- **Evidence:** Cache config/headers + invalidation note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `HIGH`.

### MOD-API.18 - Graceful shutdown and zero-downtime restarts
- **Tag:** O — Prevents dropped in-flight HTTP requests during deploys or autoscaling.
- **Satisfied when:** Server handles `SIGTERM` by draining active requests before closing DB/cache connections and exiting.
- **Evidence:** `SIGTERM` shutdown hook + deploy/restart check.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2) & `BAPI-RES.06`. Confidence: `HIGH`.
