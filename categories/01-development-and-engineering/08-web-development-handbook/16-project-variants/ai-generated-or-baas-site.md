---
title: "Variant: AI-Generated or BaaS Site"
document_type: guide
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../00-start-here/project-profile-and-flags.md"
  - "../07-implementation/16-ai-assisted-coding-rules.md"
  - "../08-database/02-schema-and-constraints.md"
  - "../09-security/02-owasp-top-10-review.md"
---

# Variant: AI-Generated or BaaS Site

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Overlay Flags:** `AIGEN` (AI builder / AI-generated codebase) and/or `BAAS` (Backend-as-a-Service such as Supabase or Firebase). Combine with any primary project variant.
- **Why This Overlay Exists:** AI builders and BaaS platforms accelerate initial scaffolding, but frequently introduce exposed anon/service keys, missing Row-Level Security (RLS), hallucinated/slopsquatted packages, and skipped auth/validation boundaries.
- **Mandatory Checks Activated:**
  - **AI-Built Site Hygiene (`WEB-AIG.01`–`WEB-AIG.06`):** Audit generated code for hardcoded secrets, missing server-side validation, broken accessibility/SEO defaults, and **anti-slopsquatting (`CORE-AID.02`)** package verification (`07-implementation/16-ai-assisted-coding-rules.md`).
  - **BaaS & Database Isolation (`WEB-DBS.16`–`17`):** Verify Row-Level Security (RLS) is enabled and tested on every user-accessible table, and ensure service-role/admin keys never ship to the browser (`08-database/02-schema-and-constraints.md`).
  - **BaaS Security Boundary (`WEB-SEC.17`):** Verify storage bucket policies, edge-function auth, and public vs. authenticated read/write rules (`09-security/02-owasp-top-10-review.md`).
