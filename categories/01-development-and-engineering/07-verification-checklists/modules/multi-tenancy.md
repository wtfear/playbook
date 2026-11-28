---
title: "Module: Multi-Tenancy (MOD-MTN)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/data-databases-and-test-data.md"
  - "../../04-engineering-standards/rag-and-retrieval-systems.md"
---

# Module: Multi-Tenancy (`MOD-MTN`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `MULTITENANT` flag is active.

## Multi-Tenancy

Verifies tenant isolation across database queries, object storage, caches, vector stores, and logs, backed by automated cross-tenant negative tests. Prevents catastrophic cross-customer data leaks.

**Source playbooks:** [`data-databases-and-test-data.md`](../../04-engineering-standards/data-databases-and-test-data.md) (Sec 2 & 5), [`rag-and-retrieval-systems.md`](../../04-engineering-standards/rag-and-retrieval-systems.md) (Sec 2).

- [ ] **C:MULTITENANT** `MOD-MTN.01` Tenant isolation designed (data, files, caches, logs) - [criteria](../criteria/mod-mtn.md#mod-mtn01)
- [ ] **C:MULTITENANT** `MOD-MTN.02` Tenant separation enforced and tested (no cross-tenant reads or writes) - [criteria](../criteria/mod-mtn.md#mod-mtn02)
- [ ] **C:MULTITENANT** `MOD-MTN.03` Cross-tenant access tests - [criteria](../criteria/mod-mtn.md#mod-mtn03)
