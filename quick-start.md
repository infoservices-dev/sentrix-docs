# Sentrix User Guide — Quick Start

**Product:** Sentrix — Enterprise Data Quality for Databricks  
**Auth:** Databricks Workspace Identity (no separate username or password)

---

## 1. Open Sentrix

From **Databricks -> Apps**, open **Sentrix**. Databricks authenticates you automatically via Workspace Identity (OBO).

## 2. Complete One-Time Setup (Admin / `CAN_MANAGE`)

If this is a fresh install, an App Manager completes the guided Setup Wizard once:

| Step | Action |
|------|--------|
| **Workspace** | Confirm workspace host and App identity |
| **Infrastructure** | Click **Create Lakebase Project** *(default `sentrix-db`)* to create the DB, grant Admin + App roles, and initialize all `public.*` tables automatically — or click **Detect Lakebase Projects** to pick an existing project |
| **App Admin** | Confirm / claim the first Admin account |
| **Data scopes** | Select Unity Catalog catalogs and schemas to monitor |
| **UC permissions** | Copy generated **GRANT SQL** and run it in a SQL Warehouse as a metastore admin |
| **Finish** | Completes onboarding and opens the **Dashboard** |

*Normal workspace users opening Sentrix before Setup finishes see an **Initial Setup Required** status card until an Admin finishes onboarding.*

## 3. Assign Roles (Admin)

Go to **Settings -> Access Management** to promote Data Stewards/Engineers to **Editor** or additional **Admin** accounts (all JIT users default to **Viewer**).

## 4. Refresh Inventory, Add Rules & Run Checks (Editor+)

1. Open **Tables & Rules** (`/tables`) and click **Refresh inventory** to sync tables in your scoped schemas.
2. Select a **catalog -> schema -> table** and add Great Expectations or custom SQL rules.
3. Click **Run** (routes automatically via SQL Warehouse or Databricks Connect / Spark).
4. Review trends, failure counts, and failed-row samples on **Overview (Dashboard)**.
