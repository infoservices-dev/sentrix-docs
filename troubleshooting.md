# Sentrix — Troubleshooting Guide

**Audience:** Admins, engineers, support teams

---

## 1. Lakebase PostgreSQL Connection or Project Limit Issues in Setup

- **Symptom:** `postgres_control_plane` check fails (`External authorization failed`, archived/paused branch, or `workspace projects limit exceeded`).
- **Resolution:**
  1. In **Setup Wizard -> Infrastructure**, click **Create Lakebase Project** (e.g. `sentrix-db`) to provision a clean project owned by your App SP and Admin user automatically.
  2. If your workspace has reached its Lakebase project limit (e.g., 3 projects on Free Trial) or SP lacks `CAN_CREATE`, either free a project slot or click **Detect Lakebase Projects**, choose an existing active project, and click **Apply & Check**.
  3. Ensure the selected Lakebase endpoint is unpaused (`disabled: false` / `ACTIVE`) and click **Verify Lakebase Tables**.

## 2. "Connection must be tested successfully before refresh" in Tables & Rules

- **Symptom:** Clicking **Refresh inventory** on `/tables` fails with `"Connection must be tested successfully before refresh."`
- **Resolution:** Open **Integrations -> 1. Connection Details**, click **Test Connection** to verify SQL Warehouse connectivity (`workspace-native`), then retry **Refresh inventory**. Current Sentrix builds also auto-heal `workspace-native` `test_status` cleanly on startup and refresh.

## 3. Setup Redirected Back to Step 1 After Clicking Finish

- **Cause & Resolution:** Fixed in Sentrix `1.0.1` (`SetupWizard` now refreshes setup status context before navigating to `/dashboard`). If using an older browser cache, refresh the page (`Ctrl+Shift+R`) and Sentrix will read `install_state = complete` and load the Dashboard.

## 4. "Initial Setup Required" / HTTP 403 on Setup

- **Symptom:** Normal users see *Initial Setup Required* or get `403` calling `/api/setup/*`.
- **Cause & Resolution:** Expected RBAC isolation. Initial Setup requires Databricks App `CAN_MANAGE` permission, App creator status, or Workspace Admin membership.

## 5. Empty Catalog Picker or Missing Schemas

- Enable **User Authorization (OBO)** on the App in Databricks (`unity-catalog`, `sql` scopes) and restart the App.
- Ensure the catalog is **not** `samples` (Unity Catalog disallows custom `GRANT` statements on sample catalogs).
- Run the generated `GRANT USE CATALOG`, `GRANT USE SCHEMA`, and `GRANT SELECT` statements in a SQL Warehouse as a metastore admin, then click **Recheck**.

## 6. Databricks Workflow Scheduled Run Fails

- Confirm `SCHEDULER_SECRET_TOKEN` matches between the secret scope bound to the App and the scheduled Databricks Workflow task, and confirm `DATABRICKS_HOST` is set.
