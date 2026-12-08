---
title: "API and Integration Standards"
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

# API and Integration Standards

## 1. Purpose & Scope
Keep internal and external APIs predictable, well-typed, and resilient to malformed inputs.

## 2. Roles & Handoffs
Backend Developer designs and documents endpoints; Frontend Developer consumes contracts; QA tests edge cases.

## 3. When It Applies
Projects exposing or consuming REST/GraphQL/RPC APIs or webhooks.

## 4. Core Standards & Rules
- Validate all request inputs server-side using explicit schemas.
- Use accurate HTTP status codes (e.g., `400`, `401`, `403`, `404`, `422`, `500`) and consistent error shapes.
- Verify webhook signatures and reject invalid payloads with `400`/`403` (per RFC 9110).

## 5. Practical Steps
1. Agree on API contract (e.g., OpenAPI/TypeScript types) before parallel frontend/backend work.
2. Implement schema validation, auth checks, and rate limits.
3. Write integration tests for happy paths and invalid/unauthorized requests.

## 6. Verification Criteria
- [ ] API endpoints enforce server-side schema validation and return structured errors.
- [ ] API contract documentation matches implemented endpoints.

## 7. Evidence & Artifacts
- OpenAPI spec or shared schema file.
- Integration test results.

## 8. Common Pitfalls & Open Questions
- Trusting client-side validation alone.
- Breaking frontend consumers with unannounced response shape changes.
