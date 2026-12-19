# SWYNEX-Build-management-KPI-dashboard
**Swynex Data Analyst Internship | Task 03 | Retail profitability (simulated project)**

> All data is **synthetic / fictional**. No passwords, API keys, or real customer records.

## Objective
Build an Excel **management KPI dashboard** with Month and Region filters, and reconcile the filtered KPIs to Task 02.

## Dashboard layout (sheet `Dashboard`)
- **4 KPI cards:** net sales, gross profit, gross margin %, return rate
- **Monthly trend** (net sales and gross profit), **category margin %**, **regional comparison**
- **Filters:** yellow dropdown cells for Month (All + 5 months) and Region (All + East, North, South, West)
- **Info line:** units, currency convention, date range, row count
- **No-data state:** a red message and N/A values (no error codes)
- **Reset:** set both filters back to `All`

Which filter affects what: KPI cards and category chart use **both** filters; the monthly trend uses **Region only**; the regional chart uses **Month only**.

## Units and currency convention
Amounts are in **currency units (CU)**. The source data does not name a currency, so no currency symbol is shown. Quantity is in units sold. Date range: 2026-01-01 to 2026-05-30.

## Folder structure
```
data/    retail-sales-raw.csv, data-dictionary.csv, validation-template.csv, dashboard-validation-template.xlsx (supplied);
         task02_kpis_by_month_category.csv (output of Task 02, used as the reference)
output/  kpi_dashboard.xlsx (MAIN DELIVERABLE), clean_data.csv, exclusions.csv,
         scenario_test_log.csv, validation_results.csv
task03_kpi_dashboard.ipynb   notebook: cleaning, workbook build, scenario tests
README.md
```

## Workflow (original -> output)
`retail-sales-raw.csv` (525 rows) -> same cleaning as Task 02 -> `Clean_Data` (483 valid rows) + `Exclusions` (42 rows) -> `Calc` (formulas using SUMIFS/COUNTIFS and the two filter cells) -> `Dashboard` (cards + charts) -> `Reconciliation`, `Dashboard_Validation`, `Validation`.

## Cleaning decisions (reused from Task 02)
Category trimmed + Title Case; exact duplicates -> keep one copy (25 removed); invalid date -> exclude (10); missing unit price -> exclude (7). Every excluded row is listed with its reason.

## KPI definitions
Net sales = sum(quantity x unit_price) on valid non-returned rows. Gross profit = net sales - sum(quantity x unit_cost), same rows. Gross margin % = gross profit / net sales (N/A if 0). Return rate = returned valid transactions / all valid transactions.

## Validation (expected vs observed)
| ID | Case | Result |
|----|------|--------|
| T01 | Filters reconcile to Task 02: All, 4 regions, 5 months, 2 combined filters match an independent pandas calculation (12 of 12) | PASS |
| T02 | No-data state (month 2026-06, region Central): message shown, net sales 0, margin/return rate N/A | PASS |
| T03 | Reset filters: North + Mar = 57,480 -> back to All = 699,180 (Task 02 total) | PASS |
| T04 | Regions sum to total; months sum to total; each month equals Task 02 monthly total | PASS |

**How observed values were obtained:** the notebook sets the dropdown cells on a copy of the workbook, recalculates it with LibreOffice, and reads the four KPI cards and the status message. The log is in `output/scenario_test_log.csv`; the workbook sheets `Dashboard_Validation` (Swynex template) and `Validation` hold the same results.

## Limitations
- Rows with invalid dates / missing prices were excluded (not guessed), so sales may be understated.
- Dropdown filters rather than slicers, so the file works in any Excel version. Values are formulas and recalculate when Excel opens the file.
- Scenario testing was run in LibreOffice, not Microsoft Excel (formulas used are standard Excel functions).
- Gross margin only; currency not specified in the source.

## How to reproduce
Keep the folder structure, install `pandas openpyxl jupyter` (LibreOffice is needed only for the scenario tests), open the notebook and **Run All**.
