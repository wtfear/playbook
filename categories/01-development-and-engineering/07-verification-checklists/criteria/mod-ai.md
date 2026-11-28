---
title: "Criteria: AI Features Module (MOD-AI)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/ai-features.md"
  - "./type-ai-applications-and-agents.md"
  - "../../02-service-specialties/ai-applications-and-agents.md"
  - "../../04-engineering-standards/llmops-and-model-governance.md"
  - "../../04-engineering-standards/rag-and-retrieval-systems.md"
---

# Criteria: AI Features (`MOD-AI`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-AI.01`–`MOD-AI.15` (for AI add-on features in non-AI apps; full AI-native apps use `type-ai-applications-and-agents.md`). Not approved agency policy until marked `status: approved`.

---

### MOD-AI.01 - Provider terms reviewed: data retention, training on our data, data location (Legal decides acceptability)
- **Tag:** C:AI — Prevents sending client or customer data to model APIs whose terms permit model training or unapproved cross-border retention.
- **Satisfied when:** Provider API terms/DPA (zero-data-retention / no-training tier and processing region) are documented and approved in writing by Legal before production data is sent.
- **Evidence:** Written Legal/client approval record + provider tier confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2) & `open-questions.md` (Sec 3.4). Confidence: `HIGH`.

### MOD-AI.02 - API keys held server-side only; usage limits and cost caps set
- **Tag:** C:AI — Prevents client-side key theft and uncapped API billing (`ENG-Q21`).
- **Satisfied when:** Model provider keys exist strictly in server-side env/secrets (never bundled in frontend/mobile builds), and hard monthly spend caps + alerts are configured on the provider dashboard.
- **Evidence:** Secret-scan pass + provider billing spend-cap screenshot/record.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q21`) & `performance-and-capacity.md` (Sec 2). Confidence: `HIGH`.

### MOD-AI.03 - User input and retrieved documents treated as untrusted (prompt injection considered)
- **Tag:** C:AI — Addresses `OWASP LLM01` by separating system instructions from user/retrieved text.
- **Satisfied when:** System instructions delimit user/retrieved content as untrusted data and security/business-rule checks never rely solely on model instruction-following.
- **Evidence:** Prompt template inspection + adversarial injection test result.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2) & `research/rn-01-owasp-llm-top-10.md` (`LLM01`). Confidence: `HIGH`.

### MOD-AI.04 - Model or agent given only the permissions and tools it needs; sensitive actions need human approval
- **Tag:** C:AI — Contains `OWASP LLM06` excessive-agency risk when AI features trigger actions.
- **Satisfied when:** Model-callable functions use least-privilege scoped credentials, and destructive, financial, or external-communication actions require explicit human confirmation in UI/workflow.
- **Evidence:** Tool permission list + integration test confirming sensitive actions pause for approval.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q19`) & `research/rn-01-owasp-llm-top-10.md` (`LLM06`). Confidence: `HIGH`.

### MOD-AI.05 - Model output never trusted for security decisions, and escaped or sanitised before display
- **Tag:** C:AI — Prevents XSS (`OWASP LLM05`) and authorization bypasses from raw model output.
- **Satisfied when:** UI escapes/sanitizes all model-generated text/markdown (blocking inline scripts and `javascript:` URLs), and zero access-control decisions depend on unvalidated LLM text.
- **Evidence:** Sanitizer config + XSS/output-escaping unit test pass.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & `research/rn-01-owasp-llm-top-10.md` (`LLM05`). Confidence: `HIGH`.

### MOD-AI.06 - Personal and client data minimised in prompts; sensitive prompts not logged unless needed and agreed
- **Tag:** C:AI — Reduces PII exposure to third-party model providers and log stores (`OWASP LLM02`).
- **Satisfied when:** Prompt builders strip unnecessary PII/secrets before API calls, and prompt/response logging redacts sensitive fields per client/Legal retention rules.
- **Evidence:** Prompt-payload builder inspection + log-redaction verification.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-AI.07 - Behaviour defined for when the model is wrong, slow, or unavailable (fallback, message, human handoff)
- **Tag:** C:AI — Prevents AI provider outages or timeouts from breaking core product workflows.
- **Satisfied when:** Model calls enforce explicit timeouts and return a defined fallback (non-AI path, cached default, or human escalation message) on provider error or timeout.
- **Evidence:** Timeout/fallback wrapper code + simulated-outage test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2–3). Confidence: `HIGH`.

### MOD-AI.08 - Quality tested on a representative set of real questions before launch
- **Tag:** C:AI — Catches hallucinations, formatting failures, and edge-case regressions before users see them.
- **Satisfied when:** A representative test set of real domain prompts/edge cases is evaluated against client-agreed expectations prior to release.
- **Evidence:** Evaluation dataset + pre-release eval run summary.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2, "Evaluation & Release Gates"). Confidence: `HIGH`.

### MOD-AI.09 - Users told clearly when they are talking to an AI, and its limits are visible where it matters
- **Tag:** C:AI — Prevents users from mistaking probabilistic AI outputs for authoritative human or legal/medical advice.
- **Satisfied when:** UI clearly labels AI-generated content/chat as AI and displays scope/accuracy disclaimers where high-stakes decisions occur.
- **Evidence:** UI screenshot showing AI disclosure label/notice.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/ai-applications-and-agents.md` (Sec 2 & 7). Confidence: `HIGH`.

### MOD-AI.10 - Where answers come from stored documents: each client's or tenant's data isolated and tested, with a data-refresh process
- **Tag:** C:AI — Prevents cross-tenant RAG context leaks (`OWASP LLM08`) and stale document answers.
- **Satisfied when:** Vector/document retrieval filters strictly by authenticated `tenant_id`/ACL on every query, negative tests confirm zero cross-tenant chunks return, and document update/delete syncs to the index.
- **Evidence:** Cross-tenant negative retrieval test log + index sync/refresh doc.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2, "Tenant Isolation"). Confidence: `HIGH`.

### MOD-AI.11 - Model version pinned and deprecation dates tracked
- **Tag:** C:AI — Prevents silent behavior or schema breakage from floating/unpinned provider model aliases.
- **Satisfied when:** Production config pins explicit dated/versioned model IDs (not unpinned `latest` aliases) and provider deprecation dates are recorded in `RUNBOOK.md` or calendar.
- **Evidence:** Model config file + deprecation tracking note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2). Confidence: `HIGH`.

### MOD-AI.12 - Automated evaluation set re-run on every prompt or model change
- **Tag:** O — Catches regressions automatically whenever prompts or model versions are updated.
- **Satisfied when:** CI or a documented pre-merge script executes the evaluation suite on PRs modifying prompts/models and archives results.
- **Evidence:** CI eval workflow run link.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2). Confidence: `HIGH`.

### MOD-AI.13 - Content moderation or abuse filters
- **Tag:** O — Blocks toxic, abusive, or out-of-policy inputs/outputs on public-facing AI features.
- **Satisfied when:** Moderation/guardrail filter screens user inputs and/or model outputs against defined abuse categories with tested refusal responses.
- **Evidence:** Moderation filter config + blocked-prompt test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2). Confidence: `MEDIUM`.

### MOD-AI.14 - Cost and latency dashboard
- **Tag:** O — Tracks token spend, cache hit rate, and model latency trends over time.
- **Satisfied when:** Observability dashboard plots token usage, estimated spend, and p50/p95 latency per AI feature.
- **Evidence:** Dashboard screenshot or query config.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.

### MOD-AI.15 - Fallback to a second provider
- **Tag:** O — Maintains AI availability during primary model-provider outages.
- **Satisfied when:** Model gateway routes to a tested secondary provider/model when the primary provider returns sustained `5xx`/timeouts.
- **Evidence:** Gateway fallback config + simulated primary-failure test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 3). Confidence: `MEDIUM`.
