---
title: "File Uploads"
document_type: topic
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "./README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# File Uploads

## 1. Purpose & Scope
Allow users/editors to upload files without opening XSS, RCE, SSRF, or storage-exhaustion risks.

## 2. Roles & Handoffs
Backend Developer validates uploads and signed URLs; Security Reviewer checks serving headers.

## 3. When It Applies
Any project accepting user or admin file uploads.

## 4. Core Standards & Rules
- Validate file size, extension, and actual MIME/magic bytes server-side.
- Store uploads in object storage outside web root; serve user uploads from a separate domain or with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
- Use short-lived signed URLs for private files.

## 5. Practical Steps
1. Set strict allowlist of permitted file types and max sizes.
2. Generate random storage keys; never trust user-supplied filenames in paths.

## 6. Verification Criteria
- [ ] Disallowed file types and oversized files are rejected server-side.
- [ ] Private files cannot be accessed without valid authorization.

## 7. Evidence & Artifacts
- Upload validation tests (valid, oversized, disguised executable/SVG).

## 8. Common Pitfalls & Open Questions
- Allowing SVG uploads served inline on the primary origin (stored XSS).
