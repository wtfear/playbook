---
title: "Criteria: Multi-Tenancy Module (MOD-MTN)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/multi-tenancy.md"
  - "../../04-engineering-standards/data-databases-and-test-data.md"
  - "../../04-engineering-standards/rag-and-retrieval-systems.md"
---

# Criteria: Multi-Tenancy (`MOD-MTN`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-MTN.01`–`MOD-MTN.03`. Not approved agency policy until marked `status: approved`.

---

### MOD-MTN.01 - Tenant isolation designed (data, files, caches, logs)
- **Tag:** C:MULTITENANT — Prevents cross-tenant leaks through shared Redis keys, S3 prefixes, vector indexes, or log streams.
- **Satisfied when:** Architecture doc specifies how tenant boundaries are enforced across every shared layer: DB (`tenant_id` scoping / RLS / separate schema or DB), object storage prefixes, cache key prefixes, search/vector filters, and structured logs.
- **Evidence:** `ARCHITECTURE.md` tenant-isolation design section.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2 & 5) & `rag-and-retrieval-systems.md` (Sec 2). Confidence: `HIGH`.

### MOD-MTN.02 - Tenant separation enforced and tested (no cross-tenant reads or writes)
- **Tag:** C:MULTITENANT — Ensures `tenant_id` is derived strictly from authenticated server session/token, never trusted from client request params.
- **Satisfied when:** Server middleware injects `tenant_id` from authenticated context into all DB/storage/cache queries (ignoring client-supplied tenant IDs where unauthorized), verified by code review and integration tests.
- **Evidence:** Tenant-scoping middleware/RLS policy + integration test pass.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2, "Isolation"). Confidence: `HIGH`.

### MOD-MTN.03 - Cross-tenant access tests
- **Tag:** C:MULTITENANT — Proves empirically in CI that Tenant A cannot read, mutate, or list Tenant B's records or files.
- **Satisfied when:** Automated negative test suite creates Tenant A and Tenant B fixtures and asserts HTTP `403`/`404` (and zero leaked rows/files/cache hits) on cross-tenant read, write, search, and file-access attempts.
- **Evidence:** Cross-tenant negative test suite output in CI (`CORE-TDOM.02`).
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/testing/criteria/part-06-domain-modules.md` (`CORE-TDOM.02`). Confidence: `HIGH`.
