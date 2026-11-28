---
title: "Criteria: Database and Data Module (MOD-DB)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/database-and-data.md"
  - "../../04-engineering-standards/data-databases-and-test-data.md"
  - "../../04-engineering-standards/performance-and-capacity.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../03-delivery-lifecycle/12-retirement-and-client-exit.md"
---

# Criteria: Database and Data (`MOD-DB`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed background criteria for `MOD-DB.01`–`MOD-DB.21`. Not approved agency policy until marked `status: approved`.

---

### MOD-DB.01 - Database choice recorded with the reason (relational, document, vector, and so on)
- **Tag:** C:DB — Only applies when the project has its own database.
- **Why required:** Choosing a database engine by habit rather than data access patterns leads to painful schema workarounds, missing transactional guarantees, or unnecessary managed-service costs for a small client.
- **Satisfied when:** A short architecture note or ADR in the repository names the chosen database engine(s), states the workload reason (relational integrity, document flexibility, vector similarity, or caching), and is reviewed before schema build begins.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** none
- **Decide per project:** Database engine and hosting provider per project (Development advises; client/Finance approves hosting cost).
- **N/A when:** `DB` flag is not ticked (static site or stateless integration with no persistent database).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Sec 2, ADRs); `open-questions.md` (`ENG-Q16`). Confidence: `REPO`.

### MOD-DB.02 - Schema reviewed: keys, relationships, constraints (required, unique, foreign keys), and explicit column data types
- **Tag:** C:DB — Prevents structural data corruption in any custom database.
- **Why required:** Missing primary keys, nullable columns on required fields, or omitted foreign-key/unique constraints allow orphan records and duplicate entries to corrupt business state silently.
- **Satisfied when:** Schema definition files (SQL DDL, ORM schema, or ERD) define explicit primary keys, `NOT NULL` / `UNIQUE` constraints, foreign keys (or documented rationale where omitted, such as sharded/NoSQL stores), and non-generic column types, verified by a schema review note or PR approval.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** none
- **Decide per project:** Specific entity relationships and business uniqueness rules per domain model (Development with Product/Client).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/04-experience-and-solution-design.md` (Sec 2, "database schema design"); `data-databases-and-test-data.md` (Sec 3). Confidence: `REPO`.

### MOD-DB.03 - Money stored precisely (integer minor units or decimal types, never floating point)
- **Tag:** C:DB — Prevents penny/paisa rounding drift in any DB storing currency.
- **Why required:** Binary floating-point types (`FLOAT`, `DOUBLE`, IEEE 754 floats) introduce rounding drift in decimal currency arithmetic, causing penny/paisa mismatches on invoices, tax calculations, and payment gateway reconciliation.
- **Satisfied when:** Every monetary column in the database schema and API payload uses either exact fixed-point decimal types (such as `NUMERIC`/`DECIMAL`) or integer minor units (such as `amount_cents`), verified by schema inspection and automated calculation tests.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Precision/scale (for example 2 vs. 4 decimal places for unit prices or crypto/FX) and currency representation (Development with Finance).
- **N/A when:** `DB` flag is not ticked, or the database stores zero monetary amounts, prices, balances, or invoice totals.
- **Basis:** `GAP: repo is silent` (minor-unit convention `amount_cents` appears as an example in `templates/foundation-document-template.md` Sec 10, line 246, but no explicit rule exists in `data-databases-and-test-data.md`). Confidence: `REPO`.

### MOD-DB.04 - Timestamps stored in UTC; time zones handled at display
- **Tag:** C:DB — Eliminates Daylight Saving Time and multi-region scheduling bugs.
- **Why required:** Storing local server or client timestamps causes Daylight Saving Time bugs, broken sorting across regions, and scheduling errors for foreign clients.
- **Satisfied when:** All database timestamp columns store UTC (`TIMESTAMPTZ` / UTC ISO-8601), API responses serialize timestamps in UTC with explicit offset (`Z`), and frontend formatting converts to the user's or project's configured display time zone, verified by schema and API inspection.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Default display time zone for single-region clients vs. user-local time zone conversion (Product/Client).
- **N/A when:** `DB` flag is not ticked, or the database stores no date/time values.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3, "ISO 8601 UTC timestamps"); `observability-and-operational-readiness.md` (Sec 4, "UTC ISO-8601 timestamp"). Confidence: `REPO`.

### MOD-DB.05 - Indexes added for real query patterns; slow queries checked, including repeated-query (N+1) problems
- **Tag:** C:DB — Prevents production database timeouts as row counts grow.
- **Why required:** Missing indexes on foreign keys or filter columns and ORM N+1 query loops turn fast staging pages into production timeouts once real row counts grow.
- **Satisfied when:** Database indexes exist for all primary filter, sort, and foreign-key lookup paths in production queries, and key list/detail endpoints are verified via query logging or `EXPLAIN` output to execute bounded queries (no per-row N+1 loops).
- **Evidence:** Monitoring/alert configuration or staging telemetry/log screenshot.
- **Reference values:** none
- **Decide per project:** Acceptable query latency budget per project risk tier (Development).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 4, "N+1 Query Explosion" & Sec 5, "zero unindexed scans or N+1 queries"). Confidence: `REPO`.

### MOD-DB.06 - Multi-step changes wrapped in transactions
- **Tag:** C:DB — Prevents partial-write data corruption on mid-operation failure.
- **Why required:** If a multi-step write (such as creating an order and decrementing stock, or debiting a balance and recording a ledger entry) fails halfway without a transaction, the database is left in an inconsistent, corrupted state.
- **Satisfied when:** Code review and integration tests confirm that all multi-table or read-modify-write state mutations execute inside an atomic database transaction (or documented compensating saga where spanning external APIs) that rolls back completely on error.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** none
- **N/A when:** `DB` flag is not ticked, or the application performs only single-record independent writes with no multi-step state invariants.
- **Basis:** `GAP: repo is silent` (`data-databases-and-test-data.md` does not explicitly specify ACID transaction wrapping). Confidence: `UNVERIFIED`.

### MOD-DB.07 - Migrations versioned in the repository; no manual changes to the production schema
- **Tag:** C:DB — Prevents staging/production schema drift and broken automated deploys.
- **Why required:** Ad-hoc manual SQL edits in production cause staging and production schemas to drift, breaking future automated deployments and making clean environment rebuilds impossible.
- **Satisfied when:** Every schema change exists as a numbered, immutable migration file committed to version control and applied via automated CI/CD or migration runner, with zero manual console DDL edits.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Migration tool choice (tracked in `data-databases-and-test-data.md` Sec 8, Development).
- **N/A when:** `DB` flag is not ticked, or an external SaaS/headless CMS manages the entire schema without custom database migrations.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2, "Version-Controlled Forward & Rollback Migrations"). Confidence: `REPO`.

### MOD-DB.08 - Each migration has a rollback plan, rehearsed on a copy before production
- **Tag:** C:DB — Prevents irreversible table locks or unrecoverable outages on bad releases.
- **Why required:** Destructive or table-locking migrations (such as dropping a column or changing a type in place) cannot be reversed mid-outage, turning a bad release into prolonged downtime or data loss.
- **Satisfied when:** Each production migration has either a tested down-migration script or a documented expand-contract/restore rollback procedure, and has been executed against a staging or anonymized copy before running on production.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** none
- **Decide per project:** Whether CI enforces automated down-migration checks on every PR (`open-questions.md` `ENG-Q07`, Development).
- **N/A when:** `DB` flag is not ticked, or initial greenfield schema creation prior to any live production data existing (staging rehearsal still applies before launch).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2 & 3, Expand-Contract Pattern); `09-release-readiness-and-deployment.md` (Sec 2). Confidence: `REPO`.

### MOD-DB.09 - Application uses a limited-privilege database user, with separate credentials per environment
- **Tag:** C:DB — Limits SQL injection blast radius and prevents staging-to-production wipes.
- **Why required:** Running the web app as a database superuser (`postgres`/`root`) lets any SQL injection or application bug drop tables or read other databases, while sharing credentials between staging and production risks accidental production wipes.
- **Satisfied when:** Environment configuration shows distinct database usernames/passwords for local, staging, and production, and the runtime application role has only DML permissions (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) on the application schema—no `SUPERUSER` or cluster admin rights.
- **Evidence:** Database schema/migration file and PR review or query-plan verification.
- **Reference values:** none
- **Decide per project:** Whether schema migrations run under a separate elevated migration role vs. runtime role (Development).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2, "Environment isolation"); `client-constraints-and-enterprise-access.md` (Sec 2, Least Privilege). Confidence: `REPO`.

### MOD-DB.10 - Database not reachable from the public internet
- **Tag:** C:DB — Blocks direct external brute-force and DB engine exploits.
- **Why required:** Exposing database ports directly on public IP addresses invites automated credential-stuffing, zero-day database engine exploits, and brute-force attacks against client data.
- **Satisfied when:** Network configuration (VPC private subnet, firewall rules, or cloud access allowlist) confirms the database port is unreachable from `0.0.0.0/0`, verified by a port scan or cloud security-group inspection (requiring VPN, bastion, or private VPC peering for admin access).
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Reference values:** none
- **Decide per project:** Allowed admin access mechanism (bastion, VPN, or temporary IP allowlist for serverless managed DBs; Development).
- **N/A when:** `DB` flag is not ticked, or managed serverless databases that mandate TLS client-certificate/IAM auth over public endpoints where VPC peering is unavailable on the client's chosen plan (must be documented as an exception).
- **Basis:** `GAP: repo is silent` (network isolation of database ports is not explicitly covered in `data-databases-and-test-data.md`). Confidence: `UNVERIFIED`.

### MOD-DB.11 - Automated backups on, and a restore tested at least once before launch
- **Tag:** C:DB — Ensures backups actually restore cleanly before real client data depends on them.
- **Why required:** Unverified backup configurations frequently fail silently (wrong permissions, empty dumps, or missing extensions), leaving the team unable to recover client data after accidental deletion or corruption.
- **Satisfied when:** Automated daily snapshots or point-in-time recovery (PITR) are enabled in the hosting console, and a screenshot or log confirms at least one backup was restored into a non-production database and verified readable prior to launch.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** none
- **Decide per project:** Backup retention window, RPO/RTO targets, and whether ongoing post-launch DR drills are contracted as a billable SOW add-on (`11-operation-maintenance-and-technical-closure.md` Sec 5).
- **N/A when:** `DB` flag is not ticked, or database holds purely ephemeral cache/recomputable data with zero persistence requirements.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2, "Regular Restore Testing"); `backup-recovery-and-incident-engineering.md` (Sec 2). Confidence: `REPO`.

### MOD-DB.12 - Test and demo data is synthetic or anonymised, never copied from real customers
- **Tag:** C:DB — Prevents staging leaks and accidental test emails to real customers.
- **Why required:** Copying production dumps containing real customer emails, names, or tokens onto developer laptops or staging servers violates privacy laws and leaks real user data if staging is compromised or developers send test emails to real customers.
- **Satisfied when:** Seed scripts generate synthetic records (for example via Faker) or run an automated scrubbing/anonymization script before leaving production, and staging/local databases contain zero real customer emails, phone numbers, or secrets.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Reference values:** none
- **Decide per project:** Anonymization rules if production structure mirroring is needed (Legal/Security and Development).
- **N/A when:** `DB` flag is not ticked, or the database stores only public non-personal catalog content.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2, "Absolute Ban on Production PII in Development"). Confidence: `REPO`.

### MOD-DB.13 - Client-owned data can be exported in a usable format
- **Tag:** C:DB — Prevents vendor lock-in and handover disputes at project exit.
- **Why required:** If a client ends the engagement or switches providers without a working export path, proprietary business records become trapped in vendor formats, causing handover disputes and lock-in friction.
- **Satisfied when:** A documented export command, admin UI export button, or scheduled dump procedure produces client records in an open, standard format (CSV, JSON, or standard SQL dump) and has been tested once.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** none
- **Decide per project:** Required export format(s) and delivery frequency (Client and Project Delivery).
- **N/A when:** `DB` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4, "Export & Asset Handover"); `low-code-and-cms-platforms.md` (Sec 2). Confidence: `REPO`.

### MOD-DB.14 - Database schema or entity diagram documented
- **Tag:** C:DB — Gives incoming engineers and the client's future team an accurate map of persisted data.
- **Why required:** Handing over a non-trivial database without an entity diagram or schema reference forces future maintainers to reverse-engineer relationships and business invariants from raw tables.
- **Satisfied when:** An exported ERD (Mermaid, dbdiagram, or generated image/Markdown) or annotated schema file exists in the repository docs (`docs/architecture/` or `README.md`) matching the current production migrations.
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** none
- **Decide per project:** Diagramming tool format (`architecture-and-technical-decisions.md` Sec 5, Development).
- **N/A when:** `DB` flag is not ticked, or schema is managed entirely inside an external no-code/CMS SaaS.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/04-experience-and-solution-design.md` (Sec 6, "Entity-Relationship Diagram (ERD) and Data Dictionary"). Confidence: `REPO`.

### MOD-DB.15 - Personal and sensitive fields identified; only necessary data collected
- **Tag:** C:PII — Required whenever personal data is collected, reducing legal and breach exposure.
- **Why required:** Collecting unnecessary personal fields (such as date of birth, full address, or government IDs when not required) increases breach blast radius and violates statutory data-minimization principles.
- **Satisfied when:** Every PII/sensitive column in the schema maps back to a documented business requirement in `CORE-REQ.07`, and unused optional personal fields are absent from forms and tables.
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** none
- **Decide per project:** Exact list of legally permissible personal fields (Legal in `12-legal-security-and-risk-management` decides; Development implements).
- **N/A when:** `PII` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2 & 7); `open-questions.md` (Sec 3.2). Confidence: `REPO`.

### MOD-DB.16 - Retention period and deletion process decided with Legal and the client
- **Tag:** C:PII — Prevents indefinite storage of personal data in violation of privacy laws.
- **Why required:** Keeping personal data, logs, and inactive accounts indefinitely expands breach exposure and violates statutory storage-limitation requirements.
- **Satisfied when:** A retention schedule is documented per data category (for example user profiles, order records, server logs) with Legal/client sign-off, and automated purge jobs or documented manual deletion steps exist for expired records.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** none
- **Decide per project:** Specific retention durations and archival vs. purge rules per jurisdiction (owned by Legal in `12-legal-security-and-risk-management` and client; Finance owns tax/billing record retention).
- **N/A when:** `PII` flag is not ticked.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 3 & 7); `12-retirement-and-client-exit.md` (Sec 3, Gate G5). Confidence: `REPO`.

### MOD-DB.17 - Concurrency handling (for example optimistic locking) where simultaneous edits are likely
- **Tag:** O
- **Why worth doing:** Prevents lost updates and overselling when two admins or customers modify the same record (such as stock counts or booking slots) simultaneously.
- **Do it when:** High-concurrency booking, inventory (`SHOP`), collaborative editing, or financial balance workflows.
- **Satisfied when:** Concurrent modification tests verify that simultaneous updates use atomic increments, row locks (`SELECT ... FOR UPDATE`), or version-column checks rather than blind last-write-wins overwrites.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2, "Inventory Concurrency & Race Condition Protection"). Confidence: `REPO`.

### MOD-DB.18 - Soft delete versus hard delete decided per table
- **Tag:** O
- **Why worth doing:** Prevents accidental permanent data loss on user mistakes while avoiding broken foreign keys or GDPR non-compliance from unpurged "soft-deleted" PII.
- **Do it when:** Systems with admin-managed records, audit needs, or user accounts under privacy laws (`PII`).
- **Satisfied when:** Schema documentation marks each core entity as hard-delete or soft-delete (`deleted_at`), with a purge rule for soft-deleted PII.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Basis:** `GAP: repo is silent`. Confidence: `UNVERIFIED`.

### MOD-DB.19 - Audit trail for sensitive changes
- **Tag:** O
- **Why worth doing:** Enables forensic diagnosis and accountability when permissions, prices, payouts, or critical settings are altered.
- **Do it when:** Financial (`PAY`), multi-user admin (`ACCOUNTS`), or compliance-sensitive Tier 2/3 systems.
- **Satisfied when:** State changes to designated sensitive tables write an append-only audit entry recording actor ID, timestamp (UTC), action, and before/after values.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Basis:** `GAP: repo is silent` (only referenced as a pending sub-item in `coverage-gap-register.md` GAP-25). Confidence: `UNVERIFIED`.

### MOD-DB.20 - Extra encryption for especially sensitive columns
- **Tag:** O
- **Why worth doing:** Limits exposure of ultra-sensitive values (such as OAuth refresh tokens, government IDs, or API secrets) even if a database backup or read-only replica is compromised.
- **Do it when:** Storing third-party OAuth tokens, tax IDs, or regulated secrets inside application database columns.
- **Satisfied when:** Sensitive columns are encrypted at the application layer (authenticated encryption such as AES-256-GCM or KMS envelope encryption) before database write, with keys stored outside the database.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "Cryptographic Baseline"). Confidence: `REPO`.

### MOD-DB.21 - Connection pooling and query timeouts tuned
- **Tag:** O
- **Why worth doing:** Prevents serverless function spikes or hung queries from exhausting database connection limits and taking down the entire application.
- **Do it when:** Serverless/edge deployments (Vercel, Lambda, Cloud Run) or high-traffic APIs backed by PostgreSQL/MySQL.
- **Satisfied when:** Connection pooler limits (`max_connections` / PgBouncer) and statement timeouts (`statement_timeout`) are explicitly configured in environment/DB config and verified under load.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/backend-apis-and-integrations.md` (Sec 3, "Database Query Throttling & Pooling"); `reliability-and-resilience.md` (Sec 2). Confidence: `REPO`.
