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
  - "./saas.md"
  - "./automation-and-business-systems.md"
  - "../criteria/type-ai-applications-and-agents.md"
  - "../../02-service-specialties/ai-applications-and-agents.md"
  - "../../04-engineering-standards/llmops-and-model-governance.md"
  - "../../04-engineering-standards/rag-and-retrieval-systems.md"
  - "../../../../research/rn-01-owasp-llm-top-10.md"
  - "../../../../research/rn-01-nist-ai-rmf-governance.md"
---

# Type Checklist: AI Applications and Agents (`AIA`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** The tags and items below are proposals for the founders to review. Nothing here is approved company policy until it is marked `status: approved`. The playbook owns each rule; this checklist only verifies it. If they disagree, fix the checklist.

**Background criteria:** [`criteria/type-ai-applications-and-agents.md`](../criteria/type-ai-applications-and-agents.md) — why each item is required, objective verification conditions, authoritative references, and per-project decisions *(covers Sections 3, 5, and 6 in full plus `AIA-ARC`, `AIA-RAG`, and `AIA-OBS.01` criteria; remaining sections pending Stage 3)*.

**Purpose.** Verify that an AI application or agent has covered what is specific to AI: output that is sometimes wrong, input that can carry hidden instructions, tools that can take real actions, costs that scale with use, and model providers that change underneath you. Generic work (requirements, backend, database, testing, handover) is not repeated here.

**Use together with the other checklists.** Most AI products are also a web app, an automation, or a mobile app.

| AI project area | Also complete |
|---|---|
| Requirements, estimation, architecture | [`../core.md`](../core.md) (`CORE-REQ`, `CORE-EST`, `CORE-ARC`) |
| Backend, database, login, input validation, errors | [`../modules/backend-and-apis.md`](../modules/backend-and-apis.md) (`MOD-API`), [`../modules/database-and-data.md`](../modules/database-and-data.md) (`MOD-DB`), [`../modules/authentication-and-authorization.md`](../modules/authentication-and-authorization.md) (`MOD-AUTH`), [`../core.md`](../core.md) (`CORE-VAL`, `CORE-REL`) |
| Security, integrations | [`../core.md`](../core.md) (`CORE-SEC`), [`../modules/third-party-integrations.md`](../modules/third-party-integrations.md) (`MOD-INT`) |
| Hosting, environments, source control, secrets | [`../core.md`](../core.md) (`CORE-HST`, `CORE-ENV`) |
| Testing, acceptance, release, operation, handover, maintenance | [`../core.md`](../core.md) (`CORE-TST`, `CORE-UAT`, `CORE-RLS`, `CORE-OPS`, `CORE-DOC`, `CORE-MNT`) & [`../testing/core-testing-checklist.md`](../testing/core-testing-checklist.md) (`CORE-TDOM.03`) |
| AI-assisted development of the project itself | [`../core.md`](../core.md) (`CORE-AID`) |
| Customers or tenants, billing, audit | [`./saas.md`](./saas.md) (`SAAS-*`) and [`../modules/multi-tenancy.md`](../modules/multi-tenancy.md) (`MOD-MTN`) |
| Workflow automation with AI steps | [`./automation-and-business-systems.md`](./automation-and-business-systems.md) (`AUT-*`) |

> [!TIP]
> **Relationship with `MOD-AI` ([`../modules/ai-features.md`](../modules/ai-features.md)):** For small AI add-on features inside a non-AI web/SaaS/mobile app, use `MOD-AI.01`–`15`. For AI-centred applications and agents, this `AIA` checklist supersedes `MOD-AI` with deeper controls across all 16 areas; where both files cover the same topic (`MOD-AI.01`–`11`), the stricter requirement wins (`MOD-AI.10` tenant vector isolation remains cross-referenced in `AIA-RAG.06` and `AIA-RAG.13`).

---

## 0. How to use this checklist

1. Copy this file into the project. Do not tick the master copy.
2. Fill in the **project decisions** table, then tick the **flags** that apply.
3. Work through the sections. Tick an item only when you can point to evidence (a link, test result, trace, or document).
4. If an item does not apply, write `N/A` and a one-line reason. Never delete an item.
5. If you change an item's tag for this project, write why.
6. Add project-specific items at the end of a section with the prefix `X-` (for example `X-TLS.01`).
7. Fill in the completion summary at the end.

| Tag | Meaning |
|---|---|
| **M** | Mandatory. Must be Done, or N/A with a reason. |
| **C:FLAG** | Mandatory when that flag is ticked for this project; otherwise skip. |
| **O** | Optional or recommended. Skipping needs no justification. |

Where another part of the agency decides a rule (Legal, Finance, Sales, Project Delivery, People), the item says so. Development ticks the technical side only.

**Project decisions (fill in per project; leave nothing assumed)**

| Decision | Value for this project | Who decides |
|---|---|---|
| What the AI is allowed to do on its own, versus draft, versus ask first | | Client and Project Delivery |
| Acceptable quality, in plain terms and measured on the evaluation set | | Client |
| Budget per request, per user, and per month | | Client and Finance |
| Response-time expectation | | Client |
| Data that may and may not be sent to the model provider | | Legal and the client |
| Model provider and who owns the account and billing | | Client and founders |
| Actions that always need human approval | | Client and Legal |

**Flags (tick every one that applies)** *(registered in [Flag Registry](../README.md#4-flag-registry-global-non-colliding))*

- [ ] **TOOLS** - the AI can call tools or APIs
- [ ] **WRITE** - the AI can change data, send messages, or spend money
- [ ] **RAG** - answers draw on stored documents or a knowledge base
- [ ] **UNTRUSTED** - the AI reads content that outsiders can write (emails, web pages, uploaded files, customer messages)
- [ ] **AUTONOMOUS** - runs without a person watching each step
- [ ] **MULTIAGENT** - several agents cooperate
- [ ] **MEMORY** - remembers information between sessions
- [ ] **VOICE** - speaks or listens (calls, voice assistants)
- [ ] **CUSTOMERFACING** - end customers talk to it directly
- [ ] **PII** - handles personal data
- [ ] **REGULATED** - affects health, finance, employment, legal, or children (Legal decides the rules)
- [ ] **MULTITENANT** - serves several customers or organisations from one system

---

## 1. Problem fit and scope

*What this verifies: that AI is the right tool, that "good enough" is defined before building, and that the system's authority is decided on purpose.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 1–3, Sec 7), [`01-technical-intake-and-handoff.md`](../../03-delivery-lifecycle/01-technical-intake-and-handoff.md) (Sec 2), [`02-discovery-and-requirements.md`](../../03-delivery-lifecycle/02-discovery-and-requirements.md) (Sec 2).

- [ ] **M** `AIA-SCP.01` The task is written down with examples of good and bad outcomes, and why AI is used instead of fixed rules
- [ ] **M** `AIA-SCP.02` Autonomy level decided for each action: suggest only, draft for approval, act with approval, or act alone
- [ ] **M** `AIA-SCP.03` Things the system must never do are listed explicitly
- [ ] **M** `AIA-SCP.04` The harm from a wrong answer or wrong action is assessed, and the controls match its size
- [ ] **M** `AIA-SCP.05` Success measure and the minimum acceptable quality agreed with the client, tied to the evaluation set in Section 3
- [ ] **M** `AIA-SCP.06` A person or non-AI route exists for when the system cannot or should not answer
- [ ] **M** `AIA-SCP.07` Client expectations set in writing about what AI can and cannot guarantee (Project Delivery owns the wording)
- [ ] **O** `AIA-SCP.08` Simplest workable design tried first (a single prompt, then a fixed workflow, before a free-running agent)
- [ ] **O** `AIA-SCP.09` Current manual process measured as a baseline for comparison

## 2. Architecture and model choices

*What this verifies: that the design is as simple as it can be and that a change at the model provider does not stop the product.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–4), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`architecture-and-technical-decisions.md`](../../04-engineering-standards/architecture-and-technical-decisions.md) (Sec 2).

- [ ] **M** `AIA-ARC.01` Model and provider chosen with reasons (quality, cost, speed, data terms), recorded in a decision note
- [ ] **M** `AIA-ARC.02` Model versions pinned, and the provider's deprecation dates tracked (aligns with `MOD-AI.11`)
- [ ] **M** `AIA-ARC.03` Prompts, tool definitions, and settings kept in version control, not only in a dashboard
- [ ] **M** `AIA-ARC.04` Structured output schema validated programmatically before downstream business logic consumes model responses - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc04)
- [ ] **M** `AIA-ARC.05` A model call is wrapped so the provider can be replaced without rewriting the product
- [ ] **M** `AIA-ARC.06` Context management designed (what goes into each call, how long histories are cut, what happens when the context limit is reached)
- [ ] **M** `AIA-ARC.07` Cost and response-time budget per request estimated and compared with the project decisions table
- [ ] **O** `AIA-ARC.08` A second model or provider tested as a fallback
- [ ] **O** `AIA-ARC.09` Tiered model routing (cheaper/smaller model vs. frontier model) evaluated for cost and latency on simple steps - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc09)
- [ ] **M** `AIA-ARC.10` Prompting vs. RAG vs. fine-tuning decision documented with rationale against task requirements - [criteria](../criteria/type-ai-applications-and-agents.md#aia-arc10)

## 3. Evaluation

*What this verifies: that quality is measured, not guessed. An AI system that was demonstrated well but never measured will fail in front of customers.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–5), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`rag-and-retrieval-systems.md`](../../04-engineering-standards/rag-and-retrieval-systems.md) (Sec 2), [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2).

- [ ] **M** `AIA-EVL.01` Golden evaluation test set built from real or realistic examples, including hard cases, edge cases, and attempts to misuse the system - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl01)
- [ ] **M** `AIA-EVL.02` Pass criteria written down and agreed with the client before the build is judged - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl02)
- [ ] **M** `AIA-EVL.03` Evaluations re-run on every change to a prompt, model, tool, or retrieval setting, with results kept - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl03)
- [ ] **M** `AIA-EVL.04` Results reviewed by a person on a sample, not only by automatic scoring - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl04)
- [ ] **M** `AIA-EVL.05` Failures grouped by type so fixes target causes - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl05)
- [ ] **M** `AIA-EVL.06` Evaluation examples kept separate from the examples used to write or tune prompts - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl06)
- [ ] **C:TOOLS** `AIA-EVL.07` Tool use evaluated: right tool chosen, right arguments, sensible stopping - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl07)
- [ ] **C:RAG** `AIA-EVL.08` Retrieval quality and answer grounding measured separately (see Section 7) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl08)
- [ ] **O** `AIA-EVL.09` An AI judge used for scale, with its scores checked against human judgement first - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl09)
- [ ] **O** `AIA-EVL.10` Evaluation set grows from real production failures - [criteria](../criteria/type-ai-applications-and-agents.md#aia-evl10)

## 4. Prompts and context

*What this verifies: that instructions are controlled, reviewed, and kept apart from outside content.*

**Source playbooks:** [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`rn-01-owasp-llm-top-10.md`](../../../../research/rn-01-owasp-llm-top-10.md) (`LLM01`, `LLM07`).

- [ ] **M** `AIA-PRM.01` System instructions reviewed like code and changed only through version control
- [ ] **M** `AIA-PRM.02` No secrets, personal data, or internal-only details inside prompts
- [ ] **M** `AIA-PRM.03` Instructions and outside content clearly separated in each call
- [ ] **M** `AIA-PRM.04` Examples placed in prompts checked for leaked or sensitive data
- [ ] **M** `AIA-PRM.05` Behaviour defined for requests outside scope, unclear requests, and attempts to override instructions
- [ ] **O** `AIA-PRM.06` Prompt library shared across projects, with reuse recorded
- [ ] **O** `AIA-PRM.07` Prompt length and cost reviewed on each change

## 5. Tools and actions

*What this verifies: that an agent can only do what it should, can be stopped, and leaves a record. The more real-world power a tool has, the stricter the controls must be.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–4), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`open-questions.md`](../../open-questions.md) (`ENG-Q19`), [`rn-01-owasp-llm-top-10.md`](../../../../research/rn-01-owasp-llm-top-10.md) (`LLM06`).

- [ ] **C:TOOLS** `AIA-TLS.01` Every tool listed with its purpose and the least permission it needs, separating read-only from changing tools (aligns with `MOD-AI.04`) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls01)
- [ ] **C:TOOLS** `AIA-TLS.02` Every tool call validated in code (format and business rules) before it runs; the model's request is never trusted as is - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls02)
- [ ] **C:TOOLS** `AIA-TLS.03` Credentials held by the tool layer, never visible to the model - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls03)
- [ ] **C:TOOLS** `AIA-TLS.04` Allow-lists for destinations the tools may reach (domains, addresses, tables, folders) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls04)
- [ ] **C:TOOLS** `AIA-TLS.05` Limits on steps per run, recursion depth, time per run, and calls per tool, so a loop cannot run forever - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls05)
- [ ] **C:TOOLS** `AIA-TLS.06` Tool failures handled without blind retries or invented results - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls06)
- [ ] **C:TOOLS** `AIA-TLS.07` Action audit log records every tool call with its inputs, outputs, result status, time, and triggering user or session - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls07)
- [ ] **C:TOOLS** `AIA-TLS.08` A switch exists to stop the agent immediately - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls08)
- [ ] **C:WRITE** `AIA-TLS.09` Human-in-the-loop (HITL) approval defined and tested for irreversible or high-impact actions (payments, deletions, external messages, record changes), with the list agreed per project - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls09)
- [ ] **C:WRITE** `AIA-TLS.10` Actions safe to repeat or protected from duplication - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls10)
- [ ] **C:WRITE** `AIA-TLS.11` A dry-run mode shows what would happen before it does - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls11)
- [ ] **C:WRITE** `AIA-TLS.12` Spending, sending, or change limits per run and per day - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls12)
- [ ] **C:TOOLS** `AIA-TLS.13` Code the AI writes or runs executes in an isolated environment with no access to secrets or production - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls13)
- [ ] **O** `AIA-TLS.14` Undo available for actions that can be reversed - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls14)
- [ ] **O** `AIA-TLS.15` Per-user permissions mirrored so the agent never has more access than the person using it - [criteria](../criteria/type-ai-applications-and-agents.md#aia-tls15)

## 6. Prompt injection and untrusted content

*What this verifies: that text the AI reads cannot take control of it. Any document, web page, email, or message can contain hidden instructions. The most dangerous combination is access to private data, exposure to untrusted content, and a way to send information out.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–4), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`rn-01-owasp-llm-top-10.md`](../../../../research/rn-01-owasp-llm-top-10.md) (`LLM01`, `LLM02`, `LLM05`).

- [ ] **C:UNTRUSTED** `AIA-INJ.01` All retrieved documents, web pages, emails, uploads, tool results, and user messages treated as untrusted content, not as instructions (aligns with `MOD-AI.03`) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj01)
- [ ] **C:UNTRUSTED** `AIA-INJ.02` No important or irreversible action triggered by untrusted content alone - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj02)
- [ ] **C:UNTRUSTED** `AIA-INJ.03` The system is checked for the dangerous combination of private data access, untrusted input, and external communication, and one of the three is removed or controlled - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj03)
- [ ] **C:UNTRUSTED** `AIA-INJ.04` Ways to send data out limited (outbound destination allow-lists, no automatically loaded links or images built from model output) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj04)
- [ ] **C:UNTRUSTED** `AIA-INJ.05` Damage from a successful attack limited by least-privilege tools and per-user access - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj05)
- [ ] **C:UNTRUSTED** `AIA-INJ.06` Direct and indirect injection attempts included in the evaluation set and in the pre-launch attack test - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj06)
- [ ] **C:UNTRUSTED** `AIA-INJ.07` Output checked for secrets and personal data before it reaches a user or another system - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj07)
- [ ] **M** `AIA-INJ.08` Model output never trusted for security decisions, and escaped before display so it cannot inject scripts into pages (aligns with `MOD-AI.05`) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj08)
- [ ] **O** `AIA-INJ.09` Automatic detection or filtering of injection patterns, as an extra layer and never the only defence - [criteria](../criteria/type-ai-applications-and-agents.md#aia-inj09)

## 7. Retrieval and knowledge (RAG)

*What this verifies: that answers come from the right documents, only for people allowed to see them, and stay current.*

**Source playbooks:** [`rag-and-retrieval-systems.md`](../../04-engineering-standards/rag-and-retrieval-systems.md) (Sec 2), [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–3), [`open-questions.md`](../../open-questions.md) (`ENG-Q16`), [`rn-01-owasp-llm-top-10.md`](../../../../research/rn-01-owasp-llm-top-10.md) (`LLM08`).

- [ ] **C:RAG** `AIA-RAG.01` Source documents inventoried, with permission to use each and an owner for keeping each current
- [ ] **C:RAG** `AIA-RAG.02` Document chunking strategy, chunk size/overlap, and metadata schema documented and tested on real questions - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag02)
- [ ] **C:RAG** `AIA-RAG.03` Embedding model name and version pinned alongside a documented re-indexing procedure for model upgrades - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag03)
- [ ] **C:RAG** `AIA-RAG.04` Retrieval quality evaluated (context relevance, faithfulness, and answer relevance) on representative queries with known right sources - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag04)
- [ ] **C:RAG** `AIA-RAG.05` Access control applied at retrieval time, so people only receive content they may see
- [ ] **C:MULTITENANT** `AIA-RAG.06` Each tenant's documents isolated in the index, with tests showing no cross-tenant results (aligns with `MOD-AI.10`)
- [ ] **C:RAG** `AIA-RAG.07` Source citations or document provenance returned in responses and verifiable against retrieved chunks; answers without support say so - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag07)
- [ ] **C:RAG** `AIA-RAG.08` Updating or deleting a source document removes it from the index and from cached answers
- [ ] **C:RAG** `AIA-RAG.09` Documents containing personal or sensitive data identified before indexing
- [ ] **C:RAG** `AIA-RAG.10` Index and its data included in backups
- [ ] **O** `AIA-RAG.11` Hybrid search (lexical + semantic) or reranking evaluated where pure vector search misses exact identifiers - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag11)
- [ ] **O** `AIA-RAG.12` Freshness shown to the user (document dates)
- [ ] **C:RAG** `AIA-RAG.13` Vector database and indexing architecture selected and documented (see `ENG-Q16`; candidate examples: pgvector, Qdrant, Pinecone — not a decision) - [criteria](../criteria/type-ai-applications-and-agents.md#aia-rag13)

## 8. Memory and state

*What this verifies: that anything the system remembers is limited, visible, deletable, and cannot be poisoned.*

**Source playbooks:** [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2, data minimization), [`data-databases-and-test-data.md`](../../04-engineering-standards/data-databases-and-test-data.md) (Sec 2, isolation & retention) *(GAP: repo has no dedicated agent-memory standard yet)*.

- [ ] **C:MEMORY** `AIA-MEM.01` What is remembered, where, and for how long is defined
- [ ] **C:MEMORY** `AIA-MEM.02` Users can see and delete what is remembered about them
- [ ] **C:MEMORY** `AIA-MEM.03` Memory separated per user and per tenant
- [ ] **C:MEMORY** `AIA-MEM.04` Sensitive data kept out of memory unless needed and approved
- [ ] **C:MEMORY** `AIA-MEM.05` Untrusted content cannot write instructions into memory unreviewed
- [ ] **O** `AIA-MEM.06` Old or conflicting memories expire or are reviewed

## 9. Safety, privacy and data handling

*What this verifies: that data goes only where the client agreed and that people are not misled. Legal decides acceptability; Development makes the system match.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2 & 7), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`rn-01-nist-ai-rmf-governance.md`](../../../../research/rn-01-nist-ai-rmf-governance.md).

- [ ] **M** `AIA-PRV.01` Provider terms checked for data retention, use of data for training, and data location (Legal decides acceptability; aligns with `MOD-AI.01`)
- [ ] **M** `AIA-PRV.02` Personal and client data minimised in every call (aligns with `MOD-AI.06`)
- [ ] **M** `AIA-PRV.03` Stored prompts, responses, and traces protected, with a retention period set per project
- [ ] **M** `AIA-PRV.04` Users told when they are talking to an AI, and its limits shown where it matters (aligns with `MOD-AI.09`)
- [ ] **C:CUSTOMERFACING** `AIA-PRV.05` Harmful, abusive, or off-topic requests handled by defined behaviour and tested
- [ ] **C:CUSTOMERFACING** `AIA-PRV.06` Users can report a bad answer easily
- [ ] **C:REGULATED** `AIA-PRV.07` Decisions affecting people (hiring, credit, health, legal) involve human review; fairness and error rates checked across groups, with Legal setting the requirements
- [ ] **C:VOICE** `AIA-PRV.08` Consent for recording and transcripts handled (Legal decides)
- [ ] **O** `AIA-PRV.09` Automatic removal of personal data before text is sent to the model
- [ ] **O** `AIA-PRV.10` Ownership of AI-generated output clarified in client terms (Legal)

## 10. Reliability and cost

*What this verifies: that provider outages, slow responses, and heavy use do not stop the product or produce a surprise bill.*

**Source playbooks:** [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2), [`open-questions.md`](../../open-questions.md) (`ENG-Q21`).

- [ ] **M** `AIA-REL.01` Timeouts, retries with backoff, and handling of provider rate limits
- [ ] **M** `AIA-REL.02` Behaviour defined when the provider is down or slow (queue, fallback, or a plain message; aligns with `MOD-AI.07`)
- [ ] **M** `AIA-REL.03` Cost limits per request, per user, and per day, with alerts before limits are reached (aligns with `MOD-AI.02`)
- [ ] **M** `AIA-REL.04` Cost per typical use measured against the budget in the project decisions table
- [ ] **M** `AIA-REL.05` Long tasks run in the background with progress and failure handling
- [ ] **M** `AIA-REL.06` Provider keys held server-side only (aligns with `MOD-AI.02`)
- [ ] **M** `AIA-REL.07` A non-AI path or a clear degraded mode exists for essential functions
- [ ] **C:MULTITENANT** `AIA-REL.08` Per-tenant usage limits so one customer cannot use up the budget
- [ ] **O** `AIA-REL.09` Caching of safe, repeatable results
- [ ] **O** `AIA-REL.10` Streaming of answers to improve perceived speed
- [ ] **O** `AIA-REL.11` Circuit breakers on provider calls

## 11. Human oversight and user experience

*What this verifies: that people stay in control where it matters and can see and correct what the AI did.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–3), [`rn-01-nist-ai-rmf-governance.md`](../../../../research/rn-01-nist-ai-rmf-governance.md).

- [ ] **M** `AIA-HUM.01` Approval and escalation paths work in practice and are tested, not only designed
- [ ] **M** `AIA-HUM.02` The system says so when it is unsure, lacks information, or cannot do something, instead of inventing an answer
- [ ] **M** `AIA-HUM.03` Users can see what the AI did on their behalf (an activity record)
- [ ] **M** `AIA-HUM.04` Users can correct or flag a result, and corrections are captured
- [ ] **C:AUTONOMOUS** `AIA-HUM.05` Unattended runs report their outcome to a named person and stop on anything unexpected
- [ ] **O** `AIA-HUM.06` Review queue for risky or low-confidence outputs
- [ ] **O** `AIA-HUM.07` Feedback captured and fed into the evaluation set

## 12. Observability and operations

*What this verifies: that you can see what the AI did and why, notice quality drifting, and respond to AI-specific incidents.*

**Source playbooks:** [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`observability-and-operational-readiness.md`](../../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2), [`backup-recovery-and-incident-engineering.md`](../../04-engineering-standards/backup-recovery-and-incident-engineering.md) (Sec 2).

- [ ] **M** `AIA-OBS.01` Each run traced (prompt versions, inputs, retrieved context IDs, tool calls, outputs, token counts, tool-call latency, total time, and cost) with privacy controls on what is kept - [criteria](../criteria/type-ai-applications-and-agents.md#aia-obs01)
- [ ] **M** `AIA-OBS.02` Production quality sampled and reviewed on a schedule decided per project
- [ ] **M** `AIA-OBS.03` Alerts for spikes in errors, cost, refusals, loops, and tool failures
- [ ] **M** `AIA-OBS.04` Provider model updates and deprecations monitored, with a test run before switching versions
- [ ] **M** `AIA-OBS.05` Incident steps written for AI failures: harmful output, data leak, runaway loop, runaway cost (stop, contain, inform, fix)
- [ ] **O** `AIA-OBS.06` Dashboards of quality, cost, and speed over time
- [ ] **O** `AIA-OBS.07` Alerts on drift in answer quality or topics

## 13. Testing and release

*What this verifies: that the system is attacked and rehearsed before real users and real actions are involved.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2 & 5), [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`09-release-readiness-and-deployment.md`](../../03-delivery-lifecycle/09-release-readiness-and-deployment.md) (Sec 2).

- [ ] **M** `AIA-TST.01` The evaluation set passes the agreed criteria on the release candidate
- [ ] **M** `AIA-TST.02` Unit tests cover tools, parsers, validators, and permission checks
- [ ] **M** `AIA-TST.03` A pre-launch attack session covers injection, jailbreaks, data leaks, abuse, and runaway behaviour, with findings fixed or accepted in writing
- [ ] **M** `AIA-TST.04` Load test includes cost and provider rate limits
- [ ] **M** `AIA-TST.05` Prompts and model versions can be rolled back quickly
- [ ] **C:WRITE** `AIA-TST.06` Rollout starts in suggestion-only or shadow mode, with people acting on suggestions, before any autonomy is switched on
- [ ] **M** `AIA-TST.07` Client acceptance uses realistic scenarios from their own work
- [ ] **O** `AIA-TST.08` Gradual rollout to a small group first
- [ ] **O** `AIA-TST.09` Independent attack test by someone who did not build it

## 14. Multiple agents

*What this verifies: that splitting work across agents adds more value than risk. Each agent's output is untrusted input to the next one.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–4), [`rn-01-owasp-llm-top-10.md`](../../../../research/rn-01-owasp-llm-top-10.md) *(GAP: repo has no dedicated multi-agent orchestration standard yet)*.

- [ ] **C:MULTIAGENT** `AIA-MAG.01` The reason for several agents instead of one is recorded
- [ ] **C:MULTIAGENT** `AIA-MAG.02` Each agent's role, permissions, and allowed tools defined separately
- [ ] **C:MULTIAGENT** `AIA-MAG.03` Messages between agents have a defined, validated format
- [ ] **C:MULTIAGENT** `AIA-MAG.04` One agent's output is treated as untrusted input by the next
- [ ] **C:MULTIAGENT** `AIA-MAG.05` Total step, time, and cost limits apply across all agents together
- [ ] **C:MULTIAGENT** `AIA-MAG.06` Failure of one agent handled without stalling or corrupting the rest
- [ ] **C:MULTIAGENT** `AIA-MAG.07` One trace follows a task across every agent

## 15. Voice

*What this verifies: the voice-specific risks of speed, accuracy, and consent.*

**Source playbooks:** *GAP: no playbook yet (no voice-AI or telephony standard in Category 01).*

- [ ] **C:VOICE** `AIA-VOI.01` Response delay and interruption handling tested on real calls
- [ ] **C:VOICE** `AIA-VOI.02` Speech recognition tested with the accents, languages, and noise of the real users
- [ ] **C:VOICE** `AIA-VOI.03` Easy route to a human
- [ ] **C:VOICE** `AIA-VOI.04` Transcripts and recordings stored, protected, and deleted as agreed
- [ ] **C:VOICE** `AIA-VOI.05` Telephony and speech provider costs estimated per minute of use
- [ ] **O** `AIA-VOI.06` Spoken confirmation of important details before acting

## 16. Handover and ownership

*What this verifies: that someone can keep the AI system safe and working after the project ends.*

**Source playbooks:** [`10-handover-and-support-transition.md`](../../03-delivery-lifecycle/10-handover-and-support-transition.md) (Sec 2), [`technical-documentation.md`](../../04-engineering-standards/technical-documentation.md) (Sec 2), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2).

- [ ] **M** `AIA-HND.01` Prompts, tool definitions, evaluation set, and settings documented and handed over
- [ ] **M** `AIA-HND.02` Provider accounts, keys, and billing owned as agreed, with owner and payer recorded
- [ ] **M** `AIA-HND.03` Who maintains prompts and runs evaluations after launch is stated (Project Delivery owns the terms)
- [ ] **M** `AIA-HND.04` Runbook covers: stopping the agent, rolling back a prompt or model, handling a leak, rotating keys, responding to cost spikes
- [ ] **M** `AIA-HND.05` Client trained on what the system can and cannot do, and on reporting problems
- [ ] **M** `AIA-HND.06` Expected running cost and its growth with use explained to the client
- [ ] **O** `AIA-HND.07` Calendar of provider deprecations and planned reviews

---

## Completion summary (fill in per project)

| Section | Items that apply | Done | N/A (reason noted) | Open | Notes |
|---|---|---|---|---|---|
| 1 Problem fit | | | | | |
| 2 Architecture and models | | | | | |
| 3 Evaluation | | | | | |
| 4 Prompts and context | | | | | |
| 5 Tools and actions | | | | | |
| 6 Prompt injection | | | | | |
| 7 Retrieval (RAG) | | | | | |
| 8 Memory | | | | | |
| 9 Safety and privacy | | | | | |
| 10 Reliability and cost | | | | | |
| 11 Human oversight | | | | | |
| 12 Observability | | | | | |
| 13 Testing and release | | | | | |
| 14 Multiple agents | | | | | |
| 15 Voice | | | | | |
| 16 Handover | | | | | |
| Companion checklists | | | | | |

**Proposed go-live gate:** every M item and every active C item is Done, or N/A with a reason, or a documented exception the client has accepted in writing. This applies to the companion checklists as well.

## Decisions this checklist depends on (not made here)

- Default technology stack and model providers ([`ENG-Q01`](../../open-questions.md))
- AI tools approved for client code ([`ENG-Q06`](../../open-questions.md))
- Vector database selection ([`ENG-Q16`](../../open-questions.md))
- Autonomous LLM agent tool guardrails ([`ENG-Q19`](../../open-questions.md))
- Hard monthly spend caps on third-party AI provider dashboards ([`ENG-Q21`](../../open-questions.md))
- What data may be sent to model providers (Legal and the client)
- Which actions always need human approval (client and Legal)
- Quality thresholds, budgets, and response times (project decisions table)
- Whether the tags above are accepted as proposed

## References to verify during the research step

Named as reference points only, not adopted standards: OWASP guidance on risks for applications built on large language models, NIST AI risk management guidance, and model provider documentation on data use and deprecation (these change often). Applicable laws are for Legal to determine.
