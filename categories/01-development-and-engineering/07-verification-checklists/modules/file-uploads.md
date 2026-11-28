---
title: "Module: File Uploads (MOD-UPL)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/validation-across-lifecycle.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
---

# Module: File Uploads (`MOD-UPL`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `UPLOADS` flag is active.

## File Uploads

Verifies type/size limits, server-side content verification, safe object storage isolation, non-execution guarantees, and pre-signed upload URLs where large files bypass API servers. Prevents arbitrary code execution, disk exhaustion, and unauthorized file access.

**Source playbooks:** [`validation-across-lifecycle.md`](../../04-engineering-standards/validation-across-lifecycle.md) (Sec 2 & 5), [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 3, Object Storage).

- [ ] **C:UPLOADS** `MOD-UPL.01` Uploads limited by type and size, content checked on the server, stored outside the web root or in private storage, never executed - [criteria](../criteria/mod-upl.md#mod-upl01)
- [ ] **O** `MOD-UPL.02` Pre-signed upload URLs with short expiration used for large media so files do not stream through application API servers - [criteria](../criteria/mod-upl.md#mod-upl02)
- [ ] **O** `MOD-UPL.03` Malware/antivirus scanning on untrusted user uploads where risk warrants it - [criteria](../criteria/mod-upl.md#mod-upl03)
