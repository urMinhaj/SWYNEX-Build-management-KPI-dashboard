# Retail Profitability Analysis - Task 03: Build Management KPI Dashboard

Data Analyst Internship task for SWYNEX Technologies. This deliverable presents an executive management KPI dashboard with interactive Month and Region filters, full reconciliation back to Task 02 totals, and edge-case validation evidence.

## Files in this Repository
- `retail-sales-raw.csv` - Original practice input dataset (525 synthetic records)
- `retail-kpi-dashboard.png` - Executive management dashboard displaying 4 KPI cards, date range (`Jan 01 – May 30, 2026`), monthly trend, category profitability, and regional comparison
- `interactive-kpi-dashboard.html` - Browser-ready interactive dashboard with working Month and Region filters, live charts, no-data state handling, and filter reset
- `dashboard-reconciliation.xlsx` - Reconciliation workbook comparing dashboard filter outputs against Task 02 benchmarks
- `validation-results.csv` - Validation test log (normal reconciliation, empty/no-data filter state, and constraint violation)
- `SWYNEX_Task03_KPI_Dashboard.ipynb` - Python notebook generating the dashboard visuals, interactive HTML dashboard, and reconciliation tables

## Dashboard Structure & Metrics
- **Date Range & Units:** `2026-01-01` to `2026-05-30` | Currency: `USD ($)` | Valid Transactions: `483` (after removing 25 duplicates and quarantining 17 invalid rows per Task 01)
- **KPI Cards:**
  - **Net Sales:** `$699,180.00` (444 fulfilled orders)
  - **Gross Profit:** `$244,662.88`
  - **Gross Margin %:** `34.99%`
  - **Return Rate %:** `8.07%` (39 returned orders)
- **Visualizations:** Monthly Sales & Profit Trend, Net Sales by Category, Regional Sales & Profit Comparison, Category Profitability Matrix, and Revenue Mix Breakdown.

## Reconciliation & Validation
- **All Regions & Months:** Reconciles with `$0.00` variance to Task 02 (`$699,180.00` Net Sales).
- **Regional Slices:** North (`$177,930.00`), East (`$183,530.00`), South (`$142,400.00`), and West (`$195,320.00`) all match Task 02 with `0.00` difference.
- **Manual Subset Check (`West` + `2026-03`):** Reconciles to `18` valid orders (`1` returned), `$33,000.00` Net Sales, `$12,673.04` Gross Profit (`38.40%` margin), and `5.56%` return rate.
- **No-Data & Reset Test:** Selecting `Month = 2026-06` triggers a clean empty-state alert without division errors, and `Reset Filters` restores full totals.

## Limitations
- Built on synthetic practice data covering January–May 2026; figures reflect simulated retail operations rather than live production systems.
- Static PNG provides an executive snapshot, while interactive slicing is available via `interactive-kpi-dashboard.html`.
