# Sentrix — Marketplace Installation Flow

**Audience:** Customers, Solutions Architects, Marketplace reviewers  
**Product:** Sentrix (Databricks Native App)  
**Auth:** Databricks Workspace Identity (OBO) — no application login

---

## Overview

```text
Databricks Marketplace
        │
        ▼
Customer deploys App & binds SQL Warehouse + Secret Scope
        │
        ▼
App Admin (CAN_MANAGE) opens Sentrix ──► Guided Setup Wizard
        │
        ├── 1. Workspace & Identity validation
        ├── 2. Infrastructure (SQL Warehouse + Lakebase Postgres):
        │        ├── Create Lakebase Project (one-click, default: sentrix-db)
        │        │     • Idempotent create/reuse + primary endpoint activation
        │        │     • Dual OAuth grants (App SP CAN_USE + Admin CAN_MANAGE)
        │        │     • Saves /Workspace/Shared/.data_sentinel/config.json
        │        │     • Creates all public.* tables automatically
        │        └── OR Detect Lakebase Projects (bind an existing project)
        ├── 3. App Admin confirmation / Claim Admin
        ├── 4. Unity Catalog Data Scope selection
        ├── 5. Dashboard visibility & UC Permissions check + GRANT SQL output
        └── 6. Finish Setup ──► Redirects to Dashboard
        │
        ▼
Day-2 Operations: Integrations (Test Connection, Scopes) | Tables & Rules | Dashboard
```

---

## Step 1 — Deploy & Resource Binding

1. Deploy the bundle or Marketplace listing into a Unity Catalog–enabled Databricks workspace:
   ```powershell
   cd deployment
   databricks bundle validate -t prod --var="sql_warehouse_id=<WAREHOUSE_ID>"
   databricks bundle deploy -t prod --var="sql_warehouse_id=<WAREHOUSE_ID>"
   databricks bundle run data_sentinel -t prod --var="sql_warehouse_id=<WAREHOUSE_ID>"
   ```
2. Ensure **App User Authorization (OBO)** scopes (`sql`, `unity-catalog`, `iam.current-user:read`, `iam.access-control:read`) are enabled on the App.
3. Ensure Databricks Secret Scope (`data-sentinel-secrets`) holds `SCHEDULER_SECRET_TOKEN` (Redis is disabled by default: `REDIS_ENABLED="false"`).

## Step 2 — One-Time Admin Setup Wizard

Only an authorized installer (**Databricks App `CAN_MANAGE` permission**, App creator, or Workspace Admin) can run Setup mutations (`/api/setup/*`). Normal workspace users see an **Initial Setup Required** screen until Setup completes.

| Step | Action |
|------|--------|
| **Workspace** | Verifies Databricks host, App Service Principal, and OBO identity. |
| **Infrastructure** | Validates SQL Warehouse connectivity and scheduler secret. Under **Provision Lakebase Project**, click **Create Lakebase Project** (one-time, idempotent) to create/bind `sentrix-db`, grant dual SP + Admin roles, save workspace config, and initialize all `public.*` control tables — or click **Detect Lakebase Projects** to pick a pre-existing project. |
| **App Admin** | Confirms or claims the initial Sentrix Admin when zero Admins exist. |
| **Data scopes** | Selects Unity Catalog catalogs and schemas to monitor. |
| **Dashboard visibility** | Optional AI/BI Lakeview dashboard sharing instructions for the App SP. |
| **UC permissions** | Checks App SP permissions (`USE CATALOG`, `USE SCHEMA`, `SELECT`) and generates exact **GRANT SQL** for the metastore admin. Sentrix **never** executes GRANTs automatically. |

## Step 3 — Day-2 Lifecycle & Clean Uninstall

- **Day-2 changes:** Admins use **Integrations** to **Test Connection**, modify scopes, refresh catalog metadata, regenerate GRANT SQL, or verify/repair Lakebase tables.
- **Tables & Rules:** Click **Refresh inventory** to discover scoped tables and configure rules.
- **Uninstall:** Preview or clean up Sentrix workspace artifacts without touching customer source tables using:
  `python deployment/uninstall_databricks.py --dry-run` (pass `--execute` to apply).
