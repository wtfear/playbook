---
title: "Module: Third-Party Integrations (MOD-INT)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
  - "../../02-service-specialties/backend-apis-and-integrations.md"
---

# Module: Third-Party Integrations (`MOD-INT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `INTEGRATIONS` flag is active.

## Third-Party Integrations

Verifies vendor inventory, client account/billing ownership, least-privilege API keys, sandbox testing, rate-limit handling, failure modes, Legal DPA/ToS review, exit paths, and outage monitoring. Prevents account stranding, silent integration failures, and unapproved data transfers.

**Source playbooks:** [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 2–3), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2–3), [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 2–3).

- [ ] **C:INTEGRATIONS** `MOD-INT.01` Each service listed with purpose, account owner (client or agency), cost, and plan limits - [criteria](../criteria/mod-int.md#mod-int01)
- [ ] **C:INTEGRATIONS** `MOD-INT.02` API keys stored as secrets, with the narrowest permissions the provider allows - [criteria](../criteria/mod-int.md#mod-int02)
- [ ] **C:INTEGRATIONS** `MOD-INT.03` Tested in the provider's sandbox before production keys are used - [criteria](../criteria/mod-int.md#mod-int03)
- [ ] **C:INTEGRATIONS** `MOD-INT.04` Rate limits and quotas handled - [criteria](../criteria/mod-int.md#mod-int04)
- [ ] **C:INTEGRATIONS** `MOD-INT.05` Failure behaviour defined and tested - [criteria](../criteria/mod-int.md#mod-int05)
- [ ] **C:INTEGRATIONS** `MOD-INT.06` Terms of service and data-processing effects checked (Legal decides acceptability) - [criteria](../criteria/mod-int.md#mod-int06)
- [ ] **C:INTEGRATIONS** `MOD-INT.07` Where personal data is sent, the provider's data location and retention understood - [criteria](../criteria/mod-int.md#mod-int07)
- [ ] **C:INTEGRATIONS** `MOD-INT.08` Exit path known: how to replace the provider or export from it - [criteria](../criteria/mod-int.md#mod-int08)
- [ ] **C:INTEGRATIONS** `MOD-INT.09` Renewal dates and billing owner recorded - [criteria](../criteria/mod-int.md#mod-int09)
- [ ] **C:INTEGRATIONS** `MOD-INT.10` Third-party outages and quota alerts monitored - [criteria](../criteria/mod-int.md#mod-int10)
- [ ] **O** `MOD-INT.11` Wrapper layer around each provider so replacing one stays contained - [criteria](../criteria/mod-int.md#mod-int11)
- [ ] **O** `MOD-INT.12` Monitoring of integration error rates - [criteria](../criteria/mod-int.md#mod-int12)
