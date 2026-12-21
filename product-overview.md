# What Is Sentrix?

**Sentrix** is an enterprise **Data Quality & Observability** application built natively as a **Databricks App** for **Unity Catalog**. It monitors your Lakehouse tables continuously inside your own Databricks workspace—validating data quality, detecting anomalies, tracing table and BI dashboard lineage, and managing incidents without moving customer data outside your environment.

---

## Why Sentrix?

- **100% In-Workspace Execution (Zero Data Egress):** Sentrix runs inside your Databricks account using your **SQL Warehouse**, **Databricks Connect (Spark)**, and **Lakebase PostgreSQL** control plane. Your business rows never leave your workspace.
- **No Separate Login or Passwords:** Users sign in automatically with their **Databricks Workspace Identity (OAuth OBO)** and are governed by role-based access (`Admin`, `Editor`, `Viewer`) scoped to authorized catalogs and tables.
- **Hybrid SQL + Spark Validation:** Lightweight checks execute over your SQL Warehouse, while multi-rule table runs (5+ eligible Great Expectations rules) automatically route to **Databricks Connect (Spark)** with transparent SQL fallback.
- **Least-Privilege by Design:** Sentrix never asks for write access to your business data or `GRANT` automation—read-only `USE CATALOG`, `USE SCHEMA`, and `SELECT` on scoped schemas is all that is required, with copyable `GRANT` SQL generated for your metastore admin.

---

## What's Inside Sentrix (Modules & Capabilities)

### 1. Monitor

| Module | Route | What It Does |
|---|---|---|
| **Overview & Asset Governance** | `/dashboard` | Workspace-wide DQ health score, pass/fail rule trends, recent alerts, and the **Asset Governance Hub**. Click any failing table to open a 6-tab drilldown (**Summary**, **Lineage**, **Rules**, **Impact**, **Pipeline**, **History**) with root-cause context and failed record samples. |
| **Applications** | `/applications` | Groups monitored Unity Catalog tables into logical business applications with ownership, risk posture, and table-level health rollups. |
| **Incidents** | `/incidents` | Full incident lifecycle tracking (`NEW`, `ACKNOWLEDGED`, `INVESTIGATING`, `MITIGATED`, `RESOLVED`, `CLOSED`, `REOPENED`), SLA status (`HEALTHY`, `APPROACHING`, `BREACHED`), structured activity timelines, and an **Incident AI Assistant**. |
| **Anomalies** | `/anomalies` | Continuous anomaly rules and time-series observations to catch unexpected volume shifts, freshness delays, and metric drift before downstream dashboards break. |

### 2. Validate

| Module | Route | What It Does |
|---|---|---|
| **KPI & Metrics** | `/kpi` | Connects to **Databricks AI/BI (Lakeview) Dashboards**, extracts widget SQL queries, maps KPIs back to underlying Unity Catalog tables, and recommends data quality rules protecting business-critical charts. |
| **Tables & Rules** | `/tables` | Unity Catalog explorer (**Catalog → Schema → Table**) for browsing columns, authoring **Great Expectations** rules (nullness, uniqueness, ranges, regex, freshness, custom SQL), generating AI-assisted rule suggestions, running ad-hoc checks, inspecting failed sample rows, and configuring per-table **Databricks Workflow** schedules. |

### 3. Connect & Admin *(Admin Only)*

| Module | Route | What It Does |
|---|---|---|
| **Guided Setup Wizard** | `/setup` | One-time Admin onboarding that validates workspace connectivity, provisions or binds **Lakebase PostgreSQL** (`sentrix-db`) with zero manual DDL, sets the initial App Admin, scopes Unity Catalog schemas, and generates exact `GRANT` SQL. |
| **Integrations** | `/integrations` | Day-2 administration to test workspace connectivity, refresh catalog inventory, adjust monitored Unity Catalog scopes, verify Lakebase control-plane tables, inspect Lakeview dashboard visibility, and regenerate `GRANT` SQL. |
| **Settings & Access Control** | `/settings` | Manages workspace RBAC roles (`Viewer`, `Editor`, `Admin`), scoped catalog/table permissions, access requests, access reviews, and SLA thresholds. |

---

## How Sentrix Works End-to-End

```text
1. Admin Onboards Once       ──► Guided Setup provisions Lakebase Postgres & scopes UC schemas
         │
         ▼
2. Author / Suggest Rules    ──► Tables & Rules + KPI & Metrics attach GE/SQL checks to tables
         │
         ▼
3. Validate on Your Compute  ──► Manual runs or scheduled Databricks Workflows run via SQL / Spark
         │
         ▼
4. Govern & Trace Impact     ──► Failures trigger Incidents, Anomaly alerts, UC Lineage & Lakeview Impact
```

---

## Next Steps

- Ready to install? Start with **[Installation](installation.md)** or **[Quick Start](quick-start.md)**.
- Using Sentrix day-to-day? See the **[User Guide](user-guide.md)** or **[Administration](administration.md)**.
