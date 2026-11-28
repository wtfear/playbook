---
title: "Criteria: Third-Party Integrations Module (MOD-INT)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/third-party-integrations.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
---

# Criteria: Third-Party Integrations (`MOD-INT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-INT.01`–`MOD-INT.12`. Not approved agency policy until marked `status: approved`.

---

### MOD-INT.01 - Each service listed with purpose, account owner (client or agency), cost, and plan limits
- **Tag:** C:INTEGRATIONS — Prevents account stranding on agency credit cards and surfaces plan quotas before launch.
- **Satisfied when:** An integration inventory table in repo docs lists every external service, purpose, confirmed client billing/account owner (`api-and-integration-engineering.md` Sec 2), pricing tier, and rate/quota limits.
- **Evidence:** Integration inventory table + client account-ownership confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2, "Client vs. Agency Account Ownership" & Sec 7 Sales/Finance handoff). Confidence: `HIGH`.

### MOD-INT.02 - API keys stored as secrets, with the narrowest permissions the provider allows
- **Tag:** C:INTEGRATIONS — Limits blast radius if a single integration key is leaked or rotated.
- **Satisfied when:** Third-party API keys are stored solely in secret managers/env vars (never committed to Git) and scoped to the minimum required vendor permissions/endpoints.
- **Evidence:** Secret-scan pass + vendor key scope screenshot/record.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `HIGH`.

### MOD-INT.03 - Tested in the provider's sandbox before production keys are used
- **Tag:** C:INTEGRATIONS — Catches webhook payload mismatches and auth quirks without affecting live client data or billing.
- **Satisfied when:** Integration flows pass end-to-end against the vendor's sandbox/test environment prior to provisioning production keys.
- **Evidence:** Sandbox integration test log attached to PR/release.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `HIGH`.

### MOD-INT.04 - Rate limits and quotas handled
- **Tag:** C:INTEGRATIONS — Prevents HTTP `429` storms or sudden service cutoffs under traffic spikes.
- **Satisfied when:** Outbound integration clients respect `Retry-After` / HTTP `429` with bounded exponential backoff + jitter and queue/rate throttling where vendor quotas apply.
- **Evidence:** Retry/backoff client config + `429` handling test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Backoff & Jitter"). Confidence: `HIGH`.

### MOD-INT.05 - Failure behaviour defined and tested
- **Tag:** C:INTEGRATIONS — Ensures third-party outages degrade gracefully instead of crashing user requests or losing state.
- **Satisfied when:** Outbound calls define explicit timeouts (`MOD-API.05`), retry/DLQ or fallback behavior, and negative tests simulate vendor `5xx`/timeout failures.
- **Evidence:** Fault-injection/mock-failure test log + fallback note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2–3). Confidence: `HIGH`.

### MOD-INT.06 - Terms of service and data-processing effects checked (Legal decides acceptability)
- **Tag:** C:INTEGRATIONS — Prevents breaching client NDAs, DPA terms, or vendor API Terms of Service.
- **Satisfied when:** Vendor ToS/DPA links and intended data/use-case are shared with Legal (Category 12) and written Legal/client approval is recorded before production integration.
- **Evidence:** Written Legal/client approval record for vendor ToS/DPA.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 7, Legal handoff). Confidence: `HIGH`.

### MOD-INT.07 - Where personal data is sent, the provider's data location and retention understood
- **Tag:** C:INTEGRATIONS — Enables GDPR/DPDP cross-border transfer compliance (`Legal decides rules; Engineering documents data flows`).
- **Satisfied when:** Integration inventory records what PII fields are sent to each vendor, the vendor's processing region, and retention/deletion behavior for Legal review.
- **Evidence:** PII data-flow entry in integration inventory + Legal sign-off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & `open-questions.md` (Sec 3.2). Confidence: `HIGH`.

### MOD-INT.08 - Exit path known: how to replace the provider or export from it
- **Tag:** C:INTEGRATIONS — Prevents vendor lock-in from stranding client data or workflows if pricing or ToS changes.
- **Satisfied when:** Architecture/handover notes document how data can be exported from the vendor and which integration boundary would change if swapping providers.
- **Evidence:** Vendor export/replacement note in `ARCHITECTURE.md` or `RUNBOOK.md`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4). Confidence: `HIGH`.

### MOD-INT.09 - Renewal dates and billing owner recorded
- **Tag:** C:INTEGRATIONS — Prevents silent card expiry or surprise vendor renewals from taking down production integrations.
- **Satisfied when:** Client billing owner and subscription renewal/expiry dates for paid third-party APIs are recorded in the handover register (`Project Delivery` / `Finance` handoff).
- **Evidence:** Handover vendor billing & renewal table.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2) & `api-and-integration-engineering.md` (Sec 7). Confidence: `HIGH`.

### MOD-INT.10 - Third-party outages and quota alerts monitored
- **Tag:** C:INTEGRATIONS — Alerts the team when a vendor outage or quota exhaustion degrades the app.
- **Satisfied when:** Integration error/timeout alerts and vendor quota/billing threshold alerts are configured to notify the project monitoring channel.
- **Evidence:** Alert rule config / vendor quota alert screenshot.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.

### MOD-INT.11 - Wrapper layer around each provider so replacing one stays contained
- **Tag:** O — Isolates vendor SDKs and payload shapes from core domain logic.
- **Satisfied when:** Vendor API calls sit behind a dedicated adapter/client module so business logic never imports vendor-specific types directly.
- **Evidence:** Adapter/wrapper module path in repo.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Sec 2). Confidence: `HIGH`.

### MOD-INT.12 - Monitoring of integration error rates
- **Tag:** O — Distinguishes third-party vendor failures from internal application bugs.
- **Satisfied when:** Telemetry tracks outbound request count, latency, and `4xx`/`5xx`/timeout error rate tagged by provider name.
- **Evidence:** Provider error-rate dashboard or metric query.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.
