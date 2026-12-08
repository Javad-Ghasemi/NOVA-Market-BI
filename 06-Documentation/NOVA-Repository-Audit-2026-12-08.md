# NOVA Market BI — Repository & Delivery Audit
**Audit date:** 2026-12-08  
**Repository:** https://github.com/Javad-Ghasemi/NOVA-Market-BI  
**Inspected branch:** `main`  
**Baseline commit:** `34fe0360c0089d566ffd5bc7a023bb6eb4ff20dd`  
**Repository inventory:** 103 tracked files, 49 commits, 1 reported branch (`main`).

> **Evidence rule:** A committed script is evidence of implementation, not necessarily execution. Runbook execution results are marked **reported** until reproduced against a live environment. This was a **static repository review**, not an independent SQL Server, SSIS, or Power BI execution. The review included a full file-path inventory and manual inspection of the architecture, scripts, ETL configuration, data loader, validations, and runbook; it was not an exhaustive line-by-line proof of every script.

> **Follow-up, 2026-12-08:** The original static audit below is retained as a historical snapshot. Its outstanding findings and statuses are superseded where applicable by section 8 and the [owner-executed runtime evidence](Warehouse-Validation-2026-12-08.md). The local Power BI file is confirmed but not inspected or committed.

## 1. Architecture decision log

- Real source: Brazilian E-Commerce Public Dataset by Olist (nine source CSV datasets).
- Business/product identity: NOVA is the BI case-study/modeling layer. Olist transactions are not represented as historical sales of a real NOVA chain.
- Technology: SQL Server, Python/Pandas/SQLAlchemy/pyodbc, SSIS and planned Power BI.
- Layers: Olist source -> SQL Server staging -> conformed -> DWH dimensional model -> Power BI.
- Facts: `FactOrder`, `FactOrderItem`, `FactPayment`, `FactReview`. Distinct fact grains prevent join fan-out.
- Sellers are **not** physical branches. Costs/COGS, gross profit and margin are unsupported by the source and must not be fabricated.
- Preserve missing/uncertain source facts; separate original source categories from manually curated Persian localization.
- Keep source dates Gregorian; `DimDate` adds Persian/Jalali calendar attributes.
- Staging ingestion is centralized in `load_olist_table.py` with metadata from `olist_config.py`, database connection from `NOVA_SQLALCHEMY_URL`.
- Warehouse is designed for full-refresh orchestration of a static dataset; facts have no physical FKs by deliberate design, relying on lookups and warehouse DQ.

## 2. Current repository coverage

| Area | Source-controlled evidence | Assessment |
|---|---|---|
| Source inventory/DQ | Olist source document, DQ report, audit Python script | Implemented |
| Staging | Nine `02-SQL/01-Staging` DDLs; nine configs and generic Python loader | Implemented; source-size validations documented |
| Conformed | Geography, Customer, ProductCategory builds | Implemented |
| Dimensions | `DimDate`, Geography, Customer, Seller, ProductCategory, Product | Implemented |
| Facts | Order, OrderItem, Payment, Review | Implemented |
| DQ | 23 numbered DQ wrappers + 10 stored-procedure scripts | Implemented |
| SSIS | 9 child packages + 1 master, project and connection manager | Implemented; full run marked PASS in runbook |
| Runbook | `06-Documentation/Developer-Runbook.md` | Extensive but contains stale references |
| BI deliverables | `05-PowerBI/.gitkeep` only | Not yet source-controlled |
| Portfolio deliverables | `07-Portfolio/.gitkeep` only | Not yet source-controlled |
| Continuous verification | No `.github/workflows` or automated test suite in current tracked tree | Missing |
| Operational lineage | No durable batch-run audit tables/scripts visible in tracked metadata beyond category localization | Gap |

## 3. Reported run evidence (not independently re-executed)

The committed runbook states that `00-Master-FullRefresh.dtsx` ran successfully with preflight, dependency-aware dimension loading, fact loading, and warehouse DQ. It reports these final rows:

| Warehouse table | Reported rows |
|---|---:|
| `dwh.DimGeography` | 19,178 |
| `dwh.DimCustomer` | 96,097 |
| `dwh.DimSeller` | 3,096 |
| `dwh.DimProductCategory` | 74 |
| `dwh.DimProduct` | 32,952 |
| `dwh.FactOrder` | 99,441 |
| `dwh.FactOrderItem` | 112,650 |
| `dwh.FactPayment` | 103,886 |
| `dwh.FactReview` | 99,224 |

It also reports a manual full reload PASS and a restartability smoke test PASS. A **second complete** end-to-end rerun is documented as deferred. No independent live server observation was made for this audit.

## 4. Change findings and priorities

### NOVA-A01 — P0 — Establish current runtime baseline without mutation
**Evidence:** The runbook's PASS statuses date from prior execution; GitHub does not expose the current local SQL Server runtime or SSIS execution state.
**Action:** Run a **read-only** check of current database, required schemas/tables, row counts, critical key/duplicate checks and `dq.usp_ValidateWarehouse` only after confirming the deployed DQ procedures exist. Preserve timestamped outputs before any reset/reload.
**Acceptance:** Current SHA, environment, measured row counts, PASS/FAIL and deviations documented. Do not start with the obsolete one-table loader or blindly truncate staging/DWH.

### NOVA-A02 — P1 — Parameterize SSIS connection and remove dynamic-port coupling
**Evidence:** `04-ETL/SSIS/NOVA_Market_ETL/CM_NOVA_Market_OLEDB.conmgr` directly references the development workstation and TCP port 53965 using `SQLOLEDB.1`; `Project.params` is empty.
**Action:** Make server/database/provider configuration environment-specific via project parameters or SSIS environment, and verify an actively supported SQL Server OLE DB provider.
**Acceptance:** Package runs using injected local configuration without hard-coded workstation/port, with no secrets committed.

### NOVA-A03 — P1 — Correct stale documentation
**Evidence:** `README.md` still says `Project initialization`; the runbook's centralized DQ framework section references root `02-SQL/04-DQ/024`–`033` files, while the actual procedure scripts are under `02-SQL/04-DQ/00-Procedures/001`–`010`.
**Action:** Update README, quick start, accurate deployment order, architecture diagram and DQ paths.
**Acceptance:** New clone can follow documentation to set up and validate without dead links or misleading project status.

### NOVA-A04 — P1 — Add repeatable evidence and regression checks
**Evidence:** Current tracked tree has no `.github/workflows` or test suite. Runbook gives results, but no attached machine-readable DQ output snapshots.
**Action:** Add static checks, targeted Python unit tests, SQL query contracts, and optional CI jobs that do not require a privately accessible SQL Server.
**Acceptance:** Tests can run repeatedly and the tested SHA/results can be inspected.

### NOVA-A05 — P1 — Operational batch metadata and safe restart semantics
**Evidence:** `meta` contains product category localization, but no clearly versioned `DataLoadAudit` / `BatchRun` / row-count history in tracked SQL.
**Action:** Track batch ID, timestamp, source fingerprint, per-table counts, DQ result, duration and failure messages. Keep audit records across refreshes.
**Acceptance:** Each execution can be attributed to an input set and reproducible result. Review destructive reset handling and recovery path before unattended scheduling.

### NOVA-A06 — P2 — Improve cross-machine reproducibility
**Evidence:** `03-Python/utilities/audit_olist.py` uses an absolute project path; the ingestion loader already derives its project root relative to the script.
**Action:** Standardize root configuration or relative paths and update local setup instructions.
**Acceptance:** Audits work from a clean clone without editing source files.

### NOVA-A07 — P1 — Define trustworthy dashboard semantic contracts
**Evidence:** The source has no native COGS, physical branches, or verified product names; warehouse facts are split by grain; Power BI content has not yet been committed.
**Action:** Define measures and filters for item revenue versus freight/payment, status inclusion, order counts versus line counts, review coverage, returns, date role choices, BRL display and bilingual category names before visualization.
**Acceptance:** Every KPI has a source, grain, formula, filtering rule and validation query.

### NOVA-A08 — P2 — Deliver the BI and portfolio layer
**Evidence:** `05-PowerBI` and `07-Portfolio` currently contain only `.gitkeep`.
**Action:** Create model/measure documentation, Power BI report, executive/sales/customer/seller/fulfilment/reviews pages as scope warrants, bilingual portfolio write-up, architecture/evidence/screenshots and reproducible demo.
**Acceptance:** Reviewer can navigate a sourced dashboard and replicate critical business measures.

## 5. Execution order / gates

1. **Read-only runtime reconciliation** (A01) — no reload/reset.
2. **Documentation correction and safe local environment configuration** (A02–A03).
3. **Repeatable tests, provenance, operational safeguards** (A04–A05).
4. **Semantic-model KPI contract and reconciliations** (A07).
5. **Power BI and portfolio content** (A08).
6. **Optional reproducibility/CI polishing and usability review** (A06 and later).

A destructive full refresh is **not** the next action. Reconcile what already exists and preserve evidence first.

## 6. Repository history: 49 commits on main (oldest -> newest)

1. `2026-09-13` · `e733f41bee` · chore: initialize NOVA Market BI project
2. `2026-09-13` · `4e4dc035c2` · chore: add project folder structure
3. `2026-09-13` · `4223bc5094` · docs: define Olist source and project data scope
4. `2026-09-13` · `fab872132f` · feat: add Olist data quality audit
5. `2026-09-14` · `d4a18d8a7d` · feat: add database and staging SQL scripts
6. `2026-09-17` · `cf8f160678` · feat: load Olist orders into SQL Server staging
7. `2026-09-17` · `95c999fef9` · test: add staging orders data quality checks
8. `2026-09-17` · `2e07f52b2d` · refactor: centralize database connection for ingestion
9. `2026-09-19` · `3611278ba8` · docs: add database connection environment template
10. `2026-09-19` · `a28da8a481` · chore: add Python dependencies
11. `2026-09-19` · `7edf8cb27b` · chore: add Python dependencies
12. `2026-09-19` · `3de7e480a6` · refactor: replace orders loader with generic Olist ingestion
13. `2026-09-19` · `f9a64fba31` · feat: add order items staging pipeline
14. `2026-09-20` · `c0f7de3902` · fix: quote RowCount alias in order items DQ
15. `2026-09-20` · `cee740fbf4` · fix: standardize RowCount alias in orders DQ
16. `2026-09-20` · `095b29bcbc` · feat: add products staging pipeline and data quality checks
17. `2026-09-20` · `0b13307bae` · feat: add category translation staging and quality checks
18. `2026-09-20` · `ff3b7901af` · feat: add customers staging pipeline and data quality checks
19. `2026-09-28` · `be64aa320c` · feat: add sellers staging pipeline and data quality checks
20. `2026-09-28` · `f3861f94c0` · docs: add developer runbook
21. `2026-09-28` · `01addb2f99` · feat: add payments staging and data quality validation
22. `2026-09-28` · `b1700427d1` · docs: update runbook with staging DQ commands
23. `2026-09-28` · `897e85162b` · feat: add reviews staging and data quality validation
24. `2026-09-28` · `f00bb85f98` · docs: add reviews load and DQ commands to runbook
25. `2026-09-28` · `6cc6f72a48` · feat: add geolocation staging and data quality validation
26. `2026-09-28` · `e70be0a901` · docs: add geolocation load and DQ commands to runbook
27. `2026-09-28` · `a8ef688b83` · test: add final staging completeness validation
28. `2026-09-28` · `f0400206d9` · docs: add final staging validation to runbook
29. `2026-09-29` · `6c50ca2b96` · feat: add bilingual date dimension
30. `2026-09-29` · `bc174ebe50` · docs: add DimDate build and validation to runbook
31. `2026-09-29` · `49ee39f740` · feat: add conformed schema setup
32. `2026-09-30` · `72545628b1` · feat: add conformed geography resolution and validation
33. `2026-09-30` · `b4e287fbe3` · feat: add DimGeography SSIS ETL pipeline
34. `2026-09-30` · `803ab9b5ec` · fix: restore products staging table definition
35. `2026-10-03` · `afba8e0c48` · feat: add conformed customer resolution and validation
36. `2026-10-03` · `c612138bba` · feat: add DimCustomer SSIS ETL pipeline
37. `2026-10-04` · `571da8cc89` · feat: add DimSeller SSIS ETL pipeline
38. `2026-10-04` · `db08e40727` · chore: align DimGeography package name for logging
39. `2026-10-04` · `b1c498be0d` · feat: add multilingual product category dimension
40. `2026-10-04` · `812386dfde` · feat: add DimProduct SSIS ETL pipeline
41. `2026-10-04` · `e53d55e254` · feat: add FactOrder SSIS ETL pipeline
42. `2026-10-04` · `8ce55115e5` · feat: add FactOrderItem SSIS ETL pipeline
43. `2026-10-04` · `d55a142c0b` · feat: add FactPayment SSIS ETL pipeline
44. `2026-10-04` · `27b0759001` · feat: add FactReview SSIS ETL pipeline
45. `2026-10-05` · `dbec8cfd25` · fix: make DWH full refresh FK-safe and restartable
46. `2026-10-05` · `81f32dea80` · feat: add dependency-aware SSIS master orchestration
47. `2026-10-05` · `8bca40a40c` · feat: centralize warehouse data quality validation
48. `2026-10-06` · `c20a02e596` · fix: harden SSIS full refresh safety and performance
49. `2026-10-06` · `34fe0360c0` · perf: add dimension foreign key indexes

## 7. Known limitations

- This audit could inspect GitHub files and their history but not the user's currently running SQL Server, SSIS, Power BI Desktop or local uncommitted changes.
- No dashboard screens exist in the tracked tree to support a UX/accessibility visual audit.
- Product Design visual audit should be performed separately when a concrete dashboard/prototype exists, using a supported design workspace.
- No functional code or data was modified by this audit. Findings are documented for controlled, stepwise implementation.

## 8. Runtime reconciliation and revised delivery checkpoints — 2026-12-08

**Repository reconciliation:** Remote main at `50df254e5994d5d5e5c95409b8f43b7104e808f1` contained the historical audit only beyond technical baseline `34fe0360c0089d566ffd5bc7a023bb6eb4ff20dd`. The owner confirmed this with `git fetch origin`. The local branch was fast-forwardable; no tracked local changes were reported. The PBIX remains untracked. The follow-up documentation changes do not modify executable SQL, Python or SSIS.

**Runtime evidence:** Owner-executed inventory and DQ on 2026-12-08 completed successfully. Nine table counts match; all ten DQ procedures exist; nine of nine child procedures passed; every bidirectional comparison count was zero. DimDate has one Unknown and 1,827 continuous unique non-null dates. See [Warehouse-Validation-2026-12-08.md](Warehouse-Validation-2026-12-08.md) for timestamps, environment, counts, financial baseline, reproduction and caveats.

| Card | Revised disposition |
|---|---|
| NOVA-A01 | PASS — owner-executed runtime baseline and DQ, Git divergence understood. No reset/reload. |
| NOVA-R01 | Historical SSIS evidence retained; no new full master execution or second full rerun. |
| NOVA-H06 | Existing local `05-PowerBI/PBI_NOVA_V1.pbix` confirmed; prior Import and main/date relationships reported completed. Geography-role separation not confirmed. |
| NOVA-A03 | README status and obsolete DQ procedure paths corrected in follow-up documentation; full fresh-clone deployment documentation remains to be verified. |
| NOVA-A07 | Open; semantic model and KPI contracts are the next delivery gates. |
| NOVA-A08 | Open; existing local BI model is in progress, not a completed or published deliverable. |
| NOVA-A02/A04/A05/A06 | Open; proportionate portability, regression, batch/recovery evidence and safe deployment before release. Not prerequisites to continuing local model inspection. |

**Revised execution order:** (1) runtime reconciliation — complete; (2) inspect and harden existing BI model (geography paths, date roles and Unknown date, filter scope/status); (3) KPI contract and SQL/DAX reconciliation; (4) report design and implementation; (5) documentation and regression validation; (6) production portability and operational safeguards; (7) licensed, secure deployment and portfolio delivery. Retain the full-refresh rationale and do not introduce incremental ETL or a separate OLAP system without new requirements.

**Evidence boundaries:** These results are transcribed from owner-provided SSMS output, not a direct connector to the user's SQL Server. PBIX content, current installed procedure hashes, clean-clone reproducibility and production deployment remain unverified. Do not treat the initial static audit's “not yet source-controlled” statement as absence of local work.

[Trello roadmap](https://trello.com/b/Tyl4IcW2/nova-market-bi-project-roadmap-audit).
