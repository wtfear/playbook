---
title: "Criteria: Core AI-Assisted Development (CORE-AID)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/ai-assisted-development.md"
  - "../../open-questions.md"
---

# Criteria: Core AI-Assisted Development (`CORE-AID`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-AID.01`–`CORE-AID.06` (Mandatory items apply on Tier 2–3; `O` on Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-AID.01 - No client secrets, credentials, or personal data pasted into AI tools unless the agency's rules and the client's terms allow it
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents leaking client IP, secrets, or customer PII into unapproved AI training corpuses (`ENG-Q06`).
- **Satisfied when:** Engineers use only agency-approved zero-data-retention AI tiers permitted by client contract, and zero production secrets, keys, or real PII are pasted into prompts.
- **Evidence:** Approved AI-tool compliance note / PR confirmation (zero secrets/PII in prompts).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ai-assisted-development.md` (Sec 2) & `open-questions.md` (`ENG-Q06`, Sec 3.4). Confidence: `HIGH`.

### CORE-AID.02 - AI-generated code reviewed like any other code, with extra care for authentication, payments, security, and data access
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Preserves 100% human engineering accountability for subtle security flaws or edge-case bugs in AI-generated diffs.
- **Satisfied when:** All AI-assisted code undergoes line-by-line author verification and peer review on the 20-member team, with explicit security/auth/payment review on sensitive paths.
- **Evidence:** PR peer review approval confirming author & reviewer verification.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ai-assisted-development.md` (Sec 2) & `code-quality-and-review.md`. Confidence: `HIGH`.

### CORE-AID.03 - Packages suggested by AI checked to exist, be maintained, and be the intended library (AI tools sometimes suggest non-existent or look-alike packages)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents "slopsquatting" supply-chain attacks from hallucinated or typosquatted package names.
- **Satisfied when:** Every newly added dependency suggested by an AI tool is manually verified on the official registry (`npm`/`PyPI`/`crates.io`) for exact spelling, active maintenance, and legitimate publisher before install/merge.
- **Evidence:** PR diff / dependency review confirming registry verification of new packages.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ai-assisted-development.md` (Sec 2) & `dependencies-and-software-supply-chain.md`. Confidence: `HIGH`.

### CORE-AID.04 - Generated code tested; copied snippets checked for licence problems
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Catches plausible-looking broken logic and prevents copyleft/unlicensed snippet contamination in client IP.
- **Satisfied when:** AI-generated logic is covered by passing unit/integration tests and any substantial non-trivial snippet is checked against license/copyright compatibility.
- **Evidence:** Passing CI test log + license check note in PR.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ai-assisted-development.md` (Sec 2) & `dependencies-and-software-supply-chain.md`. Confidence: `HIGH`.

### CORE-AID.05 - Shared instruction file describing the project's conventions for AI tools
- **Tag:** O — Keeps AI coding assistants aligned with repo architecture, lint rules, and security patterns across the 20-member team.
- **Satisfied when:** Repository includes a versioned instruction file (e.g., `AGENTS.md` / `.cursorrules` — candidate examples) documenting stack conventions and prohibited patterns.
- **Evidence:** Instruction file path in repository.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ai-assisted-development.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-AID.06 - Note of where AI materially shaped design decisions
- **Tag:** O — Preserves transparency during architecture reviews and client IP audits.
- **Satisfied when:** PR descriptions or ADR notes record where AI tools generated substantial boilerplate or architectural alternatives reviewed by the team.
- **Evidence:** PR description or ADR attribution note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ai-assisted-development.md` (Sec 2). Confidence: `MEDIUM`.
