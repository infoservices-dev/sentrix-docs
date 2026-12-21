# Sentrix Documentation

**Enterprise Data Quality & Observability for Databricks** — Continuous data quality monitoring running 100% inside your Databricks workspace.

---

## What Is Sentrix?

**Sentrix** is a **Databricks Native App** built for **Unity Catalog** teams to catch broken data before it reaches dashboards, ML models, or executive reports. Because it executes directly inside your own Databricks workspace, **your data never leaves your security boundary**.

- **Workspace-Native Security:** Automatic **Databricks Workspace Identity (OBO)** sign-in, strict read-only UC permissions (`USE CATALOG`, `USE SCHEMA`, `SELECT`), and role-based access (`Admin`, `Editor`, `Viewer`).
- **Automated Control Plane:** Stores rule definitions, history, incidents, and snapshots in **Databricks Lakebase PostgreSQL** with one-click Setup provisioning and zero manual DDL.
- **Hybrid SQL + Spark Engine:** Runs Great Expectations checks, custom SQL assertions, and anomaly rules on your **SQL Warehouse**, automatically scaling multi-rule runs (5+ rules) to **Databricks Connect (Spark)** with SQL fallback.
- **Lineage & BI Impact:** Connects table failures to upstream pipelines, downstream Unity Catalog tables, and **Databricks AI/BI (Lakeview) Dashboards**.

> Read the full breakdown of every module and workflow in **[What Is Sentrix? (Product Overview)](product-overview.md)**.

---

## What Sentrix Includes

| Area | Modules | Key Capabilities |
|---|---|---|
| **Monitor** | **Overview**, **Applications**, **Incidents**, **Anomalies** | Asset Governance Hub with 6-tab failure drilldown (`Summary`, `Lineage`, `Rules`, `Impact`, `Pipeline`, `History`), application risk grouping, SLA incident lifecycle + AI assistant, and anomaly tracking |
| **Validate** | **KPI & Metrics**, **Tables & Rules** | AI/BI Lakeview dashboard & widget SQL lineage, UC catalog/schema browser, Great Expectations + custom SQL rule authoring, AI rule suggestions, failed samples, and scheduled **Databricks Workflows** |
| **Connect & Admin** | **Setup Wizard**, **Integrations**, **Settings** | One-click Lakebase provisioning, least-privilege `GRANT` SQL generation, catalog scope & inventory refresh, dashboard visibility probes, and RBAC management |

---

## Documentation Guide

| Topic | Description | Link |
|-------|-------------|------|
| **Product Overview** | What Sentrix is, architecture, modules, and end-to-end flow | [Product Overview](product-overview.md) |
| **Quick Start** | First-hour path from Marketplace install to your first passing check | [Quick Start](quick-start.md) |
| **Installation** | Workspace prerequisites, Lakebase Postgres setup, and Admin-only Setup Wizard | [Installation](installation.md) |
| **User Guide** | Roles (`Viewer` / `Editor` / `Admin`), Asset Catalog, Rules, and Dashboards | [User Guide](user-guide.md) |
| **Administration** | RBAC Access Management, Integrations, Workflows, and Upgrades | [Administration](administration.md) |
| **Troubleshooting** | Resolving Lakebase connections, Setup 403s, UC scopes, and Scheduler checks | [Troubleshooting](troubleshooting.md) |
| **Release Notes** | Latest changes in Sentrix `1.0.1` (RC1) | [Release Notes](release-notes.md) |
