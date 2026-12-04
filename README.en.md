# HR Budget 2025 · Headcount & People Cost

[Version française](README.md)

A Power BI report that turns five raw HR budget loads into a planning dashboard: who the group employs today, who it plans to hire, what that costs, and how staff and cost move between companies.

> **Data notice** — Based on a freelance BI project for an insurance and finance group. The version published here runs on **anonymised data** (fictional company names, generic departments, scaled amounts), and **no data files are included in this repository**.

![Cover](screenshots/00-cover.png)

---

## What the report answers

| Page | Question |
| --- | --- |
| **Overview** | How many people do we have, how many are we hiring, and what does it cost? |
| **Hiring** | When do hires start, in which functions and companies, and which departments hire most? |
| **Cost** | How does monthly people cost evolve, and how much cost moves between companies through transfers? |
| **Outsource** | How many contractors do we use, at what rate, and where? |

Every chart title is **written by DAX from the data** (e.g. *"Headcount grows from X to Y, mostly in January"*), so the findings stay correct when filters change or next year's files are loaded.

| | |
| --- | --- |
| ![Overview](screenshots/01-overview.png) | ![Hiring](screenshots/02-hiring.png) |
| ![Cost](screenshots/03-cost.png) | ![Outsource](screenshots/04-outsource.png) |

---

## Architecture

```
 5 CSV loads ──► fnLoadCsv ──► stg_ queries (clean, not loaded) ──► Dims + Facts (loaded) ──► DAX measures ──► 4 report pages
               (parameters)     split · unpivot · type · derive       star schema               dynamic titles
```

### ETL in Power Query (M)

- **Parameters** – `pFolder`, `pBudgetYear`, `pIncrease`: change the folder or budget year and refresh; nothing else to edit.
- **Reusable functions** – `fnLoadCsv` (UTF-8 for Thai text), `fnMonthToDate` (`"LY Jul"` → date), `fnSplitDept` (code/name split), `fnMonthRange` (contract → one row per month).
- **Staging layer** (`stg_*`, load disabled) – cleans each file: text-to-number conversion, unpivoting 24 month columns and 20 cost columns, date parsing, blank handling, and a `Sex` column derived from the name title, after which **names are removed** before anything reaches the model.
- **Presentation layer** – dimensions and facts built by combining the staging queries.

### Data model (star schema)

```mermaid
erDiagram
    DimDate ||--o{ FactHeadcount : Month
    DimDate ||--o{ FactCost : Month
    DimCompany ||--o{ FactHeadcount : Company
    DimCompany ||--o{ FactCost : Company
    DimDepartment ||--o{ FactHeadcount : "Dept Key"
    DimDepartment ||--o{ FactCost : "Dept Key"
    DimStatus ||--o{ FactHeadcount : Status
    DimStatus ||--o{ FactCost : Status
    DimLevel ||--o{ FactHeadcount : "Employee Level"
    DimCostItem ||--o{ FactCost : "Cost Item"
```

| Table | Grain | Notes |
| --- | --- | --- |
| `FactHeadcount` | Month × Company × Department × Level × Status | Existing staff, new roles, replacements, transfers (±1) and outsourced staff in one table |
| `FactCost` | Month × Company × Department × Cost item × Status | Existing cost (with optional increase), inter-company transfers, outsource fees |
| `DimDepartment` | Company + Dept Code | Composite key — the same department code exists in several companies |
| `DimDate` | Day | Marked as date table; facts join on the first of each month |

### DAX highlights

- **Semi-additive headcount** – `HC` returns the value at the last month in context instead of summing months.
- **Fixed-snapshot measures** – e.g. `Existing HC (Jun 2024)`, `Planned Hires (Dec 2025)` for cards that must ignore the date axis.
- **Dynamic titles** – `TOPN`, `CONCATENATEX` and `ADDCOLUMNS` find the top companies, the biggest monthly jump or the dominant function, with fallbacks when a filter makes the finding meaningless.
- **Built-in data checks** – e.g. transfers must net to zero across the group; the KPI card says so, or warns if they don't.

---

## Design

- Web-style layout on a 1920 × 1080 canvas: header card with page navigation and filters, KPI row, bento-style tiles.
- Custom theme (soft grey canvas, white rounded tiles, teal / green / pale-teal series used with the same meaning on every page).
- One dark "hero" tile per page, finding-first titles with descriptive subtitles.

---

## Expected input files (not included)

| File | Grain | Key columns |
| --- | --- | --- |
| `HR Existing Load.csv` | One employee (monthly snapshot) | Company, Division, Department (manpower & cost), Employee No., Employee Name, Employee Level, Start dates, 20 monthly cost columns |
| `HR Headcount Input for Budget Load.csv` | One planned position | Department, Company, Section, Employee Level, HR Department Group, Start Month, Employee Type, Employee Status (New / Replace) |
| `HR Headcount Transfer Load_2025.csv` | One transferred position | Department, Company, Position, HR Status, Employee Type, 24 month columns (±1) |
| `HR Manual load by Account.csv` | Department × GL account | Company, Department, GL Account, Description, Employee Type, 24 month columns (amounts) |
| `HR Outsource Input Load.csv` | One outsourced contract | Department, Company, Details, Number of Outsourcing, Start Month, End Month, Service Rate |

Months are labelled `LY Jan … LY Dec` (previous year) and `Jan … Dec` (budget year). Files are UTF-8 with Thai text.

---

## How to open

1. Clone the repository and open **`HR Budget.pbip`** in Power BI Desktop.
2. In **Transform data → Manage parameters**, set `pFolder` to a folder containing the five CSV files above, and `pBudgetYear` to the budget year.
3. Click **Refresh**.

Without the data files the report opens with empty visuals — the screenshots above show it populated.

---

## Repository structure

```
├── HR Budget.pbip
├── HR Budget.SemanticModel/   # tables, Power Query (M), DAX measures, relationships
├── HR Budget.Report/          # pages, visuals, formatting
└── screenshots/
```

## Tools

Power BI Desktop · Power Query (M) · DAX · Power BI Project format (PBIP) for version control

## Author

**Phichet Phuangkaeo** — BI & data analytics · [phuangkaeo.vercel.app](https://phuangkaeo.vercel.app)
