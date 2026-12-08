---
title: "Monitoring and Alerting"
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

# Monitoring and Alerting

## 1. Purpose & Scope
Know about outages before the client calls.

## 2. Roles & Handoffs
Ops / Tech Lead configures monitors and alert channels.

## 3. When It Applies
All live sites and web apps.

## 4. Core Standards & Rules
- Monitor primary domain uptime and critical health endpoints.
- Route alerts to an actively monitored team channel.

## 5. Practical Steps
1. Configure uptime + SSL expiry monitors.
2. Test alert delivery.

## 6. Verification Criteria
- [ ] Uptime and SSL expiry monitors active and alert delivery verified.

## 7. Evidence & Artifacts
- Monitor dashboard configuration.

## 8. Common Pitfalls & Open Questions
- Sending alerts to an unmonitored email alias.
