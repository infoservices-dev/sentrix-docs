# Sentrix Release Notes

**Product:** Sentrix — Enterprise Data Quality for Databricks  
**Distribution:** Databricks Marketplace  
**Version:** 1.0.1 — Release Candidate 1 (RC1)

---

## Version 1.0.1 (Marketplace Release Candidate)

### Highlights

- **Rebranded to Sentrix:** Unified customer-facing UI, API metadata, deployment docs, and Marketplace listing pack under **Sentrix**.
- **Databricks Lakebase PostgreSQL Control Plane + Setup Provisioning:**
  - Dedicated Lakebase Postgres persistence (`public.*` tables) with TLS (`sslmode=require`) and dynamic OAuth token minting.
  - Added **Create Lakebase Project** in Setup Wizard (idempotent one-time project creation with dual App SP + Admin grants, workspace config persistence, and automatic table initialization) alongside **Detect Lakebase Projects** for pre-existing/IT-managed projects.
- **Day-2 Connections & Catalog Refresh:** Added **Test Connection** directly in **Integrations → 1. Connection Details**, ensured `workspace-native` Postgres state and scopes stay synced, fixed Setup completion redirect to transition cleanly to Dashboard, and enabled seamless **Refresh inventory** for workspace-native connections.
- **Admin-Only Onboarding & Security Hardening:** Enforced `CAN_MANAGE` App authorization for `/api/setup/*` mutations, fail-closed production startup guards, strict RBAC scope isolation across routes, OBO-preferred SQL Warehouse execution, SSRF URL validation, constant-time scheduler webhook verification, and log/error secret redaction.
- **Clean-Workspace Portability:** Parameterized `databricks.yml` and workflow manifests, defaulted Redis off (`REDIS_ENABLED=false`) with in-memory cache + 60s reconnect backoff, and added `deployment/uninstall_databricks.py` (dry-run by default).

### Known Items Pending External Inputs

- Final company Legal-approved text for EULA/Terms, Privacy Policy, and Support Policy (`[PENDING COMPANY LEGAL APPROVAL]` banners remain in draft legal pages).
- Marketing 512x512 PNG logo, 1200x630 PNG banner, live Sentrix workspace screenshots, and final demo video.

---

## Version 1.0.0 (Initial Packaging Baseline)

- Databricks Native App architecture with Workspace Identity (OBO)
- Setup Wizard, Integrations day-2 lifecycle, Claim Admin + JIT RBAC, Great Expectations rule engine, Dashboard KPIs, and Databricks Workflow orchestrator
