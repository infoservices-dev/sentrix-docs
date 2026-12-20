# Privacy Policy — Sentrix

**Effective date:** 2026-07-21  
**Last updated:** 2026-07-21  
**Vendor:** Info Services  
**Product:** Sentrix (Databricks Native App)  
**Website:** https://www.infoservices.com/

> **Product draft:** Prepared for Marketplace packaging from Info Services inputs.  
> Confirm with company counsel before treating as final legal advice. Contact email may be updated later.

---

## 1. Purpose

This Privacy Policy describes how Info Services ("we", "us") handles information in connection with the Sentrix application distributed via Databricks Marketplace.

---

## 2. Data processing model

Sentrix runs **inside the customer's Databricks workspace**. Customer data processed by the application:

- Remains in the customer's Unity Catalog and workspace infrastructure
- Is not transmitted to a separate Info Services multi-tenant SaaS database for primary storage of customer table data
- Is accessed under the customer's Databricks identity and governance policies

---

## 3. Information we may collect or process

| Category | Examples | Location |
|----------|----------|----------|
| Application metadata | Rule definitions, run results, user roles | Customer Delta tables (default control catalog `dq_bootstrap`) |
| Identity | Workspace username/email via Databricks on-behalf-of (OBO) | Databricks-provided headers / App runtime |
| Support data | Information you voluntarily provide in support emails | Support mailbox |

We do **not** require customers to create a separate Sentrix login for Marketplace deployments.

---

## 4. Credentials

- We do not store Databricks personal access tokens (PATs) in the Marketplace native authentication path
- App service principal credentials are managed by the Databricks Apps runtime
- Customers configure secret scopes in their own workspace

---

## 5. Logging

Application logs may include usernames, API paths, and error messages. Customers control log retention via Databricks Apps logging. **Tokens and secrets must not be logged.**

---

## 6. Subprocessors

| Party | Role |
|-------|------|
| Databricks | Hosting, identity, compute, Marketplace distribution |
| Info Services | Software vendor and product support |

---

## 7. Customer responsibilities

Customers are responsible for Unity Catalog grants, workspace access control, and compliance with their internal policies and applicable law.

---

## 8. Contact

Privacy and product inquiries: **gokulakrishnan@infoservices.com**  
Info Services — Detroit (HQ), United States  
https://www.infoservices.com/

---

## 9. Changes

We may update this policy. The current version is published at:

https://infoservices-dev.github.io/sentrix-docs/#/legal/privacy
