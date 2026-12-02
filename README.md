# Solar Equipment Sales & Financial Analytics | Power BI

An interactive four-page Power BI portfolio project analyzing solar-equipment sales, order activity, product performance and month-over-month financial variance. The project demonstrates an end-to-end analytics workflow, from preparing transaction data to communicating business insights through interactive reporting.

> **Data disclosure:** This project uses a simulated training dataset with intentional data-quality issues. It does not represent a real company's financial results, solar-power generation or energy consumption.

**Tools:** Power BI Desktop · Power Query (M) · DAX · Microsoft Excel

[Power BI report](./Solar%20Energy%20Financials%20Analysis.pbix) | [Source dataset](./Solar%20Energy%20Financials%20Dataset.xlsx) | [DAX documentation](./DAX-Measures.md) | [Analytical findings](./Analytical-Findings.md)

## Project overview

The report explores recorded sales value, order activity, product and location performance, transaction completion and monthly changes. Users can filter summary results and drill through to the underlying transactions.

| Key metric | Result |
| --- | ---: |
| Total recorded sales | $394,332.24 |
| Distinct orders | 54 |
| Transaction records after cleaning | 72 |
| Recorded units | 337 |
| Average order value | $7,302.45 |
| Completed transaction sales | $293,229.48 |
| Completed sales share | 74.36% |
| Orders with at least one completed transaction | 72.22% |

The dataset includes eight products, four product categories and six locations, with recorded orders from January through August 7, 2026. Total sales and units include all transaction statuses unless otherwise filtered.

## Dashboard walkthrough

### 1. Sales Overview

Summarizes sales value, distinct orders, order completion and average order value. Product and state comparisons, a sales trend chart and category and city slicers support exploratory analysis.

![Sales Overview dashboard](Screenshots/sales-overview.png)

### 2. Product Transaction Details

Provides drillthrough from the product sales chart or the product-by-city summary table. A dynamic label identifies the selected product and city context, while KPI cards and transaction-level records reconcile the selected sales value, units and distinct orders.

![Product Transaction Details dashboard](Screenshots/product-details.png)

### 3. Monthly Sales & Performance Trends

Compares monthly sales, previous-month sales, percentage growth and category-level dollar variances. Conditional formatting highlights increases and decreases. The latest recorded order date and subtitle flag the potentially incomplete August reporting period.

![Monthly Trends dashboard](Screenshots/monthly-trends.png)

### 4. Monthly Sales Variance Analysis

A reporting-month slicer controls the current and previous month KPIs, category variance waterfall and supporting transaction table. The waterfall identifies the individual category contributions to the overall change.

![Variance Analysis dashboard](Screenshots/variance-analysis.png)

## Key analytical findings

- **Product concentration:** Storage accounted for approximately 52.12% of recorded sales. The Battery Module 10kWh and Hybrid Inverter 8kW together accounted for approximately 68.43% of total recorded sales.
- **Monthly performance:** March was the highest recorded sales month at $79,523.90, an increase of $38,258.15 (+92.71%) from February.
- **Variance drivers:** March storage sales increased by $59,308.05, more than offsetting declines across inverters, solar and racking.
- **Completion performance:** Completed transactions accounted for 74.36% of recorded sales value.
- **Reporting limitations:** August's apparent 74.73% decline should not be treated as a confirmed full-month decline because the latest recorded order was August 7.

See [Analytical Findings](./Analytical-Findings.md) for detailed comparisons, interpretation and potential business follow-up questions.

## Technical implementation

### Data preparation with Power Query

The original workbook was retained as the source, with cleaning performed through repeatable query steps rather than manual edits to raw data.

- Assigned column data types and converted discount values to percentage type.
- Trimmed and cleaned text in customer type, payment method and order status fields.
- Standardized capitalization, including the SMB and ACH abbreviations.
- Replaced missing sales representative values with `Unknown`.
- Removed duplicates using `TransactionID` and validated the resulting 72 distinct transaction IDs.
- Inspected column quality and distribution; the cleaned sales preview reported no column errors. Missing discount values were intentionally preserved.

![Power Query data preparation and applied steps](Screenshots/power-query-transformations.png)

### Relational data model

The report uses a star schema with `SalesRawTable` as the transaction-level fact table and three dimension tables. All three relationships are active, one-to-many and single-direction from the dimension to the fact table.

| Dimension | Dimension key | Fact table key |
| --- | --- | --- |
| `ProductsTable` | `ProductID` | `ProductID` |
| `LocationsTable` | `LocationID` | `LocationID` |
| `DateTable` | `Date` | `OrderDate` |

The dedicated date dimension supports chronological reporting and previous-month calculations.

![Power BI star-schema data model](Screenshots/data-model.png)

### DAX calculations

The model contains 13 documented core measures for sales, distinct orders, completion metrics, average order values, units and time intelligence, alongside supporting display measures.

Example — total recorded sales:

```dax
Total Sales =
SUMX(
    SalesRawTable,
    SalesRawTable[Units] * SalesRawTable[UnitPrice]
)
```

Example — previous month sales:

```dax
Previous Month Sales =
CALCULATE(
    [Total Sales],
    DATEADD(DateTable[Date], -1, MONTH)
)
```

Month-over-month variance checks that both reporting periods contain transaction records, while allowing missing category sales to contribute zero when appropriate. The growth measure reuses the variance calculation rather than repeating its logic.

See [DAX Measures](./DAX-Measures.md) for all 13 core formulas, metric definitions and validation results.

## Source dataset and analytical assumptions

| Excel worksheet | Contents |
| --- | --- |
| `Sales_Raw` | Transaction and order IDs, dates, products, locations, quantities, selling prices, discounts and statuses |
| `Products` | Product names, categories, unit costs and list prices |
| `Locations` | Cities, states, regions and managers |
| `README` | Dataset documentation and field definitions |

Recorded selling prices are used directly because discount percentages do not consistently reconcile with list prices. Discounts are not applied again, and missing discount values are not assumed to be zero. The order completion metric counts orders with at least one completed transaction; it does not establish that every transaction in those orders was completed. Recorded sales across all statuses should not be interpreted as recognized revenue. August may be a partial reporting period. The small simulated dataset is not intended for forecasting or conclusions about real-world demand.

## Open and explore the report

1. Download the [Power BI report (.pbix)](./Solar%20Energy%20Financials%20Analysis.pbix) and [Excel source workbook (.xlsx)](./Solar%20Energy%20Financials%20Dataset.xlsx).
2. Open the report in Microsoft Power BI Desktop. Imported data can be explored without refreshing the source.
3. To refresh, go to **Home → Transform data → Data source settings**, select the Excel source and choose **Change Source**. Browse to your downloaded workbook and refresh the report. Preserve the original worksheet and table names.
4. Use the category and city slicers on Sales Overview. Right-click a product bar or a product-by-city row and select **Drill through → Product Details**.
5. Explore monthly trends and select a reporting month on Variance Analysis. March 2026 is a useful example of category-level variance drivers.

## Skills demonstrated

Power BI report development · Power Query / ETL · Data profiling and cleansing · Star-schema modeling · DAX and filter context · Time intelligence · KPI reporting · Financial variance analysis · Drillthrough and visual interactions · Business interpretation · Technical documentation

---

*Created as a data analytics portfolio project using simulated data.*
