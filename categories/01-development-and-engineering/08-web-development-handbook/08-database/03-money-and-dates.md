---
title: "Money and Dates"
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

# Money and Dates

## 1. Purpose & Scope
Prevent rounding errors on currency and off-by-one-day bugs across timezones.

## 2. Roles & Handoffs
Backend Developer enforces storage types; Frontend Developer formats per user locale/timezone.

## 3. When It Applies
All projects handling payments, invoices, bookings, or scheduled events.

## 4. Core Standards & Rules
- Store money as integer minor units (e.g., cents) + ISO 4217 currency code, or exact `DECIMAL`/`NUMERIC`—never `FLOAT`/`DOUBLE`.
- Store timestamps in UTC (`timestamptz` / ISO 8601 UTC) and convert to local timezone only at presentation.

## 5. Practical Steps
1. Audit schema columns for `float` money or timezone-naive timestamps.
2. Verify DST and cross-midnight boundary behavior in tests.

## 6. Verification Criteria
- [ ] Zero floating-point columns used for monetary values.
- [ ] All persisted timestamps include timezone/UTC semantics.

## 7. Evidence & Artifacts
- Schema review and unit tests for currency rounding and timezone conversion.

## 8. Common Pitfalls & Open Questions
- Storing local server timestamps without timezone info and migrating servers across regions.
