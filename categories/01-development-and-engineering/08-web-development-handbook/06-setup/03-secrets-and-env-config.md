---
title: "Secrets and Env Config"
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

# Secrets and Env Config

## 1. Purpose & Scope
Prevent credential leaks and runtime crashes caused by missing environment variables.

## 2. Roles & Handoffs
Tech Lead sets secret store and `.env.example`; Developers validate env vars at startup.

## 3. When It Applies
All projects.

## 4. Core Standards & Rules
- Never commit real secrets to git, client-side bundles, or logs.
- Validate required environment variables on app startup (fail fast).
- Store shared team secrets in the agency password/secret manager, never in Slack/email.

## 5. Practical Steps
1. Create `.env.example` with dummy values and comments.
2. Add startup env schema validation and CI secret scanning.

## 6. Verification Criteria
- [ ] `.env.example` is complete and secret scanning is active.

## 7. Evidence & Artifacts
- `.env.example` file and CI secret scan configuration.

## 8. Common Pitfalls & Open Questions
- Exposing server-only API keys via `NEXT_PUBLIC_` / `VITE_` client prefixes.
