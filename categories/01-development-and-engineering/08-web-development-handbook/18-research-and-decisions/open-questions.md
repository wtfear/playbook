---
title: "Open Engineering & Policy Questions"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./research-index.md"
---

# Open Engineering & Policy Questions

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.** Items marked `[Pending Founder Decision]` across the handbook depend on resolving the questions below.

| ID | Domain | Open Question | Owner / Handoff | Status |
| :--- | :--- | :--- | :--- | :---: |
| **ENG-Q01** | Stack Selection | Default backend/frontend languages and frameworks (candidate examples: TypeScript/Next.js, Python/FastAPI) | Founders & Eng Leads | Open |
| **ENG-Q02** | Cloud Ownership | Default client-owned vs. agency-managed cloud/domain billing policy | Founders, Finance, Legal | Open |
| **ENG-Q03** | Code Review Floor | Mandatory peer review standard across the 20-member team + rare solo-task fallback | Eng Leads | Open |
| **ENG-Q04** | Warranty Terms | Standard post-launch defect warranty window before retainer transition | Sales & Project Delivery | Open |
| **ENG-Q05** | Takeover Liability | Legal waiver and baseline assessment requirement for inherited codebases | Legal & Sales | Open |
| **ENG-Q06** | AI Code Tools | Approved zero-data-retention AI coding tiers and client disclosure rules | Legal & Eng Leads | Open |
| **ENG-Q08** | On-Call & Support | Staffing, rotation, and compensation for after-hours retainer support | People, Sales, Delivery | Open |
| **ENG-Q15** | CMS Rubric | Criteria for headless CMS vs. monolithic CMS selection | Eng Leads | Open |
| **ENG-Q16** | Vector DB | Embedded (`pgvector`) vs. managed vector stores for `AI` RAG features | Eng Leads | Open |
| **ENG-Q17** | Email Provider | Recommended transactional ESP (candidate examples: Postmark, Resend, AWS SES) | Eng Leads | Open |
| **ENG-Q18** | Staging Isolation | Mandatory logical/physical isolation across distinct client staging builds | Eng Leads | Open |
| **ENG-Q19** | AI Tool Guardrails | Read-only DB roles, sandboxes, and HITL gates for AI agents | Eng Leads & Legal | Open |
| **ENG-Q20** | Bus-Factor Floor | Solo-developer continuity: mandatory daily remote push + shared agency secret vault | Eng Leads & Ops | Open |
| **ENG-Q21** | AI Spend Caps | Hard monthly spend ceilings on third-party AI dashboards | Finance & Eng Leads | Open |
| **ENG-Q22** | Contractor Access | Org-managed seats, enforced 2FA, and same-day offboarding audit cadence | People & Legal | Open |

## Additional Web Checklist Open Decisions (Unanswered)

- **Default Stack, Hosting & ID Mapping:** Default agency stack and hosting model (Founders), and how any legacy section-numbered checklist maps to `WEB-XXX.NN` IDs.
- **Per-Project Operational Targets:** Load profile, availability/recovery targets (`RPO`/`RTO`), vulnerability fix timelines, access-review schedule, and backup restore test schedule (recorded per project in the project decisions table).
- **Legal & Compliance Rules:** Consent rules, applicable accessibility regulations, breach-notification timelines, data retention periods, and business identity details on public pages (Legal decides).
- **Tag Acceptance:** Whether the proposed `M`, `C:FLAG`, and `O` assignments across all `384` `WEB-*` items are accepted as drafted.
- **Independent Review:** Independent red-team review of the complete `384`-item web checklist and comparison against full third-party launch checklists.
