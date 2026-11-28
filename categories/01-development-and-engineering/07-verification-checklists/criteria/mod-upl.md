---
title: "Criteria: File Uploads Module (MOD-UPL)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/file-uploads.md"
  - "../../04-engineering-standards/validation-across-lifecycle.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
---

# Criteria: File Uploads (`MOD-UPL`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-UPL.01`–`MOD-UPL.03`. Not approved agency policy until marked `status: approved`.

---

### MOD-UPL.01 - Uploads limited by type and size, content checked on the server, stored outside the web root or in private storage, never executed
- **Tag:** C:UPLOADS — Blocks arbitrary file upload RCE, SVG/HTML stored XSS, and disk exhaustion.
- **Satisfied when:** Server enforces max file size and allow-listed MIME/magic-byte signatures (not filename extension alone), generates random storage keys, and stores files in private object storage or non-executable buckets with safe `Content-Disposition`/`Content-Type` headers.
- **Evidence:** Upload validator code + negative test log rejecting spoofed-extension and oversized files.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2 & 5, "uploads"). Confidence: `HIGH`.

### MOD-UPL.02 - Pre-signed upload URLs with short expiration used for large media so files do not stream through application API servers
- **Tag:** O — Prevents large binary uploads from exhausting API server memory or request workers.
- **Satisfied when:** Large uploads request a short-lived server-authorized pre-signed URL (`S3`/`GCS`/`R2` — candidate examples) scoped to exact key, content-type, and max size, bypassing application API memory.
- **Evidence:** Pre-signed URL generator code + upload integration test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3, "Object Storage"). Confidence: `HIGH`.

### MOD-UPL.03 - Malware/antivirus scanning on untrusted user uploads where risk warrants it
- **Tag:** O — Prevents user-uploaded documents from distributing malware to internal admins or other users.
- **Satisfied when:** Uploaded files pass asynchronous malware/AV scanning (e.g., ClamAV or cloud scanner — candidate examples) in quarantine before becoming downloadable by other users.
- **Evidence:** AV-scan pipeline config + quarantine/EICAR test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & OWASP File Upload Cheat Sheet. Confidence: `MEDIUM`.
