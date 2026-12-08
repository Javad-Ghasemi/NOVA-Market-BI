# NOVA Market BI — Warehouse Runtime Validation

**Checkpoint:** NOVA-A01 — PASS (owner-executed read-only validation)  
**Validation date:** 2026-12-08  
**Technical source baseline:** `34fe0360c0089d566ffd5bc7a023bb6eb4ff20dd`  
**Remote documentation baseline at validation:** `50df254e5994d5d5e5c95409b8f43b7104e808f1`  
**Environment:** SQL Server 16.0.1000.6, Developer Edition (64-bit), database `NOVA_Market`.

## Evidence provenance and limits

The project owner executed the queries in SSMS and supplied the output in the project conversation. This document transcribes aggregate results; it contains no row-level customer/review data or connection credentials. The results are not an independent connection to the server, nor a fresh execution of the SSIS master. The local Git working tree contained an untracked `05-PowerBI/PBI_NOVA_V1.pbix` and no tracked modifications. After `git fetch origin`, local `main` was one documentation commit behind `origin/main` and fast-forwardable. Deployed procedure contents were not hash-compared against Git.

- Runtime inventory completed: 2026-12-08 15:25:13.7277629 +03:30.
- Centralized warehouse DQ completed: 2026-12-08 15:29:10.8525456 +03:30.
- No reset, truncate, reload or data mutation was requested/performed in this checkpoint.

## Warehouse reconciliation

| Table | Expected rows | Actual rows | Difference | DQ |
|---|---:|---:|---:|---|
| DimGeography | 19,178 | 19,178 | 0 | PASS |
| DimCustomer | 96,097 | 96,097 | 0 | PASS |
| DimSeller | 3,096 | 3,096 | 0 | PASS |
| DimProductCategory | 74 | 74 | 0 | PASS |
| DimProduct | 32,952 | 32,952 | 0 | PASS |
| FactOrder | 99,441 | 99,441 | 0 | PASS |
| FactOrderItem | 112,650 | 112,650 | 0 | PASS |
| FactPayment | 103,886 | 103,886 | 0 | PASS |
| FactReview | 99,224 | 99,224 | 0 | PASS |

All nine count checks matched. All ten DQ procedures were installed in schema `dq`. Execution of `EXEC dq.usp_ValidateWarehouse;` returned **WAREHOUSE DATA QUALITY VALIDATION PASSED.** All nine child validations passed; every SourceToTargetDifferences and TargetToSourceDifferences value was zero. Duplicate natural-grain and invalid fact dimension-key counts reported by the procedures were zero. The five loaded dimensions include their expected Unknown member.

### Static DimDate (separate from nine-table DQ)

| Check | Result |
|---|---|
| Total rows | 1,828 |
| DateKey = 0 count | 1 |
| NULL DateValue count | 1 |
| Valid / distinct dates | 1,827 / 1,827 |
| Date range | 2016-01-01 to 2020-12-31 |
| Expected continuous days | 1,827 |

The aggregate NULL-elimination warning is expected with the Unknown member. Keep the SQL Unknown row. The calendar span is not the actual order-purchase span. Power BI date-table treatment requires a separate semantic-model decision.

### Unfiltered financial and review reconciliation baseline

All financial amounts are BRL, before any report-level status filter. The figures reconcile independently to their respective source grain; they are not profit or recognized net revenue.

| Metric | Expected | Actual |
|---|---:|---:|
| Item price sum | 13,591,643.70 | 13,591,643.70 |
| Freight sum | 2,251,909.54 | 2,251,909.54 |
| Payment amount sum | 16,008,872.12 | 16,008,872.12 |
| Distinct orders with payments | 99,440 | 99,440 |
| Distinct orders with reviews | 98,673 | 98,673 |
| Review score sum | 405,471 | 405,471 |

Known source conditions are retained rather than silently corrected: one order without payments, 768 orders without reviews, 610 products with unknown category, 6,535 delivered-late flags, 789 duplicate ReviewID groups (1,603 rows). The validation compares expected and actual conditions. Do not equate payment totals to item price + freight or use these aggregates as approved business KPI definitions.

## Reproduction (existing populated database, read-only)

Run from SSMS while no ETL is modifying the warehouse:

```sql
USE NOVA_Market;
GO
SET NOCOUNT ON;

SELECT DB_NAME() AS DatabaseName,
       SYSDATETIMEOFFSET() AS ValidationTimestamp,
       SERVERPROPERTY('ProductVersion') AS SQLVersion,
       SERVERPROPERTY('Edition') AS SQLEdition;

WITH WarehouseCounts AS
(
    SELECT 'DimGeography' AS TableName, 19178 AS ExpectedRows, COUNT_BIG(*) AS ActualRows FROM dwh.DimGeography
    UNION ALL SELECT 'DimCustomer', 96097, COUNT_BIG(*) FROM dwh.DimCustomer
    UNION ALL SELECT 'DimSeller', 3096, COUNT_BIG(*) FROM dwh.DimSeller
    UNION ALL SELECT 'DimProductCategory', 74, COUNT_BIG(*) FROM dwh.DimProductCategory
    UNION ALL SELECT 'DimProduct', 32952, COUNT_BIG(*) FROM dwh.DimProduct
    UNION ALL SELECT 'FactOrder', 99441, COUNT_BIG(*) FROM dwh.FactOrder
    UNION ALL SELECT 'FactOrderItem', 112650, COUNT_BIG(*) FROM dwh.FactOrderItem
    UNION ALL SELECT 'FactPayment', 103886, COUNT_BIG(*) FROM dwh.FactPayment
    UNION ALL SELECT 'FactReview', 99224, COUNT_BIG(*) FROM dwh.FactReview
)
SELECT TableName, ExpectedRows, ActualRows,
       ActualRows - ExpectedRows AS Difference,
       CASE WHEN ActualRows = ExpectedRows THEN 'PASS' ELSE 'FAIL' END AS ValidationStatus
FROM WarehouseCounts ORDER BY TableName;

SELECT COUNT_BIG(*) AS TotalRows,
       COUNT_BIG(CASE WHEN DateKey = 0 THEN 1 END) AS UnknownRows,
       COUNT_BIG(CASE WHEN DateValue IS NULL THEN 1 END) AS NullDateRows,
       COUNT_BIG(DateValue) AS ValidDateRows,
       COUNT_BIG(DISTINCT DateValue) AS DistinctDates,
       MIN(DateValue) AS MinDate, MAX(DateValue) AS MaxDate,
       DATEDIFF(DAY, MIN(DateValue), MAX(DateValue)) + 1 AS ExpectedContinuousDays
FROM dwh.DimDate;

SELECT SCHEMA_NAME(schema_id) AS SchemaName, name AS ProcedureName, modify_date AS LastModified
FROM sys.procedures
WHERE SCHEMA_NAME(schema_id) = 'dq'
ORDER BY name;
GO

-- Run only after confirming required procedures exist.
EXEC dq.usp_ValidateWarehouse;
GO
```

These counts are specific to the current Olist snapshot; revisit the baseline if source data intentionally changes.

## Checkpoint disposition

- NOVA-A01: PASS; current runtime reconciliation complete. Local fast-forward of documentation commits remains a Git housekeeping step.
- NOVA-R01: historical SSIS full-refresh / restartability evidence retained; a second complete rerun was not performed on this date.
- NOVA-H06: local PBIX confirmed; contents not independently inspected. Prior conversation confirms Import of ten DWH tables and main/date relationships; geography-role separation not confirmed.
- Next: inspect the existing model, resolve geography filter paths and Unknown Date handling, validate filter scope and status slicing, then finalize KPI contracts before DAX. Do not rebuild DWH or publish the imported PBIX.
- Before deployment: portability, repeatable tests, batch/run evidence, safe recovery, licensing and secure publication review. Preserve deliberate full-refresh architecture for the static source.

Roadmap: [Trello project board](https://trello.com/b/Tyl4IcW2/nova-market-bi-project-roadmap-audit).
