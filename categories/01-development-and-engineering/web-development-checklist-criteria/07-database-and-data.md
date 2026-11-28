---
title: "Checklist Criteria 07: Database and Data"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../web-development-checklist.md"
  - "../04-engineering-standards/data-databases-and-test-data.md"
  - "../04-engineering-standards/performance-and-capacity.md"
  - "../04-engineering-standards/security-and-privacy-engineering.md"
  - "../03-delivery-lifecycle/12-retirement-and-client-exit.md"
---

# Checklist Criteria 07: Database and Data

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** This document contains proposed background criteria for evaluation. It does not constitute approved agency policy, mandatory instruction, or contractual commitment until formally reviewed and marked with `status: approved`.

---

### W07.01 - Database choice recorded with the reason (relational, document, vector, and so on)
- **Tag:** C:DB
- **Why required:** Choosing a database engine by habit rather than data access patterns leads to painful schema workarounds, missing transactional guarantees, or unnecessary managed-service costs for a small client.
- **Satisfied when:** A short architecture note or ADR in the repository names the chosen database engine(s), states the workload reason (relational integrity, document flexibility, vector similarity, or caching), and is reviewed before schema build begins.
- **Reference values:** none
- **Decide per project:** Database engine and hosting provider per project (Engineering advises; client/Finance approves hosting cost).
- **N/A when:** `DB` flag is not ticked (static site or stateless integration with no persistent database).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Section 2, ADRs); `categories/01-development-and-engineering/open-questions.md` (`ENG-Q16`). Confidence: `REPO`.

### W07.02 - Schema reviewed: keys, relationships, constraints (required, unique, foreign keys), sensible data types
- **Tag:** C:DB
- **Why required:** Missing primary keys, nullable columns on required fields, or omitted foreign-key/unique constraints allow orphan records and duplicate entries to corrupt business state silently.
- **Satisfied when:** Schema definition files (SQL DDL, ORM schema, or ERD) define explicit primary keys, `NOT NULL` / `UNIQUE` constraints, foreign keys (or documented rationale where omitted, such as sharded/NoSQL stores), and non-generic column types, verified by a schema review note or PR approval.
- **Reference values:** none
- **Decide per project:** Specific entity relationships and business uniqueness rules per domain model (Engineering with Product/Client).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/04-experience-and-solution-design.md` (Section 2, "database schema design"); `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Section 3). Confidence: `REPO`.

### W07.03 - Money stored precisely (integer minor units or decimal types, never floating point)
- **Tag:** C:DB
- **Why required:** Binary floating-point types (`FLOAT`, `DOUBLE`, IEEE 754 floats) introduce rounding drift in decimal currency arithmetic, causing penny/paisa mismatches on invoices, tax calculations, and payment gateway reconciliation.
- **Satisfied when:** Every monetary column in the database schema and API payload uses either exact fixed-point decimal types (such as `NUMERIC`/`DECIMAL`) or integer minor units (such as `amount_cents`), verified by schema inspection and automated calculation tests.
- **Reference values:** none
- **Decide per project:** Precision/scale (for example 2 vs. 4 decimal places for unit prices or crypto/FX) and currency representation (Engineering with Finance).
- **N/A when:** `DB` flag is not ticked, or the database stores zero monetary amounts, prices, balances, or invoice totals.
- **Basis:** `GAP: repo is silent` (minor-unit convention `amount_cents` appears as an example in `templates/foundation-document-template.md` Section 10, line 246, but no explicit rule exists in `data-databases-and-test-data.md`). Confidence: `REPO`.

### W07.04 - Timestamps stored in UTC; time zones handled at display
- **Tag:** C:DB
- **Why required:** Storing local server or client timestamps causes Daylight Saving Time bugs, broken sorting across regions, and scheduling errors for foreign clients.
- **Satisfied when:** All database timestamp columns store UTC (`TIMESTAMPTZ` / UTC ISO-8601), API responses serialize timestamps in UTC with explicit offset (`Z`), and frontend formatting converts to the user's or project's configured display time zone, verified by schema and API inspection.
- **Reference values:** none
- **Decide per project:** Default display time zone for single-region clients vs. user-local time zone conversion (Product/Client).
- **N/A when:** `DB` flag is not ticked, or the database stores no date/time values.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Section 3, "ISO 8601 UTC timestamps"); `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Section 4, "UTC ISO-8601 timestamp"). Confidence: `REPO`.

### W07.05 - Indexes added for real query patterns; slow queries checked, including repeated-query (N+1) problems
- **Tag:** C:DB
- **Why required:** Missing indexes on foreign keys or filter columns and ORM N+1 query loops turn fast staging pages into production timeouts once real row counts grow.
- **Satisfied when:** Database indexes exist for all primary filter, sort, and foreign-key lookup paths in production queries, and key list/detail endpoints are verified via query logging or `EXPLAIN` output to execute bounded queries (no per-row N+1 loops).
- **Reference values:** none
- **Decide per project:** Acceptable query latency budget per project risk tier (Engineering).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Section 4, "N+1 Query Explosion" & Section 5, "zero unindexed scans or N+1 queries"). Confidence: `REPO`.

### W07.06 - Multi-step changes wrapped in transactions
- **Tag:** C:DB
- **Why required:** If a multi-step write (such as creating an order and decrementing stock, or debiting a balance and recording a ledger entry) fails halfway without a transaction, the database is left in an inconsistent, corrupted state.
- **Satisfied when:** Code review and integration tests confirm that all multi-table or read-modify-write state mutations execute inside an atomic database transaction (or documented compensating saga where spanning external APIs) that rolls back completely on error.
- **Reference values:** none
- **Decide per project:** none
- **N/A when:** `DB` flag is not ticked, or the application performs only single-record independent writes with no multi-step state invariants.
- **Basis:** `GAP: repo is silent` (`data-databases-and-test-data.md` does not explicitly specify ACID transaction wrapping). Confidence: `UNVERIFIED`.

### W07.07 - Migrations versioned in the repository; no manual changes to the production schema
- **Tag:** C:DB
- **Why required:** Ad-hoc manual SQL edits in production cause staging and production schemas to drift, breaking future automated deployments and making clean environment rebuilds impossible.
- **Satisfied when:** Every schema change exists as a numbered, immutable migration file committed to version control and applied via automated CI/CD or migration runner, with zero manual console DDL edits.
- **Reference values:** none
- **Decide per project:** Migration tool choice (tracked in `data-databases-and-test-data.md` Section 8).
- **N/A when:** `DB` flag is not ticked, or an external SaaS/headless CMS manages the entire schema without custom database migrations.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Section 2, "Version-Controlled Forward & Rollback Migrations"). Confidence: `REPO`.

### W07.08 - Each migration has a rollback plan, rehearsed on a copy before production
- **Tag:** C:DB
- **Why required:** Destructive or table-locking migrations (such as dropping a column or changing a type in place) cannot be reversed mid-outage, turning a bad release into prolonged downtime or data loss.
- **Satisfied when:** Each production migration has either a tested down-migration script or a documented expand-contract/restore rollback procedure, and has been executed against a staging or anonymized copy before running on production.
- **Reference values:** none
- **Decide per project:** Whether CI enforces automated down-migration checks on every PR (`open-questions.md` `ENG-Q07`).
- **N/A when:** `DB` flag is not ticked, or initial greenfield schema creation prior to any live production data existing (though staging rehearsal still applies before launch).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Section 2 & 3, Expand-Contract Pattern); `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Section 2). Confidence: `REPO`.

### W07.09 - Application uses a limited-privilege database user, with separate credentials per environment
- **Tag:** C:DB
- **Why required:** Running the web app as a database superuser (`postgres`/`root`) lets any SQL injection or application bug drop tables or read other databases, while sharing credentials between staging and production risks accidental production wipes.
- **Satisfied when:** Environment configuration shows distinct database usernames/passwords for local, staging, and production, and the runtime application role has only DML permissions (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) on the application schema—no `SUPERUSER` or cluster admin rights.
- **Reference values:** none
- **Decide per project:** Whether schema migrations run under a separate elevated migration role vs. runtime role (Engineering).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Section 2, "Environment isolation"); `categories/01-development-and-engineering/04-engineering-standards/client-constraints-and-enterprise-access.md` (Section 2, Least Privilege). Confidence: `REPO`.

### W07.10 - Database not reachable from the public internet
- **Tag:** C:DB
- **Why required:** Exposing database ports directly on public IP addresses invites automated credential-stuffing, zero-day database engine exploits, and brute-force attacks against client data.
- **Satisfied when:** Network configuration (VPC private subnet, firewall rules, or cloud access allowlist) confirms the database port is unreachable from `0.0.0.0/0`, verified by a port scan or cloud security-group inspection (requiring VPN, bastion, or private VPC peering for admin access).
- **Reference values:** none
- **Decide per project:** Allowed admin access mechanism (bastion, VPN, or temporary IP allowlist for serverless managed DBs).
- **N/A when:** `DB` flag is not ticked, or managed serverless databases that mandate TLS client-certificate/IAM auth over public endpoints where VPC peering is unavailable on the client's chosen plan (must be documented as an exception).
- **Basis:** `GAP: repo is silent` (network isolation of database ports is not explicitly covered in `data-databases-and-test-data.md`). Confidence: `UNVERIFIED`.

### W07.11 - Automated backups on, and a restore tested at least once before launch
- **Tag:** C:DB
- **Why required:** Unverified backup configurations frequently fail silently (wrong permissions, empty dumps, or missing extensions), leaving the team unable to recover client data after accidental deletion or corruption.
- **Satisfied when:** Automated daily snapshots or point-in-time recovery (PITR) are enabled in the hosting console, and a screenshot or log confirms at least one backup was restored into a non-production database and verified readable prior to launch.
- **Reference values:** none
- **Decide per project:** Backup retention window, RPO/RTO targets, and whether ongoing post-launch DR drills are contracted as a billable SOW add-on (`03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` Section 5).
- **N/A when:** `DB` flag is not ticked, or database holds purely ephemeral cache/recomputable data with zero persistence requirements.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Section 2, "Regular Restore Testing"); `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Section 2). Confidence: `REPO`.

### W07.12 - Test and demo data is synthetic or anonymised, never copied from real customers
- **Tag:** C:DB
- **Why required:** Copying production dumps containing real customer emails, names, or tokens onto developer laptops or staging servers violates privacy laws and leaks real user data if staging is compromised or developers send test emails to real customers.
- **Satisfied when:** Seed scripts generate synthetic records (for example via Faker) or run an automated scrubbing/anonymization script before leaving production, and staging/local databases contain zero real customer emails, phone numbers, or secrets.
- **Reference values:** none
- **Decide per project:** Anonymization rules if production structure mirroring is needed (Legal/Security and Engineering).
- **N/A when:** `DB` flag is not ticked, or the database stores only public non-personal catalog content.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Section 2, "Absolute Ban on Production PII in Development"). Confidence: `REPO`.

### W07.13 - Client-owned data can be exported in a usable format
- **Tag:** C:DB
- **Why required:** If a client ends the engagement or switches providers without a working export path, proprietary business records become trapped in vendor formats, causing handover disputes and lock-in friction.
- **Satisfied when:** A documented export command, admin UI export button, or scheduled dump procedure produces client records in an open, standard format (CSV, JSON, or standard SQL dump) and has been tested once.
- **Reference values:** none
- **Decide per project:** Required export format(s) and delivery frequency (Client and Project Delivery).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Section 4, "Export & Asset Handover"); `categories/01-development-and-engineering/02-service-specialties/low-code-and-cms-platforms.md` (Section 2, "Lock-in & Data Export Ownership"). Confidence: `REPO`.

### W07.14 - Personal and sensitive fields identified; only necessary data collected
- **Tag:** C:PII
- **Why required:** Collecting unnecessary personal fields (such as date of birth, full address, or government IDs when not required) increases breach blast radius and violates statutory data-minimization principles.
- **Satisfied when:** Every PII/sensitive column in the schema maps back to a documented business requirement in `W01.07`, and unused optional personal fields are absent from forms and tables.
- **Reference values:** none
- **Decide per project:** Exact list of legally permissible personal fields (Legal in `12-legal-security-and-risk-management` decides; Engineering implements).
- **N/A when:** `PII` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Section 2 & 7); `categories/01-development-and-engineering/open-questions.md` (Section 3.2). Confidence: `REPO`.

### W07.15 - Retention period and deletion process decided with Legal and the client
- **Tag:** C:PII
- **Why required:** Keeping personal data, logs, and inactive accounts indefinitely expands breach exposure and violates statutory storage-limitation requirements.
- **Satisfied when:** A retention schedule is documented per data category (for example user profiles, order records, server logs) with Legal/client sign-off, and automated purge jobs or documented manual deletion steps exist for expired records.
- **Reference values:** none
- **Decide per project:** Specific retention durations and archival vs. purge rules per jurisdiction (owned by Legal in `12-legal-security-and-risk-management` and client; Finance owns tax/billing record retention).
- **N/A when:** `PII` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Section 3 & 7); `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Section 3, Gate G5). Confidence: `REPO`.

### W07.16 - Deleting or exporting a user's data is possible if the law requires it or the client promised it
- **Tag:** C:ACCOUNTS
- **Why required:** Manual database surgery to fulfill a user's GDPR/DPDP access or erasure request risks breaking foreign-key integrity or missing personal data hidden in secondary tables and logs.
- **Satisfied when:** An automated self-service action, admin control, or tested runbook script can export a user's personal records and erase or anonymize them without breaking referential integrity (while preserving legally required financial ledger rows as instructed by Legal/Finance).
- **Reference values:** none
- **Decide per project:** Scope of erasure vs. anonymization (including backup/audit log rules, owned by Legal in `12-legal-security-and-risk-management`).
- **N/A when:** `ACCOUNTS` flag is not ticked and `PII` flag is not ticked (or Legal confirms no statutory/contractual erasure or export obligation applies).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Section 2, "Privacy Implementation (GDPR & DPDP Act)"). Confidence: `REPO`.

### W07.17 - Tenant separation enforced and tested (no cross-tenant reads or writes)
- **Tag:** C:MULTITENANT
- **Why required:** A single missing tenant filter (`WHERE tenant_id = ?`) or misconfigured Row-Level Security policy in a multi-tenant system exposes one customer's private data to another customer.
- **Satisfied when:** Tenant isolation is enforced at the data layer (separate DBs/schemas, or RLS/query-scoped `tenant_id` middleware), and automated integration tests attempt cross-tenant `GET`, `POST`, `PATCH`, and `DELETE` requests using Tenant A's credentials against Tenant B's IDs and confirm all fail with HTTP 403/404.
- **Reference values:** none
- **Decide per project:** Isolation model (separate DBs vs. schema-per-tenant vs. shared DB with RLS, tracked in `data-databases-and-test-data.md` Section 8).
- **N/A when:** `MULTITENANT` flag is not ticked (single-tenant dedicated system).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Section 2, "Strict Multi-Client Data Isolation" & Section 5). Confidence: `REPO`.

### W07.18 - Concurrency handling (for example optimistic locking) where simultaneous edits are likely
- **Tag:** O
- **Why worth doing:** Prevents lost updates and overselling when two admins or customers modify the same record (such as stock counts or booking slots) simultaneously.
- **Do it when:** High-concurrency booking, inventory (`SHOP`), collaborative editing, or financial balance workflows.
- **Satisfied when:** Concurrent modification tests verify that simultaneous updates use atomic increments, row locks (`SELECT ... FOR UPDATE`), or version-column checks rather than blind last-write-wins overwrites.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Section 2, "Inventory Concurrency & Race Condition Protection"). Confidence: `REPO`.

### W07.19 - Soft delete versus hard delete decided per table
- **Tag:** O
- **Why worth doing:** Prevents accidental permanent data loss on user mistakes while avoiding broken foreign keys or GDPR non-compliance from unpurged "soft-deleted" PII.
- **Do it when:** Systems with admin-managed records, audit needs, or user accounts under privacy laws (`PII`).
- **Satisfied when:** Schema documentation marks each core entity as hard-delete or soft-delete (`deleted_at`), with a purge rule for soft-deleted PII.
- **Basis:** `GAP: repo is silent`. Confidence: `UNVERIFIED`.

### W07.20 - Audit trail for sensitive changes
- **Tag:** O
- **Why worth doing:** Enables forensic diagnosis and accountability when permissions, prices, payouts, or critical settings are altered.
- **Do it when:** Financial (`PAY`), multi-user admin (`ACCOUNTS`), or compliance-sensitive Tier 2/3 systems.
- **Satisfied when:** State changes to designated sensitive tables write an append-only audit entry recording actor ID, timestamp (UTC), action, and before/after values.
- **Basis:** `GAP: repo is silent` (only referenced as a pending sub-item in `coverage-gap-register.md` GAP-25). Confidence: `UNVERIFIED`.

### W07.21 - Extra encryption for especially sensitive columns
- **Tag:** O
- **Why worth doing:** Limits exposure of ultra-sensitive values (such as OAuth refresh tokens, government IDs, or API secrets) even if a database backup or read-only replica is compromised.
- **Do it when:** Storing third-party OAuth tokens, tax IDs, or regulated secrets inside application database columns.
- **Satisfied when:** Sensitive columns are encrypted at the application layer (authenticated encryption such as AES-256-GCM or KMS envelope encryption) before database write, with keys stored outside the database.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Section 2, "Cryptographic Baseline"). Confidence: `REPO`.

### W07.22 - Connection pooling and query timeouts tuned
- **Tag:** O
- **Why worth doing:** Prevents serverless function spikes or hung queries from exhausting database connection limits and taking down the entire application.
- **Do it when:** Serverless/edge deployments (Vercel, Lambda, Cloud Run) or high-traffic APIs backed by PostgreSQL/MySQL.
- **Satisfied when:** Connection pooler limits (`max_connections` / PgBouncer) and statement timeouts (`statement_timeout`) are explicitly configured in environment/DB config and verified under load.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Section 3, "Database Query Throttling & Pooling"); `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Section 2). Confidence: `REPO`.
