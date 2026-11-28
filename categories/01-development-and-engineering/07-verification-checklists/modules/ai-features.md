---
title: "Module: AI Features (MOD-AI)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../02-service-specialties/ai-applications-and-agents.md"
  - "../../04-engineering-standards/llmops-and-model-governance.md"
  - "../../04-engineering-standards/rag-and-retrieval-systems.md"
  - "../../04-engineering-standards/performance-and-capacity.md"
---

# Module: AI Features (`MOD-AI`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `AI` flag is active.

## AI Features

Verifies provider data-retention terms, server-side API keys and spend caps, prompt-injection defenses, least-privilege tool permissions with human approval gates, output sanitization, PII minimization, fallbacks, evals, AI disclosure, RAG tenant isolation, and model version pinning. Prevents data leakage, runaway API bills, and unsafe autonomous actions.

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–5), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2–5), [`rag-and-retrieval-systems.md`](../../04-engineering-standards/rag-and-retrieval-systems.md) (Sec 2–5), [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2).

- [ ] **C:AI** `MOD-AI.01` Provider terms reviewed: data retention, training on our data, data location (Legal decides acceptability) - [criteria](../criteria/mod-ai.md#mod-ai01)
- [ ] **C:AI** `MOD-AI.02` API keys held server-side only; usage limits and cost caps set - [criteria](../criteria/mod-ai.md#mod-ai02)
- [ ] **C:AI** `MOD-AI.03` User input and retrieved documents treated as untrusted (prompt injection considered) - [criteria](../criteria/mod-ai.md#mod-ai03)
- [ ] **C:AI** `MOD-AI.04` Model or agent given only the permissions and tools it needs; sensitive actions need human approval - [criteria](../criteria/mod-ai.md#mod-ai04)
- [ ] **C:AI** `MOD-AI.05` Model output never trusted for security decisions, and escaped or sanitised before display - [criteria](../criteria/mod-ai.md#mod-ai05)
- [ ] **C:AI** `MOD-AI.06` Personal and client data minimised in prompts; sensitive prompts not logged unless needed and agreed - [criteria](../criteria/mod-ai.md#mod-ai06)
- [ ] **C:AI** `MOD-AI.07` Behaviour defined for when the model is wrong, slow, or unavailable (fallback, message, human handoff) - [criteria](../criteria/mod-ai.md#mod-ai07)
- [ ] **C:AI** `MOD-AI.08` Quality tested on a representative set of real questions before launch - [criteria](../criteria/mod-ai.md#mod-ai08)
- [ ] **C:AI** `MOD-AI.09` Users told clearly when they are talking to an AI, and its limits are visible where it matters - [criteria](../criteria/mod-ai.md#mod-ai09)
- [ ] **C:AI** `MOD-AI.10` Where answers come from stored documents: each client's or tenant's data isolated and tested, with a data-refresh process - [criteria](../criteria/mod-ai.md#mod-ai10)
- [ ] **C:AI** `MOD-AI.11` Model version pinned and deprecation dates tracked - [criteria](../criteria/mod-ai.md#mod-ai11)
- [ ] **O** `MOD-AI.12` Automated evaluation set re-run on every prompt or model change - [criteria](../criteria/mod-ai.md#mod-ai12)
- [ ] **O** `MOD-AI.13` Content moderation or abuse filters - [criteria](../criteria/mod-ai.md#mod-ai13)
- [ ] **O** `MOD-AI.14` Cost and latency dashboard - [criteria](../criteria/mod-ai.md#mod-ai14)
- [ ] **O** `MOD-AI.15` Fallback to a second provider - [criteria](../criteria/mod-ai.md#mod-ai15)
