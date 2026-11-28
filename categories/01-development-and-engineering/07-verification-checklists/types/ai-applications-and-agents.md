---
title: "Type Checklist: AI Applications and Agents (AIA)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "../modules/ai-features.md"
  - "../../02-service-specialties/ai-applications-and-agents.md"
  - "../../04-engineering-standards/llmops-and-model-governance.md"
  - "../../04-engineering-standards/rag-and-retrieval-systems.md"
  - "../../../../research/rn-01-owasp-llm-top-10.md"
  - "../../../../research/rn-01-nist-ai-rmf-governance.md"
---

# Type Checklist: AI Applications and Agents (`AIA`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** The primary deliverable is an AI-native application, RAG knowledge assistant, or autonomous/semi-autonomous agent system. Assemble alongside [`../core.md`](../core.md) and [`../modules/ai-features.md`](../modules/ai-features.md) (`MOD-AI`), plus any applicable modules (`MOD-API`, `MOD-DB`, `MOD-AUTH`, `MOD-INT`, `MOD-MTN`, `MOD-UPL`).

> [!TIP]
> **No duplication with `MOD-AI`:** General AI controls—provider terms (`MOD-AI.01`), server-side keys and spend caps (`MOD-AI.02`), general prompt-injection defenses (`MOD-AI.03`), least-privilege tool scoping (`MOD-AI.04`), output sanitization (`MOD-AI.05`), PII minimization (`MOD-AI.06`), fallbacks (`MOD-AI.07`), AI disclosure (`MOD-AI.09`), RAG tenant isolation (`MOD-AI.10`), and model pinning (`MOD-AI.11`)—live in [`../modules/ai-features.md`](../modules/ai-features.md) and are **not** repeated here. This checklist covers AI-specialty architecture, RAG pipeline, and agent-execution controls.

### Type Profile Flags
- [ ] **RAG** - system retrieves external or private documents into model context (`AIA-ARC.04`, `AIA-RAG.*`, plus `MOD-AI.10`)
- [ ] **AGENT** - model invokes tools, executes multi-step loops, or triggers external side effects (`AIA-AGT.01`–`03`, plus `MOD-AI.04`)

---

## 1. AI Architecture, Build-vs-Buy and Human-in-the-Loop (`AIA-ARC`)

Verifies that the simplest effective AI pattern is chosen before building complex pipelines, structured outputs are schema-validated, human approval gates work in the UI/workflow, and vector infrastructure decisions are documented.

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–4), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`open-questions.md`](../../open-questions.md) (`ENG-Q16`).

- [ ] **M** `AIA-ARC.01` Prompting vs. RAG vs. fine-tuning decision documented with rationale against task requirements - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc01)
- [ ] **M** `AIA-ARC.02` Structured output schema validated programmatically before downstream business logic consumes model responses - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc02)
- [ ] **M** `AIA-ARC.03` Human-in-the-loop (HITL) approval mechanism defined and tested for destructive, financial, or external-facing actions - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc03)
- [ ] **C:RAG** `AIA-ARC.04` Vector database and indexing architecture selected and documented (see `ENG-Q16`; candidate examples: pgvector, Qdrant, Pinecone — not a decision) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc04)
- [ ] **O** `AIA-ARC.05` Tiered model routing (smaller/faster model vs. frontier model) evaluated for cost and latency - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc05)

---

## 2. Retrieval-Augmented Generation (`AIA-RAG`)

Verifies chunking, metadata, embedding-version pinning, citation provenance, and retrieval evaluation so RAG systems return grounded, traceable answers.

**Source playbooks:** [`rag-and-retrieval-systems.md`](../../04-engineering-standards/rag-and-retrieval-systems.md) (Sec 2), [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–3).

- [ ] **C:RAG** `AIA-RAG.01` Document chunking strategy, chunk size/overlap, and metadata schema documented and tested - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag01)
- [ ] **C:RAG** `AIA-RAG.02` Embedding model name and version pinned alongside a documented re-indexing procedure for model upgrades - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag02)
- [ ] **C:RAG** `AIA-RAG.03` Source citations or document provenance returned in responses and verifiable against retrieved chunks - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag03)
- [ ] **C:RAG** `AIA-RAG.04` Retrieval quality evaluated (context relevance, faithfulness, and answer relevance) on representative queries - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag04)
- [ ] **O** `AIA-RAG.05` Hybrid search (lexical + semantic) or reranking evaluated where pure vector search misses exact identifiers - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag05)

---

## 3. Agents, Tool Execution and Safety Evaluations (`AIA-AGT`)

Verifies bounded execution loops, sandboxed tool execution, action audit logs, and repeatable evaluation/adversarial test gates.

**Source playbooks:** [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–4), [`rn-01-owasp-llm-top-10.md`](../../../../research/rn-01-owasp-llm-top-10.md) (`LLM01`, `LLM06`, `LLM10`).

- [ ] **C:AGENT** `AIA-AGT.01` Maximum step count, recursion limit, and per-run execution timeout enforced on agent loops - [criteria](../criteria/type-ai-applications-and-agents.md#aia-agt01)
- [ ] **C:AGENT** `AIA-AGT.02` Tool inputs and outputs schema-validated and executed in isolated environments with scoped credentials - [criteria](../criteria/type-ai-applications-and-agents.md#aia-agt02)
- [ ] **C:AGENT** `AIA-AGT.03` Action audit log records every tool invocation, arguments, result status, and triggering user or session - [criteria](../criteria/type-ai-applications-and-agents.md#aia-agt03)
- [ ] **M** `AIA-AGT.04` Golden evaluation dataset and adversarial prompt-injection test cases run before release - [criteria](../criteria/type-ai-applications-and-agents.md#aia-agt04)
- [ ] **O** `AIA-AGT.05` Tracing and observability spans capture prompt versions, retrieved context IDs, token counts, and tool-call latency - [criteria](../criteria/type-ai-applications-and-agents.md#aia-agt05)
