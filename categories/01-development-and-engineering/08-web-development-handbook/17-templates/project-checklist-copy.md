---
title: "Template: Project Checklist Copy"
document_type: template
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../00-start-here/project-profile-and-flags.md"
  - "../16-project-variants/README.md"
  - "../19-go-live-gate/all-mandatory-items.md"
  - "../19-go-live-gate/completion-summary-template.md"
---

# Project Verification Checklist (Copy Per Project)

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.** Copy this template into each client project; never tick the master handbook copy.

- **Project Name:** `________________________`
- **Client:** `________________________`
- **Repository / Staging URL:** `________________________`

## 1. Project Risk Tier Selector

- [ ] **Tier 1 — Lightweight** (brochure/marketing sites, simple static portals, low-risk PoCs)
- [ ] **Tier 2 — Standard** (production web apps, CMS builds, e-commerce stores, B2B SaaS, active APIs)
- [ ] **Tier 3 — High-Risk / Enterprise** (regulated data, multi-tenant SaaS, high-volume payments, autonomous AI)

## 2. Project Decisions Table (Fill Per Project — Never Invent Defaults)

| Decision Area | Project-Specific Value / Rule | Decision Owner | Record / Link |
| :--- | :--- | :--- | :--- |
| **Load Profile & Peak Traffic** | | | |
| **Availability & Recovery Targets (`RPO` / `RTO`)** | | | |
| **Vulnerability Fix Timelines** | | | |
| **Access-Review Schedule** | | | |
| **Backup Restore Test Schedule** | | | |
| **Legal, Consent, Retention & Privacy Rules** | | | |

## 3. Project Flags (Tick All That Apply — 20 Flags)

- [ ] `SHOP` — Sells products (catalogue, cart, orders)
- [ ] `PAY` — Takes online payments
- [ ] `ACCOUNTS` — User accounts or any login (including admin)
- [ ] `DB` — Project owns a database
- [ ] `CMS` — Client edits content through a CMS
- [ ] `UPLOADS` — Users or admins upload files
- [ ] `PII` — Collects or stores personal data (forms, accounts, analytics IDs)
- [ ] `SEO` — Search visibility matters on public pages
- [ ] `MIGRATION` — Replaces or migrates an existing live site
- [ ] `MULTILANG` — Several languages, regions, or currencies
- [ ] `INTEGRATIONS` — Uses third-party APIs beyond basic analytics
- [ ] `EMAIL` — Sends transactional email, SMS, or WhatsApp
- [ ] `MULTITENANT` — Serves several organizations from one system
- [ ] `PUBLICAPI` — Exposes an API to external/mobile/partner consumers
- [ ] `AI` — Includes AI/LLM features (chat, RAG, agents)
- [ ] `CONVERSION` — Lead generation, bookings, or high-converting funnel tracking
- [ ] `BAAS` — Uses Backend-as-a-Service (e.g., Supabase, Firebase) with client-facing SDK/RLS rules
- [ ] `AIGEN` — Site built or generated with an AI website/app builder
- [ ] `HIGHTRAFFIC` — Expects traffic spikes, launches, or high concurrency
- [ ] `REGULATED` — Handles regulated data (e.g., healthcare, finance, strict GDPR/PCI scopes)

## 4. Applicable Variant Overlays

- [Brochure or Marketing Site](../16-project-variants/brochure-or-marketing-site.md)
- [E-Commerce Store](../16-project-variants/ecommerce-store.md)
- [Web App or SaaS](../16-project-variants/web-app-or-saas.md)
- [CMS and Platform Sites](../16-project-variants/cms-and-platform-sites.md)
- [Redesign or Migration](../16-project-variants/redesign-or-migration.md)
- [AI-Generated or BaaS Site](../16-project-variants/ai-generated-or-baas-site.md)

## 5. Active Gate & Completion Links

- **Master Roll-Up Checkbook:** [`19-go-live-gate/all-mandatory-items.md`](../19-go-live-gate/all-mandatory-items.md)
- **Completion Summary & Sign-Off:** [`19-go-live-gate/completion-summary-template.md`](../19-go-live-gate/completion-summary-template.md)
