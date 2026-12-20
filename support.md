# Sentrix Support Guide

**Audience:** Customers, support engineers, Solutions Architects  
**Product:** Sentrix — Enterprise Data Quality for Databricks

---

## Support Tiers

| Tier | Scope |
|------|-------|
| **Self-service** | Quick Start, Admin Guide, Troubleshooting Guide, FAQ |
| **Customer Workspace Admin** | Databricks workspace networking, Lakebase project/compute status, UC `GRANT` execution, SQL warehouse binding |
| **Product Support** | Sentrix App behavior, bugs, upgrades (`gokulakrishnan@infoservices.com`; corporate `support@` alias to be finalized in Phase 5) |

---

## Links & Contacts

| Channel | URL / Value |
|---------|-------------|
| Support Email | `gokulakrishnan@infoservices.com` |
| Documentation Portal | `https://infoservices-dev.github.io/sentrix-docs/` |
| Privacy Policy *(draft)* | `https://infoservices-dev.github.io/sentrix-docs/#/legal/privacy` |
| Terms of Service *(draft)* | `https://infoservices-dev.github.io/sentrix-docs/#/legal/terms` |

---

## Information to Include in Support Tickets

1. Databricks cloud & region plus workspace ID (no secrets or tokens)
2. Sentrix App version (`1.0.1`) and target (`DATABRICKS_BUNDLE_TARGET`)
3. Signed-in user role (`Admin` / `Editor` / `Viewer`) from **Settings** or `/api/auth/me`
4. Output of `GET /ready` and Databricks App logs (redact sensitive identifiers)
5. Whether Setup Wizard is complete and Lakebase endpoint state (`ACTIVE` vs. paused/idle)

**Never share** PATs, OAuth headers/tokens, client secrets, or raw customer data rows in tickets.

---

## Health Checks

| Endpoint | Expected Response |
|----------|-------------------|
| `GET /health` | `200 OK` (`{"status": "ok", "service": "sentrix"}`) |
| `GET /ready` | `200 OK` with Lakebase `postgres` and `sql_warehouse` checks healthy (`503` when dependencies are unavailable) |
| `GET /api/auth/me` | Authenticated Databricks OBO user, Sentrix RBAC role, permissions, and `can_access_setup` flags |
