---
title: "AI Features"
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

# AI Features

## 1. Purpose & Scope
Ship client-facing LLM/AI features safely, predictably, and within cost boundaries.

## 2. Roles & Handoffs
Backend/AI Developer implements guardrails and evals; Tech Lead sets rate/cost caps; Client approves UX/disclosures.

## 3. When It Applies
Projects embedding LLM chat, search, summarization, or agentic workflows.

## 4. Core Standards & Rules
- Treat all user input and retrieved documents as untrusted; never grant LLMs direct unvalidated DB/admin execution.
- Enforce per-user/org rate limits and token/spend caps.
- Validate structured outputs and disclose AI-generated content clearly to users.

## 5. Practical Steps
1. Define golden test/eval cases and fallback behavior when the model API fails.
2. Verify prompt-injection resistance, PII redaction, and spend alerts before launch.

## 6. Verification Criteria
- [ ] Rate limits and spend caps configured on AI endpoints.
- [ ] Eval suite and fallback error states verified in staging.

## 7. Evidence & Artifacts
- Eval test results and AI gateway/rate-limit config.

## 8. Common Pitfalls & Open Questions
- Shipping an unauthenticated AI endpoint that drains the client’s API budget overnight.

## Verification Checkbook (`WEB-AIF` — 8 items)

- [ ] **C:AI** `WEB-AIF.01` Provider terms, data use, and location reviewed (Legal decides). *Verify:* Legal note.
- [ ] **C:AI** `WEB-AIF.02` Keys server-side only; cost and rate caps set. *Verify:* settings.
- [ ] **C:AI** `WEB-AIF.03` User and retrieved content treated as untrusted; tools limited to least privilege. *Verify:* injection test.
- [ ] **C:AI** `WEB-AIF.04` Output escaped before display and never trusted for security decisions. *Verify:* code review.
- [ ] **C:AI** `WEB-AIF.05` Behaviour defined when the model is wrong, slow, or unavailable. *Verify:* fault test.
- [ ] **C:AI** `WEB-AIF.06` Quality measured on real questions; users told it is an AI. *Verify:* results and screen.
- [ ] **C:AI** `WEB-AIF.07` Each tenant's data isolated in prompts, retrieval, and caches. *Verify:* cross-tenant test (C:MULTITENANT).
- [ ] **C:AI** `WEB-AIF.08` Remaining checks completed in `ai-agents-development-checklist.md`. Reference the agency OS `ai-applications-and-agents.md` checklist (`wtfear/playbook`, `02-service-specialties/ai-applications-and-agents.md`) for full agent/RAG evaluation gates. *Verify:* evaluation suite and `ai-applications-and-agents.md` gate review recorded.
