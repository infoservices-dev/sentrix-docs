# Sentrix — FAQ

**Product:** Sentrix — Databricks Native App — Marketplace

---

### What is Sentrix?
Sentrix is an enterprise data quality platform delivered as a **Databricks App**. Teams define Great Expectations rules on Unity Catalog tables, schedule automated runs via Databricks Workflows, and monitor data quality KPIs from an executive Dashboard without data leaving their workspace.

### Do I need to manually create the Lakebase database and tables before installing?
**Not required if your workspace allows Lakebase project creation.** During one-time Setup Wizard → **Infrastructure**, an Admin can click **Create Lakebase Project** once (`POST /api/setup/lakebase/create`), which idempotently creates (or reuses) the Lakebase project, activates its endpoint, grants access to both the App SP and Admin user, and automatically creates all `public.*` tables. In locked enterprise workspaces, click **Detect Lakebase Projects** to bind an IT-approved project instead.

### Will Sentrix create a new Lakebase project on every restart or user login?
**No.** Project creation only runs as a one-time Admin Setup action and checks if the project already exists first. Once bound in `/Workspace/Shared/.data_sentinel/config.json` and `install_state`, all restarts, upgrades, and user logins reuse the same project and only verify `CREATE TABLE IF NOT EXISTS`.

### Do I need a separate Sentrix password or Personal Access Token (PAT)?
**No.** Interactive access uses **Databricks Workspace Identity (On-Behalf-Of OAuth)** forwarded by Databricks Apps. Service-to-service operations (Lakebase Postgres, control-plane APIs) mint short-lived OAuth tokens dynamically via the App Service Principal.

### Who can run the initial Setup Wizard?
Only a workspace user holding **`CAN_MANAGE`** permission on the Databricks App (or the App creator / Workspace Admin). Regular users see an **Initial Setup Required** screen until an Admin completes onboarding.

### Does Sentrix alter Unity Catalog permissions automatically?
**No.** Sentrix **never** executes `GRANT` statements automatically; it validates permissions and generates exact `GRANT` SQL for your metastore admin to review and run.

### Does Sentrix require Redis?
**No.** Redis is disabled by default (`REDIS_ENABLED="false"`, `DQ_CACHE_PROVIDER="memory"`). Sentrix runs cleanly on Lakebase + SQL Warehouse without external Redis, and supports optional Redis with 60-second cooldown auto-reconnect if enabled.
