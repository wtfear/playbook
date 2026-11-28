---
title: "Criteria: Core Error Handling and Reliability (CORE-REL)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
  - "../../04-engineering-standards/observability-and-operational-readiness.md"
---

# Criteria: Core Error Handling and Reliability (`CORE-REL`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-REL.01`–`CORE-REL.11` (Mandatory on Tier 2–3; `O` on Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-REL.01 - Friendly 404 and 500 pages; no raw errors shown
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents ugly framework tracebacks from confusing users or leaking server details.
- **Satisfied when:** Missing routes render branded `404` pages/JSON responses and unhandled server exceptions render generic `500` views with zero stack traces or internal file paths.
- **Evidence:** Staging `404`/`500` response screenshots or integration test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-REL.02 - Errors logged with enough context to diagnose, and no secrets
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Enables engineers to debug production issues without risking credential leaks in logs.
- **Satisfied when:** Unhandled errors log timestamp, route/job name, correlation ID, and sanitized error context while redacting passwords, bearer tokens, and cookies.
- **Evidence:** Error logger config + sample staging error log entry.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.

### CORE-REL.03 - Form submissions fail safely: the user sees what happened and data is not silently lost
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents users from losing long form entries or assuming a failed save succeeded.
- **Satisfied when:** Failed form submissions display a clear error banner, preserve entered non-sensitive field values, and never return HTTP `200` on backend write failure.
- **Evidence:** Staging form-failure QA check or E2E test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ux-ui-and-accessibility.md` (Sec 2). Confidence: `HIGH`.

### CORE-REL.04 - Behaviour defined for when a third-party service is down (retry, queue, degrade, or message)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents an external API outage from causing unhandled `500` crashes across core flows.
- **Satisfied when:** Each third-party integration specifies explicit failure behavior (bounded retry, async queue, cached fallback, or clear user notice) verified by mock-failure tests.
- **Evidence:** Integration failure-mode note + negative outage test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2–3). Confidence: `HIGH`.

### CORE-REL.05 - Retries use backoff and a limit; no infinite loops
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents retry storms from overwhelming struggling downstream services.
- **Satisfied when:** All HTTP and job retries enforce a maximum attempt count and exponential backoff with jitter on transient errors (`429`, `502`, `503`, `504`).
- **Evidence:** Retry policy config + unit/integration test confirming retry cap.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Backoff & Jitter"). Confidence: `HIGH`.

### CORE-REL.06 - Operations that can repeat (payments, webhooks, emails) are safe to repeat (idempotent)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Eliminates double charges, duplicate emails, and duplicate records when requests or jobs retry.
- **Satisfied when:** State-changing mutations and webhook/email jobs use idempotency keys or DB unique constraints verified by a duplicate-execution test.
- **Evidence:** Idempotency/dedup code + duplicate-submission test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Idempotency"). Confidence: `HIGH`.

### CORE-REL.07 - Background jobs have failure handling and visibility (alert or dead-letter queue)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures permanently failed background jobs are surfaced rather than silently dropped.
- **Satisfied when:** Failed async jobs route to a dead-letter queue (or failed-jobs table) after max retries and trigger an alert to the monitoring channel.
- **Evidence:** Queue DLQ/alert config + simulated job-failure test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 3, "Dead-Letter Queues"). Confidence: `HIGH`.

### CORE-REL.08 - Maintenance-mode page
- **Tag:** O — Allows clean planned maintenance windows without exposing raw proxy `502` errors.
- **Satisfied when:** An edge/app maintenance flag serves a static HTTP `503` maintenance page with `Retry-After` header during planned downtime.
- **Evidence:** Maintenance toggle/page config + staging check.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-REL.09 - Fallbacks or circuit breakers for key dependencies
- **Tag:** O — Isolates brittle third-party APIs before queued timeouts exhaust app workers.
- **Satisfied when:** High-traffic external dependencies use a circuit breaker (fail-fast after consecutive failures) or fallback cache.
- **Evidence:** Circuit-breaker wrapper config + simulated trip test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 3). Confidence: `HIGH`.

### CORE-REL.10 - Failure drill in staging (switch off a dependency and observe)
- **Tag:** O — Validates error handling, alerts, and recovery under realistic failure conditions.
- **Satisfied when:** A staging fault drill disables a dependency (DB replica, cache, or external webhook) and verifies graceful degradation and alert firing.
- **Evidence:** Dated staging failure-drill log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 5). Confidence: `HIGH`.

### CORE-REL.11 - Reduced-function behaviour when offline
- **Tag:** O — Keeps field/mobile-web workflows usable on flaky connections.
- **Satisfied when:** Offline-capable views display cached state or clear offline banners and queue/block mutations safely until connectivity returns.
- **Evidence:** Offline network-throttled browser/device QA check.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 2). Confidence: `MEDIUM`.
