# DAX Measures — Solar Equipment Sales & Financial Analytics

This document describes the 13 core financial and operational measures used in the four-page Power BI report. The source is a simulated solar-equipment sales dataset, not actual business financial results.

## 1. Sales and order measures

### Total Sales

Calculates recorded transaction value by multiplying quantity by recorded selling price for each transaction and summing the results. Includes all transaction statuses.

```dax
Total Sales =
SUMX(
    SalesRawTable,
    SalesRawTable[Units] * SalesRawTable[UnitPrice]
)
```

### Total Orders

Counts distinct order IDs rather than transaction rows. Returns zero when no orders match the current filter context.

```dax
Total Orders =
COALESCE(
    DISTINCTCOUNT(SalesRawTable[OrderID]),
    0
)
```

### Total Units

Aggregates recorded quantities across all transaction statuses.

```dax
Total Units =
SUM(SalesRawTable[Units])
```

### Average Order Value

Divides recorded sales value by the number of distinct orders in the current context. Returns blank when the denominator is zero or blank.

```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders])
```

### Average Units Per Order

Calculates recorded units per distinct order. Returns blank when the denominator is zero or blank.

```dax
Average Units Per Order =
DIVIDE([Total Units], [Total Orders])
```

## 2. Completion and operational performance

### Completed Orders

Counts distinct orders with at least one transaction marked `Completed` in the applicable context. This is not a count of orders for which every transaction was completed.

```dax
Completed Orders =
CALCULATE(
    DISTINCTCOUNT(SalesRawTable[OrderID]),
    SalesRawTable[OrderStatus] = "Completed"
)
```

### Completed Sales

Calculates recorded sales value for completed transactions only. Returns zero when no completed sales exist.

```dax
Completed Sales =
COALESCE(
    CALCULATE(
        [Total Sales],
        SalesRawTable[OrderStatus] = "Completed"
    ),
    0
)
```

### Order Completion %

Calculates the share of distinct orders with at least one completed transaction, under the definition above. The alternate result is zero when the denominator is zero or blank.

```dax
Order Completion % =
DIVIDE(
    [Completed Orders],
    [Total Orders],
    0
)
```

### Completed Sales %

Calculates the share of recorded sales value associated with completed transactions. The original reviewed formula is shown; its inner `COALESCE` is redundant because `[Completed Sales]` already returns zero for blank results.

```dax
Completed Sales % =
DIVIDE(COALESCE([Completed Sales], 0), [Total Sales], 0)
```

### Average Completed Order Value

Divides completed transaction value by the number of distinct orders with at least one completed transaction. It does not represent the average full value of exclusively completed orders.

```dax
Average Completed Order Value =
DIVIDE(
    [Completed Sales],
    [Completed Orders],
    0
)
```

## 3. Time intelligence and variance analysis

The model uses a dedicated `DateTable` with an active, single-direction, one-to-many relationship to `SalesRawTable[OrderDate]`. A month-year field identifies a unique calendar month and is sorted using a numeric year-month key.

### Previous Month Sales

Evaluates the existing Total Sales measure over the date context shifted back by one month.

```dax
Previous Month Sales =
CALCULATE(
    [Total Sales],
    DATEADD(DateTable[Date], -1, MONTH)
)
```

### MoM Sales Variance

Calculates the dollar change between the current and previous month. Returns blank unless a single month-year is in context and both months have transaction records after removing product dimension filters. Other applicable filters, such as location, remain in effect. If both periods contain records, a missing product-level sales value is treated as zero for the comparison.

```dax
MoM Sales Variance =
VAR CurrentMonthRecords =
    CALCULATE(
        COUNTROWS(SalesRawTable),
        REMOVEFILTERS(ProductsTable)
    )
VAR PreviousMonthRecords =
    CALCULATE(
        COUNTROWS(SalesRawTable),
        REMOVEFILTERS(ProductsTable),
        DATEADD(DateTable[Date], -1, MONTH)
    )
RETURN
IF(
    NOT HASONEVALUE(DateTable[Month Year])
        || NOT (CurrentMonthRecords > 0)
        || NOT (PreviousMonthRecords > 0),
    BLANK(),
    COALESCE([Total Sales], 0)
        - COALESCE([Previous Month Sales], 0)
)
```

### MoM Sales Growth %

Expresses the month-over-month dollar variance as a percentage of previous-month sales. Reuses the variance measure's reporting-period checks and returns blank when the comparison is unavailable or the prior sales denominator is zero or blank. A product with prior-month sales and no current-month sales can show -100% when both reporting periods have records overall in the applicable context.

```dax
MoM Sales Growth % =
DIVIDE(
    [MoM Sales Variance],
    [Previous Month Sales]
)
```

## 4. Report reconciliation examples

The following values were checked against the report's displayed results with no product or location restriction. These are reconciliation examples, not an independent test of every possible filter context.

| Metric | Reported result |
| --- | ---: |
| Transaction records after deduplication | 72 |
| Distinct orders | 54 |
| Total units | 337 |
| Total sales | $394,332.24 |
| Completed orders (at least one completed transaction) | 39 |
| Order completion percentage (as defined above) | 72.22% |
| Completed sales | $293,229.48 |
| Completed sales percentage | 74.36% |
| Average order value | $7,302.45 |
| Average completed order value | $7,518.70 |
| Average units per order | 6.24 |

| Reporting period | Current sales | Previous month sales | MoM variance | MoM growth |
| --- | ---: | ---: | ---: | ---: |
| January 2026 | $50,853.85 | — | — | — |
| February 2026 | $41,265.75 | $50,853.85 | -$9,588.10 | -18.85% |
| March 2026 | $79,523.90 | $41,265.75 | +$38,258.15 | +92.71% |
| April 2026 | $41,477.15 | $79,523.90 | -$38,046.75 | -47.84% |

## 5. Business definitions and data limitations

- **Pricing:** `UnitPrice` is defined in the source data dictionary as the selling price per unit. Recorded discount percentages do not consistently reconcile with product list prices in the inspected examples. The sales measure therefore uses the recorded selling price without applying discounts a second time. Missing discount values are retained, not assumed to be zero.
- **Transaction status:** Total Sales and Total Units include completed, pending and cancelled records. Total Sales is not a measure of recognized revenue or cash collected. Completed Sales isolates completed transactions.
- **Mixed-status orders:** An order ID can appear on multiple transaction rows with different statuses. Completion metrics count orders with at least one completed transaction rather than requiring every line to be completed.
- **Status filters:** The explicit `CALCULATE` status condition in the completed measures replaces an existing filter on the same status column. These measures are intended for the report's product, location and date analysis, not for an arbitrary status slicer without additional validation.
- **Reporting coverage:** The latest recorded order date is August 7, 2026. August may be a partial reporting period; its reported -74.73% month-over-month change should not be interpreted as a full-month decline without confirming coverage.
- **Date granularity:** The current report contains data from one year. The month-year guard makes variance comparisons safer across years, but month-name-only visuals would need a year filter or month-year grouping if additional years are added. The previous-month measure is meaningful under a suitable date context; its grand total is not a single monthly comparison.
- **Scope:** This document focuses on the 13 core measures. Visual-only color measures, dynamic labels, and other supporting calculations are not exhaustively listed.
