---
title: "Module: Backend and APIs (MOD-API)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../02-service-specialties/backend-apis-and-integrations.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
---

# Module: Backend and APIs (`MOD-API`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `BACKEND` or `PUBLICAPI` flag is active.

> [!IMPORTANT]
> **Conditional Module Activation:** The `M` tags below apply **only when this module is activated** (the project has custom server-side backend endpoints or a public/partner API). Never assemble this module on pure static or brochure sites.

## Backend and APIs

Verifies server-side authorization, input validation, error handling, pagination, timeouts, background job offloading, and public API contracts. Prevents broken access control, unbounded queries, synchronous timeouts, and breaking API changes.

**Source playbooks:** [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 2–3), [`backend-apis-and-integrations.md`](../../02-service-specialties/backend-apis-and-integrations.md) (Sec 2–3), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2), [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2).

- [ ] **M** `MOD-API.01` Every endpoint checks authorization on the server, never relying on the front end
- [ ] **M** `MOD-API.02` All input validated on the server (type, length, format, range)
- [ ] **M** `MOD-API.03` Consistent error responses with correct HTTP status codes, without leaking internals
- [ ] **M** `MOD-API.04` Lists paginated and results limited, so one request cannot return everything
- [ ] **M** `MOD-API.05` Outbound calls to other services have timeouts
- [ ] **M** `MOD-API.06` Slow work (emails, reports, image processing) moved to background jobs
- [ ] **M** `MOD-API.07` Configuration comes from the environment, not hard-coded values
- [ ] **M** `MOD-API.08` Health-check endpoint or equivalent for monitoring
- [ ] **M** `MOD-API.09` Logs include request context and never include passwords, tokens, or full personal data
- [ ] **M** `MOD-API.10` Rate limits on sensitive or expensive endpoints (login, forms, search, APIs)
- [ ] **M** `MOD-API.11` CORS configured to the minimum needed
- [ ] **C:PUBLICAPI** `MOD-API.12` API style and contract designed before building
- [ ] **C:PUBLICAPI** `MOD-API.13` API documented: endpoints, inputs, outputs, errors, authentication
- [ ] **C:PUBLICAPI** `MOD-API.14` Versioning approach decided so changes do not break consumers
- [ ] **C:INTEGRATIONS** `MOD-API.15` Incoming webhooks verified (signature check) and safe to receive twice
- [ ] **O** `MOD-API.16` OpenAPI description kept in the repository
- [ ] **O** `MOD-API.17` Caching strategy for expensive reads
- [ ] **O** `MOD-API.18` Graceful shutdown and zero-downtime restarts
