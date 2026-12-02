# Solar Equipment Sales & Financial Analytics | Power BI

A four-page Power BI portfolio project exploring **sales performance, order trends, product activity, and month-over-month variance** using a simulated solar-equipment sales dataset. The project emphasizes data preparation, relational modeling, reusable measures, and clear business reporting.

> **Data disclosure:** This is a practice/portfolio project using **simulated sales data**. It does **not** represent actual solar-power generation, energy consumption, or a live business's financial results. The source workbook includes intentional data-quality issues for Power Query practice.

## Project at a glance

- **Tools:** Power BI Desktop, Power Query, DAX, Microsoft Excel
- **Data:** Transaction-level sales records with related product and location lookup tables
- **Focus:** Data cleaning and validation, data modeling, KPI reporting, time trends, drill-through, and variance analysis
- **Output:** An interactive Power BI report with four pages

## Dashboard pages

| Report page | Purpose |
| --- | --- |
| **Sales Overview** | Review sales performance with KPIs, category/product comparisons, filters, and summary visuals. |
| **Product Details** | Examine supporting transaction-level records through a product-focused detail page and drill-through navigation. |
| **Monthly Trends** | Compare sales activity across months using trend visuals, detailed tables, and period comparisons. |
| **Variance Analysis** | Explore changes in performance with a waterfall chart and related records. |

## Source dataset

The Excel workbook includes these sheets:

| Sheet | Description |
| --- | --- |
| `Sales_Raw` | Sales transactions: dates, order and transaction IDs, products, locations, units, prices, discounts, payment methods, and order statuses. |
| `Products` | Product lookup data including product name, category, unit cost, and list price. |
| `Locations` | Location lookup data including city, state, region, and manager. |
| `README` | The workbook's data dictionary and practice notes. |

**Data quality:** The workbook intentionally contains inconsistent text, missing values, and at least one duplicate. Those issues are designed to be addressed in Power Query rather than by silently editing the original source workbook.

## Analytical workflow

1. **Inspect the source data** and review field definitions and quality issues.
2. **Prepare and validate records** using Power Query transformations.
3. **Relate transaction and lookup data** to support analysis by product and location.
4. **Create DAX measures and reporting visuals** for sales activity and order performance.
5. **Build interactive report pages** with filters, detail views, and period-over-period comparisons.
6. **Communicate findings** through dashboards intended for nontechnical stakeholders.

## Files

- [`Solar Energy Financials Analysis.pbix`](./Solar%20Energy%20Financials%20Analysis.pbix) — Power BI Desktop report.
- [`Solar Energy Financials Dataset.xlsx`](./Solar%20Energy%20Financials%20Dataset.xlsx) — Original simulated Excel source data, including its internal data dictionary.

## Open the project

1. Download the `.pbix` and `.xlsx` files from this repository.
2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
3. If refreshing reports, update the Excel source-file path in **Transform data → Data source settings** to point to your downloaded `.xlsx` file.
4. Review the four report pages and interact with filters and drill-through controls.

## Skills demonstrated

**Power BI · Power Query · DAX · Excel · Relational Data Modeling · Data Cleaning · Data Validation · KPI Reporting · Time-Series Trends · Variance Analysis · Data Visualization**

---

*Created as a data-analytics portfolio project. All findings should be interpreted as results from the supplied simulated dataset.*
