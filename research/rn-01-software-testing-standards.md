---
title: "Research Note: Software Testing Standards and Methodologies"
document_type: research-note
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../categories/01-development-and-engineering/07-verification-checklists/testing/README.md"
  - "../categories/01-development-and-engineering/07-verification-checklists/testing/testing-reference.md"
  - "../categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md"
  - "./rn-01-iso-25010-software-quality.md"
  - "./rn-01-owasp-llm-top-10.md"
  - "./rn-01-nist-ai-rmf-governance.md"
---

# Research Note: Software Testing Standards and Methodologies

> [!NOTE]
> A Research Note records external evidence, observations, benchmark sources, and candidate practices. **Informs a decision; not policy.** It does NOT represent approved agency policy or binding operational instructions.

## 1. Objective and Research Questions

How should our agency structure a complete, non-overlapping testing taxonomy and verification checklist family grounded in recognized international standards rather than ad-hoc lists?
- Question 1: How do recognized standards separate test levels, quality attributes, change-related purposes, and test design techniques?
- Question 2: Which primary security, accessibility, performance, AI, and pipeline-automation testing standards apply to our service specialties?

## 2. External Sources and Evidence Examined

1. **ISTQB Certified Tester Foundation Level (CTFL) v4.0 Syllabus** — International Software Testing Qualifications Board (`https://www.istqb.org/`, accessed 2026-11-28).
   - *Summary:* Separates **Test Levels** (Component/Unit, Integration, System, Acceptance), **Test Types** (Functional, Non-Functional, White-Box, Black-Box), **Static Testing** (Reviews, Static Analysis, Ch. 3), and **Change-Related Testing** (Confirmation/Re-testing and Regression, Ch. 2).
2. **ISO/IEC 25010:2023** — *Product Quality Model* (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28).
   - *Summary:* Current second edition defining 9 quality characteristics: Functional Suitability, Performance Efficiency, Compatibility, Interaction Capability *(formerly Usability)*, Reliability, Security, Maintainability, Flexibility *(formerly Portability)*, and Safety *(new in 2023)*.
3. **ISO/IEC/IEEE 29119-2 & 29119-4** — *Software Testing Processes and Test Techniques* (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28).
   - *Summary:* Part 2 defines Organizational, Test Management, and Dynamic Test Processes; Part 4 defines specification-based (Equivalence Partitioning, Boundary Value Analysis, State Transition, Decision Table), structure-based, and experience-based test design techniques.
4. **OWASP WSTG v4.2, ASVS, MASTG/MASVS, and LLM Top 10:2025** — OWASP Foundation (`https://owasp.org/`, `https://mas.owasp.org/MASVS/`, accessed 2026-11-28).
   - *Summary:* ASVS (`V1`–`V14`, Levels 1–3) and MASVS (8 categories) define *what* controls to verify; WSTG v4.2 (`INFO`, `CONF`, `IDNT`, `ATHN`, `ATHZ`, `SESS`, `VAL`, `ERR`, `CRYP`, `BUSL`, `CLNT`, `API`) and MASTG define *how* to test them; LLM Top 10:2025 covers `LLM01`–`LLM10`.
5. **NIST SP 800-115 & NIST SP 800-218 (SSDF v1.1 `PW.7`, `PW.8`) & NIST AI RMF 1.0** — National Institute of Standards and Technology (`https://csrc.nist.gov/`, `https://www.nist.gov/itl/ai-risk-management-framework`, accessed 2026-11-28).
   - *Summary:* SSDF `PW.7` (human code review + SAST) and `PW.8` (executable code testing: DAST, fuzzing, SCA, pen testing) align with SP 800-115 assessment phases; AI RMF `MEASURE` governs empirical AI evaluation.
6. **W3C WCAG 2.2 & WCAG-EM** — World Wide Web Consortium (`https://www.w3.org/TR/WCAG22/`, `https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/`, accessed 2026-11-28).
   - *Summary:* WCAG-EM defines a 5-step repeatable evaluation methodology (Define Scope, Explore, Representative Sample, Evaluate Sample with automated + manual/AT checks, Report Findings).
7. **web.dev Core Web Vitals** (`https://web.dev/articles/vitals`, Google, accessed 2026-11-28 — time-sensitive): `LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` at 75th percentile.
8. **DORA Research & Google SRE** (`https://dora.dev/`, `https://sre.google/`, Google, accessed 2026-11-28): Continuous automated testing in CI/CD reduces Change Failure Rate; Google SRE uses progressive delivery / canarying with automated SLO rollback to catch live-traffic issues pre-production cannot replicate.

## 3. Evaluation for Our Agency Context

- **Relevance to a 20-Member Agency:** Separating levels, quality attributes, purposes, techniques, and domain checks eliminates duplicate items across web, mobile, SaaS, AI, and automation checklists while keeping test effort proportional to project risk.
- **Trade-offs & Pitfalls:** Full ISO 29119 documentation templates or OWASP ASVS Level 3 audits are too heavy for low-risk MVPs; risk-based tailoring (`project-risk-and-tailoring.md`) scales rigor to project impact.

## 4. Recommended Next Steps

- Informs a decision; not policy.
- Use this taxonomy as the reference basis for `categories/01-development-and-engineering/07-verification-checklists/testing/`.
