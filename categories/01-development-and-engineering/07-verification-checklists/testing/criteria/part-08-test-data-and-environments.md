---
title: "Criteria: Part 8 — Test Data and Environments (CORE-TDAT)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/data-databases-and-test-data.md"
  - "../../../04-engineering-standards/environments-configuration-and-secrets.md"
---

# Criteria: Part 8 — Test Data and Environments (`CORE-TDAT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TDAT.01`–`CORE-TDAT.05`. Not approved agency policy until marked `status: approved`.

---

### CORE-TDAT.01 - Test and demo data is synthetic or anonymised and resettable; zero real customer PII is used in dev or staging
- **Tag:** M — Prevents customer data breaches from non-production databases, developer laptops, or CI logs.
- **Why required:** Copying production dumps containing real emails, phone numbers, or payment metadata into dev/staging exposes customer PII to broader access and violates privacy commitments (`data-databases-and-test-data.md` Sec 2).
- **Satisfied when:** Committed seed/factory scripts generate synthetic or irreversibly anonymised fixtures, a reset command restores clean state between test runs, and staging/dev DB inspection confirms zero real customer PII.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** `04-engineering-standards/data-databases-and-test-data.md` (Sec 2, "Synthetic Test Data").
- **Decide per project:** Anonymisation rules if production-shaped data volume is needed for migration/load testing (Development with Legal).
- **N/A when:** Stateless static sites with zero user/customer data stores.
- **See also:** Connects to `CORE-TQLT.07` (privacy) and `CORE-TCHG.05` (migration rehearsal).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2). Confidence: `REPO`.

### CORE-TDAT.02 - Test environments isolate secrets, payment keys, and outbound messaging from live production systems
- **Tag:** M — Prevents test runs from charging real cards, emailing real customers, or mutating production data.
- **Why required:** Shared credentials or live webhook/SMTP keys in dev or staging cause accidental customer emails, real charges, and corrupted live records (`environments-configuration-and-secrets.md` Sec 2).
- **Satisfied when:** Dev/staging environment configs use dedicated non-production databases, sandbox/test payment keys, and sink/allow-listed outbound email/SMS addresses, verified by inspecting environment variable inventories before testing starts.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** `04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2).
- **Decide per project:** Outbound email/SMS sandbox sink tool or allow-listed test domain (Development).
- **N/A when:** Purely local offline libraries with zero external services or secrets.
- **See also:** Connects to `CORE-TDOM.01` (payment/messaging sandboxes).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `REPO`.

### CORE-TDAT.03 - Staging topology and configuration parity maintained against production, with environment drift checked
- **Tag:** M — Catches environment-specific failures (reverse proxy headers, TLS, worker queues, DB versions) before production cutover.
- **Why required:** Testing only on local dev machines with SQLite or disabled caches misses production-only failures in Redis, Postgres versions, or CDN headers (`rn-01-twelve-factor-modern-evolution.md`).
- **Satisfied when:** Staging runs the same runtime/DB/queue versions and config schema as production (differing only in scale and non-prod secrets), and an environment-parity check confirms zero undocumented manual staging/prod drift.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** `research/rn-01-twelve-factor-modern-evolution.md` ("Dev/Prod Parity").
- **Decide per project:** Staging scale tier vs. production cost budget (Development with Client/Finance).
- **N/A when:** Static sites with zero backend runtime or environment-specific services.
- **See also:** Connects to `CORE-TQLT.09` (portability/config parity).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2); `research/rn-01-twelve-factor-modern-evolution.md`. Confidence: `REPO`.

### CORE-TDAT.04 - Edge-case fixtures (empty states, max lengths, Unicode, invalid formats) and third-party sandbox limits documented
- **Tag:** M — Ensures tests exercise messy real-world inputs and account for third-party sandbox quirks before launch.
- **Why required:** Happy-path fixtures hide UI overflow on long names, encoding errors on Unicode, and places where payment/CRM sandboxes behave differently from live APIs (`reasoning (not sourced)`).
- **Satisfied when:** Test fixtures include empty, max-length, Unicode, and invalid-format cases, and a brief integration note documents known third-party sandbox limits (e.g., webhook delays, rate-limit differences vs. production).
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Specific third-party sandboxes and edge-case formats per domain (Development).
- **N/A when:** Zero user inputs and zero third-party integrations.
- **See also:** Connects to `CORE-TDES.01` and `CORE-TDOM.01`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2); `testing-reference.md` Sec 6.2. Confidence: `REPO`.

### CORE-TDAT.05 - Ephemeral preview environments provisioned per pull request for UI and stakeholder verification
- **Tag:** O — Lets reviewers and Project Delivery/clients inspect UI changes in isolation before merging to staging.
- **Why worth doing:** Eliminates staging branch contention across a 20-member team when multiple squads ship features in parallel.
- **Do it when:** Frontend/full-stack web apps deployed on platforms supporting automated PR preview URLs.
- **Satisfied when:** Opening a PR automatically deploys an isolated preview URL (password/auth protected) with non-production test data and tears it down on merge/close.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `CORE-TDAT.03` and `04-engineering-standards/ci-cd-and-release-engineering.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2). Confidence: `REPO`.
