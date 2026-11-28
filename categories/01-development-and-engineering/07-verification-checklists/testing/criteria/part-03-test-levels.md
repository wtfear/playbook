---
title: "Criteria: Part 3 — Test Levels (CORE-TLVL)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
---

# Criteria: Part 3 — Test Levels (`CORE-TLVL`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TLVL.01`–`CORE-TLVL.06`. Not approved agency policy until marked `status: approved`.

---

### CORE-TLVL.01 - Unit tests verify critical business, pricing, permission, and calculation logic in isolation
- **Tag:** M — Catches subtle math, tax, date, and permission-rule defects cheaply during development.
- **Why required:** Pricing, tax, currency rounding, and authorization calculations cause direct financial or security damage if broken (`testing-and-quality-engineering.md` Sec 2; `ISTQB CTFL v4.0` Ch. 2).
- **Satisfied when:** Automated unit tests cover all critical domain calculations, permission checks, and state rules with deterministic inputs and pass in CI.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISTQB CTFL v4.0 Ch. 2 Component Testing (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Which modules constitute critical business logic for the project (Development).
- **N/A when:** Purely static informational websites with zero custom business logic or calculations.
- **See also:** Connects to `CORE-TDES.01`–`02` and `CORE-TDEF.04`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TLVL.02 - Component tests verify stateful UI components or service modules with immediate collaborators
- **Tag:** O — Verifies UI component states (loading, empty, error) and module boundaries without slow browser E2E overhead.
- **Why worth doing:** Catches broken form validation UI, accessibility attributes, and service-layer edge cases in seconds.
- **Do it when:** Rich frontend SPAs/design systems or modular backend services.
- **Satisfied when:** Component test suite exercises primary interactive components/modules across happy, empty, loading, and error states in CI.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `CORE-TLVL.01` and `CORE-TLVL.05`.
- **Basis:** `GAP: repo is silent` on dedicated component-level testing; verified at ISTQB CTFL v4.0 Ch. 2. Confidence: `EXTERNAL`.

### CORE-TLVL.03 - Integration tests verify app-to-database, queue, and third-party sandbox boundaries
- **Tag:** M — Catches SQL/ORM query bugs, transaction deadlocks, and third-party API contract mismatches that unit mocks hide.
- **Why required:** Unit tests with mocked databases pass even when real SQL constraints, migrations, or external webhook parsers fail (`testing-and-quality-engineering.md` Sec 2; `ISTQB CTFL v4.0` Ch. 2).
- **Satisfied when:** Automated integration tests run against a real test database/container (and third-party sandboxes where external APIs exist), verifying CRUD, transactions, and error handling.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISTQB CTFL v4.0 Ch. 2 Integration Testing (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Local container setup vs. staging sandbox test cadence (Development).
- **N/A when:** Purely client-side static sites with zero database, queue, or external API integrations.
- **See also:** Connects to `CORE-TDAT.04` and `CORE-TDOM.01`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TLVL.04 - Contract and API schema tests verify inputs, error formats, and consumer backward compatibility
- **Tag:** C:PUBLICAPI — Prevents backend changes from silently breaking mobile apps, separate frontends, or external API partners.
- **Why required:** Without schema/contract tests, renaming a JSON field or changing an error shape breaks external consumers in production (`api-and-integration-engineering.md` Sec 2).
- **Satisfied when:** Automated contract/schema tests validate request/response payloads and error schemas (e.g., RFC 7807) against the committed OpenAPI/contract spec in CI.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/api-and-integration-engineering.md` (Sec 2).
- **Decide per project:** Contract format (OpenAPI 3.1, GraphQL schema, consumer-driven contracts) (Development).
- **N/A when:** `PUBLICAPI` flag is off and no separate external/mobile API consumers exist.
- **See also:** Connects to `CORE-TCHG.07` (backward compatibility).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2); `02-service-specialties/backend-apis-and-integrations.md`. Confidence: `REPO`.

### CORE-TLVL.05 - System and end-to-end tests verify complete critical user journeys in staging
- **Tag:** M — Proves that all integrated layers (UI, auth, backend, DB, notifications) work together on realistic user flows.
- **Why required:** Individual endpoints can pass integration tests while full user journeys fail on redirects, CORS, session cookies, or UI state (`testing-and-quality-engineering.md` Sec 2).
- **Satisfied when:** Automated E2E tests (or documented staging walkthroughs for flows not yet automated) pass on staging for every core journey (sign-up/login, primary workflow, checkout/submission).
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISTQB CTFL v4.0 Ch. 2 System Testing (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** List of critical journeys covered by automated vs. manual E2E (Development with Project Delivery).
- **N/A when:** Headless backend libraries with zero end-to-end user/system flows (verify system-level API workflows instead).
- **See also:** Connects to `CORE-TAUT.01` and `CORE-TPRD.01`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TLVL.06 - Client acceptance (UAT) on staging and operational readiness acceptance (OAT) signed off in writing before launch
- **Tag:** M — Confirms the deliverable matches client business expectations and is operationally supportable before go-live.
- **Why required:** Launching without written UAT and operational readiness checks causes post-launch scope disputes and unmaintainable production handoffs (`08-verification-and-client-acceptance.md` Sec 2; `ISTQB CTFL v4.0` Ch. 2).
- **Satisfied when:** Client completes UAT on staging against acceptance criteria, confirms copy/legal/notifications, records written sign-off, AND internal ops/delivery confirms backups, alerts, and runbooks (OAT).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** ISTQB CTFL v4.0 Ch. 2 Acceptance Testing (UAT/OAT) (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** UAT window and client sign-off approver (Project Delivery and Client).
- **N/A when:** Internal non-client prototypes with no production launch.
- **See also:** Connects to `CORE-TDEF.02` and `CORE-TROL.02`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `REPO`.
