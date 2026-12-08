# NOVA Market BI

End-to-end business intelligence and dimensional data warehouse portfolio project built on the Brazilian E-Commerce Public Dataset by Olist.

NOVA is the analytical case study, not a real retailer represented by the source transactions. The dataset does not establish physical store branches, cost of goods sold, or profit margins.

## Architecture

```text
Olist CSVs -> Python ingestion -> SQL Server staging
          -> Conformed layer -> Dimensional DWH (6 dimensions, 4 facts)
          -> Power BI semantic model -> Interactive report (planned)
```

SSIS orchestrates the warehouse full refresh, dependency-aware loading and centralized data quality gates. The static dataset uses full refresh deliberately rather than incremental ETL.

## Technology stack

SQL Server, Python (Pandas, SQLAlchemy, pyodbc), SSIS, Power BI, Git/GitHub.

## Project status — 2026-12-08

| Stage | Status |
|---|---|
| Source audit, nine staging sources, conformed layer | Implemented |
| Six dimensions and four facts | Implemented |
| SSIS master, nine child packages and ten DQ procedures | Implemented |
| Warehouse runtime validation | PASS — owner-executed, 2026-12-08 |
| Power BI semantic model | In progress locally; PBIX not tracked |
| KPI definitions, DAX, report and portfolio | Pending |
| Portability, regression testing, operational safeguards, secure deployment | Pending |

The current warehouse contains 415,201 fact rows across four fact tables. The nine loaded-table counts match the baseline; all nine centralized DQ checks passed with zero source-to-target and target-to-source differences. DimDate separately contains 1,827 continuous dates plus one Unknown row.

**Current checkpoint:** NOVA-A01 complete. Next: semantic model hardening (geography roles, dates, filter scope) and KPI contracts.

## Repository layout

| Directory | Purpose |
|---|---|
| `00-Project` | Source definition and quality audit |
| `01-Data` | Local raw/processed data (not committed) |
| `02-SQL` | Database, staging, conformed, dimensional model, DQ and metadata |
| `03-Python` | Ingestion and audit utilities |
| `04-ETL` | SSIS packages and project |
| `05-PowerBI` | BI deliverables; current local PBIX not committed |
| `06-Documentation` | Developer runbook, audit and validation evidence |
| `07-Portfolio` | Planned portfolio deliverables |

## Getting started

1. Obtain the nine Olist source CSVs according to [source scope](00-Project/Source/Olist-Source.md).
2. Follow the [Developer Runbook](06-Documentation/Developer-Runbook.md) for Python dependencies, environment configuration, SQL deployment, ingestion, conformed builds and SSIS execution.
3. Deploy the ten DQ procedures from `02-SQL/04-DQ/00-Procedures/` in numeric order before running the warehouse master or wrappers.
4. For an existing populated warehouse, use the read-only [runtime validation checkpoint](06-Documentation/Warehouse-Validation-2026-12-08.md) rather than blindly resetting/reloading.
5. Continue from the existing Power BI model; review publication and data exposure before committing or sharing imported report files.

The current SSIS connection still requires local configuration. A clean-clone rebuild and a production deployment are not yet verified.

## Documentation and project tracking

- [Developer Runbook](06-Documentation/Developer-Runbook.md)
- [Repository and delivery audit](06-Documentation/NOVA-Repository-Audit-2026-12-08.md)
- [Warehouse runtime validation — 2026-12-08](06-Documentation/Warehouse-Validation-2026-12-08.md)
- [Trello roadmap](https://trello.com/b/Tyl4IcW2/nova-market-bi-project-roadmap-audit)

Do not commit raw data, credentials, or data-bearing PBIX files before reviewing the public release policy.
