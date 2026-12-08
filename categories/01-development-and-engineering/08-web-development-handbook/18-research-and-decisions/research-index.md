---
title: "Research & External Standards Index"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./open-questions.md"
---

# Research & External Standards Index

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.** External benchmarks are cited as reference points only, never invented agency SLAs.

| Reference Topic | Source / Standard | Primary Application in This Handbook |
| :--- | :--- | :--- |
| Software Engineering Body of Knowledge | IEEE SWEBOK v4 | `01-standards/`, `04-architecture/` |
| Product Quality Model | ISO/IEC 25010:2023 | `02-requirements/06-non-functional-requirements.md`, `10-testing/` |
| Web & API Security | OWASP Top 10:2025, OWASP API Top 10:2023, OWASP ASVS/WSTG | `09-security/`, `07-implementation/` |
| Accessibility | W3C WCAG 2.2 Level AA | `01-standards/03-accessibility-wcag.md`, `05-design/04-accessibility-in-design.md`, `10-testing/05-accessibility-testing.md` |
| Technical SEO & CWV | Google Search Central & web.dev (Core Web Vitals thresholds May 2025: `LCP <= 2500ms`, `INP <= 200ms`, `CLS <= 0.1` — time-sensitive external benchmarks, not policy) | `01-standards/05-technical-seo.md`, `07-implementation/06-seo-implementation.md`, `15-performance-optimization.md` |
| Software Testing Standards | ISTQB CTFL v4.0, ISO/IEC/IEEE 29119-2/4, DORA | `10-testing/*` |
| Cloud-Native & Config | Twelve-Factor Modern Evolution | `04-architecture/`, `06-setup/` |
| AI Governance & LLM Security | NIST AI RMF 1.0, OWASP Top 10 for LLM Applications 2025 | `07-implementation/16-ai-assisted-coding-rules.md`, `17-ai-features.md` |
| HTTP & API Contracts | IETF RFC 9110 (`400`/`403` invalid webhooks), RFC 9457 (Problem Details), RFC 8594 (`Sunset`), OpenAPI 3.1 | `01-standards/09-api-and-integration-standards.md`, `07-implementation/03-backend-and-apis.md`, `13-webhooks-and-queues.md` |
| Email Authentication | IETF RFC 7208 (SPF), RFC 6376 (DKIM), RFC 7489 (DMARC) | `07-implementation/10-email-and-messaging.md`, `12-release/02-dns-ssl-and-cutover.md` |

> [!WARNING]
> **Secondary Context Notice:** Third-party launch checklists and informal "vibe-coding" security write-ups are treated as **unverified secondary context**, not primary evidence. Always verify rules against the primary standards above or project-specific Legal/Client requirements.
