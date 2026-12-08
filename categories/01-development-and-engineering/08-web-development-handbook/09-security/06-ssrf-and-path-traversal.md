---
title: "SSRF and Path Traversal"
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

# SSRF and Path Traversal

## 1. Purpose & Scope
Stop attackers from using server-side fetchers or file handlers to reach cloud metadata or local files.

## 2. Roles & Handoffs
Backend Developer validates URLs and file paths; Security Reviewer audits fetch/upload handlers.

## 3. When It Applies
Apps fetching user-supplied URLs (webhooks, link previews, PDF generators) or reading files by name.

## 4. Core Standards & Rules
- Allowlist schemes (`https` only) and block private/loopback/link-local IP ranges (e.g., `169.254.169.254`) on server-side fetches.
- Never join unsanitized user filenames directly into filesystem paths; resolve and verify base directory containment.

## 5. Practical Steps
1. Identify all endpoints accepting URLs or file paths.
2. Add strict allowlists and path canonicalization checks.

## 6. Verification Criteria
- [ ] Server-side URL fetchers reject private/internal IPs and non-HTTP(S) schemes.

## 7. Evidence & Artifacts
- Unit/integration tests for SSRF and path-traversal payloads.

## 8. Common Pitfalls & Open Questions
- Checking hostname string before DNS resolution instead of validating resolved IP.
