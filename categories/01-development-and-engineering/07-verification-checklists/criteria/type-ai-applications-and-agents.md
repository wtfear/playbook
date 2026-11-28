---
title: "Criteria: AI Applications and Agents (AIA)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../types/ai-applications-and-agents.md"
  - "../modules/ai-features.md"
  - "../../02-service-specialties/ai-applications-and-agents.md"
  - "../../04-engineering-standards/llmops-and-model-governance.md"
  - "../../04-engineering-standards/rag-and-retrieval-systems.md"
  - "../../../../research/rn-01-owasp-llm-top-10.md"
  - "../../../../research/rn-01-nist-ai-rmf-governance.md"
---

# Criteria: AI Applications and Agents (`AIA`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed background criteria for `AIA-ARC.01`–`05`, `AIA-RAG.01`–`05`, and `AIA-AGT.01`–`05`. Not approved agency policy until marked `status: approved`.

---

### AIA-ARC.01 - Prompting vs. RAG vs. fine-tuning decision documented with rationale against task requirements
- **Tag:** M — Prevents expensive over-engineering (such as premature fine-tuning) when simpler prompting or RAG meets accuracy needs.
- **Why required:** Teams often default to complex RAG or custom fine-tuning before testing structured prompting, driving up cost, latency, and maintenance burden without improving output quality.
- **Satisfied when:** An architecture decision note (or design doc section) records the chosen pattern (prompting, RAG, or fine-tuning), explains why simpler alternatives were ruled out against data freshness/accuracy/latency needs, and is reviewed before implementation.
- **Reference values:** `02-service-specialties/ai-applications-and-agents.md` (Sec 2–3); `04-engineering-standards/llmops-and-model-governance.md` (Sec 2).
- **Decide per project:** Chosen AI architecture pattern based on client knowledge volatility, domain vocabulary, and latency/budget constraints (Development with client).
- **N/A when:** Never N/A for AI-native application deliverables.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/ai-applications-and-agents.md` (Sec 2–3). Confidence: `REPO`.

### AIA-ARC.02 - Structured output schema validated programmatically before downstream business logic consumes model responses
- **Tag:** M — Prevents malformed or hallucinated JSON/fields from crashing parsers or corrupting database state.
- **Why required:** Language models are probabilistic and can emit invalid JSON, missing keys, or unexpected types even when instructed to follow a format; passing raw model text straight to business logic causes runtime failures or silent data corruption.
- **Satisfied when:** Every structured model response is parsed and validated against an explicit schema (e.g., JSON Schema / Pydantic / Zod — candidate examples, not a decision) with a deterministic retry or fallback path on validation failure, verified by unit/integration tests with malformed-output fixtures.
- **Reference values:** `04-engineering-standards/llmops-and-model-governance.md` (Sec 2, "Structured Outputs & Guardrails").
- **Decide per project:** Retry count and fallback behavior when schema validation fails (Development).
- **N/A when:** Purely free-form conversational chat with zero downstream structured parsing or tool-call arguments.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2). Confidence: `REPO`.

### AIA-ARC.03 - Human-in-the-loop (HITL) approval mechanism defined and tested for destructive, financial, or external-facing actions
- **Tag:** M — Blocks unreviewed autonomous actions from deleting data, transferring funds, or sending external communications on behalf of users.
- **Why required:** Prompt injection or model reasoning errors (`OWASP LLM06: Excessive Agency`) can trigger irreversible side effects if high-impact actions execute without explicit human confirmation.
- **Satisfied when:** High-impact actions (delete, payment, external email/API mutation) pause execution until an authenticated user confirms the exact action parameters in the UI/workflow, and integration tests verify the action does not execute when approval is rejected or timed out.
- **Reference values:** OWASP Top 10 for LLM Applications 2025 (`LLM06: Excessive Agency`) (`https://genai.owasp.org/llmrisk/llm062025-excessive-agency/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Exact list of actions classified as requiring HITL approval vs. auto-execution (Development with client/Project Delivery).
- **N/A when:** Read-only AI systems with zero write, delete, financial, or external-communication capabilities.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2); `research/rn-01-owasp-llm-top-10.md` (`LLM06`). Confidence: `REPO`.

### AIA-ARC.04 - Vector database and indexing architecture selected and documented (see `ENG-Q16`; candidate examples: pgvector, Qdrant, Pinecone — not a decision)
- **Tag:** C:RAG — Ensures vector storage choice aligns with tenant isolation, scale, and operational ownership constraints.
- **Why required:** Choosing a vector store without checking metadata-filtering support, tenant isolation (`MOD-AI.10`), backup/restore behavior, or client hosting constraints forces painful migrations later.
- **Satisfied when:** The selected vector store and index configuration (distance metric, metadata filter fields, hosting/backup model) are documented in the architecture decision record, explicitly noting alignment with `MOD-AI.10` tenant isolation and `ENG-Q16`.
- **Reference values:** `open-questions.md` (`ENG-Q16`); `04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2).
- **Decide per project:** Vector database engine and managed vs. self-hosted deployment per client infrastructure and scale (Development with client).
- **N/A when:** `RAG` flag is off (no vector embeddings stored or queried).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2); `categories/01-development-and-engineering/open-questions.md` (`ENG-Q16`). Confidence: `REPO`.

### AIA-ARC.05 - Tiered model routing (smaller/faster model vs. frontier model) evaluated for cost and latency
- **Tag:** O — Reduces token spend and response latency by routing simple classification/extraction tasks to smaller models.
- **Why required:** Sending every classification, summarization, and routing call to a frontier reasoning model inflates API bills and adds unnecessary user-facing latency.
- **Satisfied when:** A routing note or benchmark compares a smaller/faster model against the frontier model on representative tasks and documents where tiered routing is used (or why a single model was kept).
- **N/A when:** Low-volume internal tools or single-step workflows where token cost and latency are already within agreed bounds.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2). Confidence: `REPO`.

### AIA-RAG.01 - Document chunking strategy, chunk size/overlap, and metadata schema documented and tested
- **Tag:** C:RAG — Prevents context fragmentation and ensures filters (tenant, date, source, permissions) work at retrieval time.
- **Why required:** Arbitrary fixed-character splitting cuts tables, headings, and clauses mid-thought, degrading retrieval accuracy, while missing metadata prevents permission filtering and source attribution.
- **Satisfied when:** The ingestion pipeline config specifies chunking method, token/character size, overlap, and required metadata fields (including tenant/ACL identifiers where applicable), and sample-document ingestion tests verify non-empty chunks with populated metadata.
- **Reference values:** `04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2, "Ingestion & Chunking").
- **Decide per project:** Chunking unit (structural/markdown-aware vs. fixed token window), chunk size, and metadata fields per document corpus (Development).
- **N/A when:** `RAG` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2). Confidence: `REPO`.

### AIA-RAG.02 - Embedding model name and version pinned alongside a documented re-indexing procedure for model upgrades
- **Tag:** C:RAG — Prevents silent vector-space mismatches when an embedding model changes between ingestion and query time.
- **Why required:** Querying a vector index built with one embedding model using vectors from a different model or version produces meaningless similarity scores and silent retrieval failure (`OWASP LLM08: Vector and Embedding Weaknesses`).
- **Satisfied when:** The exact embedding model identifier and dimension count are pinned in configuration, ingestion/query paths read the same pinned constant, and a runbook section documents the blue/green or batch re-indexing steps required to change embedding models.
- **Reference values:** OWASP Top 10 for LLM Applications 2025 (`LLM08: Vector and Embedding Weaknesses`) (`https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Embedding model choice and whether zero-downtime dual-index cutover is needed during upgrades (Development).
- **N/A when:** `RAG` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2); `research/rn-01-owasp-llm-top-10.md` (`LLM08`). Confidence: `REPO`.

### AIA-RAG.03 - Source citations or document provenance returned in responses and verifiable against retrieved chunks
- **Tag:** C:RAG — Allows users to verify AI claims against primary source documents and spot hallucinations quickly.
- **Why required:** Uncited RAG answers force users to blindly trust generated text, making factual errors and out-of-date source claims invisible.
- **Satisfied when:** Responses include source identifiers (document title, URL/ID, or chunk reference) mapped to the actual retrieved chunks for that turn, and tests confirm cited IDs exist in the retrieved context rather than being fabricated by the model.
- **Reference values:** `04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2); NIST AI RMF (`MEASURE` / `MAP` transparency) (`research/rn-01-nist-ai-rmf-governance.md`).
- **Decide per project:** Citation UI format (inline links, footnote list, or expandable chunk drawer) (Development with client).
- **N/A when:** `RAG` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2). Confidence: `REPO`.

### AIA-RAG.04 - Retrieval quality evaluated (context relevance, faithfulness, and answer relevance) on representative queries
- **Tag:** C:RAG — Separates retrieval failures from generation failures before release.
- **Why required:** When a RAG system gives wrong answers, teams cannot fix it reliably without measuring whether the retriever failed to fetch the right chunks (context relevance) or the generator ignored/contradicted the chunks (faithfulness).
- **Satisfied when:** A benchmark set of representative client queries (with expected source docs/answers) is run before release, recording scores/pass rates for retrieval relevance, groundedness/faithfulness, and answer relevance in the release evaluation report.
- **Reference values:** `04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2, "RAG Evaluation / RAG Triad").
- **Decide per project:** Minimum acceptable pass thresholds and evaluation dataset size per project risk tier (Development with client).
- **N/A when:** `RAG` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2). Confidence: `REPO`.

### AIA-RAG.05 - Hybrid search (lexical + semantic) or reranking evaluated where pure vector search misses exact identifiers
- **Tag:** O — Improves recall on SKUs, error codes, proper nouns, and exact policy numbers where dense embeddings underperform.
- **Why required:** Pure semantic vector search frequently ranks conceptually similar paragraphs above exact matches for product codes, acronyms, or clause numbers.
- **Satisfied when:** Exact-match queries (SKUs, IDs, names) are tested during retrieval evaluation; if pure vector recall misses them, lexical/BM25 hybrid search or a reranker is enabled and re-tested.
- **N/A when:** Corpus contains only narrative prose with no exact-identifier lookup queries.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/rag-and-retrieval-systems.md` (Sec 2). Confidence: `REPO`.

### AIA-AGT.01 - Maximum step count, recursion limit, and per-run execution timeout enforced on agent loops
- **Tag:** C:AGENT — Prevents runaway loops, infinite tool retries, and unbounded token/compute spend (`OWASP LLM10`).
- **Why required:** Autonomous agent loops can enter infinite retry or circular tool-calling cycles when a tool fails or prompt instructions conflict, exhausting API budgets and hanging worker processes.
- **Satisfied when:** Agent orchestration code enforces explicit `max_steps` / recursion limits and per-run wall-clock timeouts, and an automated test simulating a looping tool response confirms the agent terminates cleanly with a bounded-stop message.
- **Reference values:** OWASP Top 10 for LLM Applications 2025 (`LLM10: Unbounded Consumption`) (`https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Exact `max_steps` and per-run timeout values based on task complexity and cost ceiling (Development).
- **N/A when:** `AGENT` flag is off (single-turn request/response without iterative agent loops).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2); `research/rn-01-owasp-llm-top-10.md` (`LLM10`). Confidence: `REPO`.

### AIA-AGT.02 - Tool inputs and outputs schema-validated and executed in isolated environments with scoped credentials
- **Tag:** C:AGENT — Contains blast radius if prompt injection manipulates tool arguments (`OWASP LLM01`, `LLM06`).
- **Why required:** Untrusted user input or retrieved documents can trick an agent into passing malicious parameters (path traversal, SQL/shell injection, unauthorized IDs) into tools; running tools with broad credentials turns a prompt flaw into a full system compromise.
- **Satisfied when:** Every tool handler validates arguments against a strict schema before execution, any code/file execution runs in an isolated sandbox (no host filesystem/network access beyond allow-listed endpoints), and tool credentials are scoped strictly to the minimum required permissions/tenant.
- **Reference values:** OWASP Top 10 for LLM Applications 2025 (`LLM01: Prompt Injection`, `LLM06: Excessive Agency`) (`https://owasp.org/www-project-top-10-for-large-language-model-applications/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Sandboxing mechanism (container, microVM, restricted API proxy) and per-tool credential scope (Development).
- **N/A when:** `AGENT` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2); `research/rn-01-owasp-llm-top-10.md`. Confidence: `REPO`.

### AIA-AGT.03 - Action audit log records every tool invocation, arguments, result status, and triggering user or session
- **Tag:** C:AGENT — Provides forensic traceability for autonomous actions and supports client dispute/incident investigation.
- **Why required:** Without a structured audit trail of which tool was called with what arguments on whose behalf, teams cannot debug agent misbehavior or prove what an agent changed in production.
- **Satisfied when:** Every tool call writes a structured log/database record containing timestamp, session/run ID, triggering user/tenant ID (PII-minimized per `MOD-AI.06`), tool name, sanitized arguments, and outcome status (`success`/`error`/`rejected`), verified by an integration test.
- **Reference values:** `04-engineering-standards/llmops-and-model-governance.md` (Sec 2); `04-engineering-standards/observability-and-telemetry.md` (Sec 2).
- **Decide per project:** Retention period and storage destination for agent action audit logs (Development with client/Legal).
- **N/A when:** `AGENT` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2). Confidence: `REPO`.

### AIA-AGT.04 - Golden evaluation dataset and adversarial prompt-injection test cases run before release
- **Tag:** M — Catches behavioral regressions and prompt-injection bypasses before prompt, model, or retrieval changes ship.
- **Why required:** Minor prompt edits or provider model updates can silently break edge-case instructions or weaken refusal of untrusted input instructions; manual spot-checking misses regressions across scenarios.
- **Satisfied when:** A versioned evaluation suite containing representative happy-path/edge-case tasks plus adversarial prompt-injection cases is executed against the release candidate build, and results are recorded with zero unreviewed regressions.
- **Reference values:** `04-engineering-standards/llmops-and-model-governance.md` (Sec 2, "Evaluation & Release Gates"); OWASP LLM01 (`https://genai.owasp.org/llmrisk/llm012025-prompt-injection/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Minimum dataset size, CI automation vs. manual pre-release execution, and pass/regression threshold (Development).
- **N/A when:** Never N/A for AI-native application deliverables.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2). Confidence: `REPO`.

### AIA-AGT.05 - Tracing and observability spans capture prompt versions, retrieved context IDs, token counts, and tool-call latency
- **Tag:** O — Accelerates root-cause debugging of slow, expensive, or inaccurate multi-step AI runs.
- **Why required:** Standard HTTP logs only show one outer API request, hiding which retrieval step, prompt template, or tool call caused a failure or latency spike.
- **Satisfied when:** End-to-end traces record per-step spans with prompt template version, model ID, input/output token counts, retrieved chunk IDs, and tool-call duration in the project's observability backend.
- **N/A when:** Simple single-call AI features where standard request logging already captures model latency and token usage.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2); `observability-and-telemetry.md`. Confidence: `REPO`.
