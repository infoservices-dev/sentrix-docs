# Sentrix — User Guide

**Audience:** Viewer and Editor roles  
**Product:** Sentrix — Enterprise Data Quality for Databricks  
**Auth:** Databricks Workspace Identity (no separate Sentrix password)

---

## Role Capabilities

| Capability | Viewer | Editor | Admin |
|------------|:------:|:------:|:-----:|
| Dashboard & KPI trends | Yes | Yes | Yes |
| Browse Asset Catalog in scope | Yes | Yes | Yes |
| View rule history, lineage & drilldown results | Yes | Yes | Yes |
| Create / edit DQ rules | No | Yes | Yes |
| Run manual DQ checks | No | Yes | Yes |
| Delete rules / manage schedules | No | Limited | Yes |
| Setup Wizard, Integrations, Access Management, Settings | No | No | Yes |

Need elevated access? Ask a **Sentrix Admin** to update your role in **Settings -> Access Management**.

---

## Daily Workflow

1. **Open the App:** Open **Databricks -> Apps -> Sentrix**. You are signed in automatically via Databricks Workspace Identity (OBO).
2. **Review Dashboard:** Inspect workspace DQ score, failure trends, and recent anomalies for connections in your RBAC scope.
3. **Browse Asset Catalog:** Select a workspace connection -> **catalog -> schema -> table** to inspect columns, expectations, and history.
4. **Create & Run Rules (Editor+):** Add Great Expectations checks (nullness, uniqueness, ranges, regex, freshness, or custom SQL) and click **Run** to execute via SQL Warehouse or Databricks Connect Spark.
