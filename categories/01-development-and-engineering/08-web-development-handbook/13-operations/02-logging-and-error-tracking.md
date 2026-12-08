---
title: "Logging and Error Tracking"
document_type: topic
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "./README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# Logging and Error Tracking

## 1. Purpose & Scope
Triage and fix live errors rapidly with source maps and correlation IDs.

## 2. Roles & Handoffs
Developers instrument logging/error tracking; Ops/Support triages alerts.

## 3. When It Applies
All hosted apps and dynamic sites.

## 4. Core Standards & Rules
- Upload source maps (privately) for minified frontend apps where supported.
- Scrub PII and secrets from error events and logs.

## 5. Practical Steps
1. Verify production environment tag and release version in error tracker.
2. Review new error spikes weekly or on alert.

## 6. Verification Criteria
- [ ] Error tracking active in production with scrubbed PII.

## 7. Evidence & Artifacts
- Error tracker project configuration.

## 8. Common Pitfalls & Open Questions
- Publishing `.map` source-map files publicly in production bundles when unintended.

## Verification Checkbook (`WEB-OBS` — 15 items)

- [ ] **M** `WEB-OBS.01` Uptime monitoring with alerts that reach a real person. *Verify:* take the site down in staging and see the alert.
- [ ] **M** `WEB-OBS.02` Error tracking tagged by release. *Verify:* force an error.
- [ ] **M** `WEB-OBS.03` Structured logs with request correlation IDs. *Verify:* trace one request.
- [ ] **M** `WEB-OBS.04` Log retention and access limits set. *Verify:* settings.
- [ ] **M** `WEB-OBS.05` Metrics for traffic, errors, and response time on key functions. *Verify:* dashboard.
- [ ] **M** `WEB-OBS.06` Every alert links to a short runbook. *Verify:* alert list.
- [ ] **M** `WEB-OBS.07` Alert recipients and escalation contacts written down. *Verify:* contact list.
- [ ] **M** `WEB-OBS.08` Alerts for certificate and domain expiry, disk space, and failed jobs. *Verify:* alert list.
- [ ] **M** `WEB-OBS.09` Automated checks of the critical user journeys in production. *Verify:* check results.
- [ ] **M** `WEB-OBS.10` Defined availability and speed targets, with a way to measure them. *Verify:* measurement report.
- [ ] **C:INTEGRATIONS** `WEB-OBS.11` Third-party outages and quota alerts monitored. *Verify:* alert list.
- [ ] **C:ACCOUNTS** `WEB-OBS.12` Security events logged (sign-ins, permission changes, admin actions) with abuse alerts. *Verify:* log sample.
- [ ] **O** `WEB-OBS.13` Status page for clients. *Verify:* page.
- [ ] **O** `WEB-OBS.14` Request tracing across services. *Verify:* trace sample.
- [ ] **O** `WEB-OBS.15` Cost and usage dashboards with budget alerts. *Verify:* dashboard.
