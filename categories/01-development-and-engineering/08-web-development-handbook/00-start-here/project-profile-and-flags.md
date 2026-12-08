---
title: "Project Profile, Risk Tiers and Flags"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./how-to-use.md"
  - "../16-project-variants/README.md"
  - "../19-go-live-gate/all-mandatory-items.md"
---

# Project Profile, Risk Tiers and Flags

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

## 1. Risk Tiers (20-Member Agency Tailoring)

| Tier | Typical Projects | How Checklist Gates Apply |
| :--- | :--- | :--- |
| **Tier 1 — Lightweight** | Brochure/marketing sites, simple static portals, low-risk PoCs | Baseline `CORE` security, validation, hosting, env, release, and `WEB` essentials apply; heavy planning/ops sections downgrade to `O` (skip without `N/A` paperwork). |
| **Tier 2 — Standard** | Production web apps, CMS builds, e-commerce stores, B2B SaaS (`S1`–`S2`), active APIs | All `M` items and active `C:FLAG` items apply with peer review and staging QA. |
| **Tier 3 — High-Risk / Enterprise** | Regulated data, multi-tenant `S3` SaaS, high-volume payments, autonomous AI | All `M` + active `C:FLAG` + elevated security, threat-modeling, and recovery checks apply. |

## 2. Project Flags (Global, Non-Colliding)

| Flag | Meaning | Primary Sections Activated |
| :--- | :--- | :--- |
| `SHOP` | Sells products (catalogue, cart, orders) | `07-implementation/09-ecommerce-catalogue-and-orders.md` |
| `PAY` | Takes online payments | `07-implementation/08-payments-and-checkout.md` |
| `ACCOUNTS` | User accounts or any login (including admin) | `07-implementation/04-authentication-and-authorization.md` |
| `DB` | Project owns a database | `08-database/*` |
| `CMS` | Client edits content through a CMS | `07-implementation/05-cms-and-content.md` |
| `UPLOADS` | Users or admins upload files | `07-implementation/11-file-uploads.md` |
| `PII` | Collects or stores personal data (forms, accounts, analytics IDs) | `02-requirements/07-data-and-privacy-intake.md`, `07-implementation/07-analytics-and-consent.md`, `09-security/10-privacy-and-dsar.md` |
| `SEO` | Search visibility matters on public pages | `01-standards/05-technical-seo.md`, `07-implementation/06-seo-implementation.md` |
| `MIGRATION` | Replaces or migrates an existing live site | `02-requirements/10-existing-site-audit.md`, `12-release/02-dns-ssl-and-cutover.md` |
| `MULTILANG` | Several languages, regions, or currencies | `07-implementation/14-i18n-and-localization.md` |
| `INTEGRATIONS` | Uses third-party APIs beyond basic analytics | `07-implementation/12-third-party-integrations.md`, `13-webhooks-and-queues.md` |
| `EMAIL` | Sends transactional email, SMS, or WhatsApp | `07-implementation/10-email-and-messaging.md` |
| `MULTITENANT` | Serves several organizations from one system | `04-architecture/05-auth-and-tenancy-model.md`, `08-database/09-multi-tenant-data.md` |
| `PUBLICAPI` | Exposes an API to external/mobile/partner consumers | `07-implementation/03-backend-and-apis.md` |
| `AI` | Includes AI/LLM features (chat, RAG, agents) | `07-implementation/17-ai-features.md` |
| `CONVERSION` | Lead generation, bookings, or high-converting funnel tracking | `02-requirements/02-business-goals-and-kpis.md`, `07-implementation/07-analytics-and-consent.md` |
| `BAAS` | Uses Backend-as-a-Service (e.g., Supabase, Firebase) with client-facing SDK/RLS rules | `08-database/02-schema-and-constraints.md`, `09-security/02-owasp-top-10-review.md`, `16-project-variants/ai-generated-or-baas-site.md` |
| `AIGEN` | Site built or generated with an AI website/app builder | `07-implementation/16-ai-assisted-coding-rules.md`, `16-project-variants/ai-generated-or-baas-site.md` |
| `HIGHTRAFFIC` | Expects traffic spikes, launches, or high concurrency | `07-implementation/15-performance-optimization.md`, `10-testing/06-performance-and-load-testing.md` |
| `REGULATED` | Handles regulated data (e.g., healthcare, finance, strict GDPR/PCI scopes) | `02-requirements/06-non-functional-requirements.md`, `09-security/10-privacy-and-dsar.md` |
