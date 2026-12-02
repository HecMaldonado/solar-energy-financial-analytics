# Analytical Findings — Solar Equipment Sales

## Scope

This analysis uses a simulated solar-equipment sales dataset created for Power BI practice. The cleaned sales table contains 72 transaction records, representing 54 distinct orders, across eight products and six locations. The latest recorded order date is August 7, 2026. Findings describe this dataset, not actual business results or solar-energy production.

## 1. Overall sales and order performance

| Metric | Result |
| --- | ---: |
| Total recorded sales value | $394,332.24 |
| Distinct orders | 54 |
| Units recorded | 337 |
| Average order value | $7,302.45 |
| Completed transaction sales | $293,229.48 |
| Completed sales share | 74.36% |
| Orders containing at least one completed transaction | 39 |
| Share of orders containing at least one completed transaction | 72.22% |

Total sales includes all recorded transaction statuses, including pending and cancelled transactions. Completed sales includes only transactions marked Completed. The difference of $101,102.76 represents recorded sales value associated with other statuses; it should not be interpreted as collectible revenue or lost sales without additional information.

## 2. Product and category concentration

| Category | Recorded sales |
| --- | ---: |
| Storage | $205,510.39 |
| Inverters | $131,783.11 |
| Solar | $29,981.91 |
| Racking | $27,056.83 |

Storage accounted for approximately 52.12% of recorded sales. The Battery Module 10kWh ($154,795.76) and Hybrid Inverter 8kW ($115,033.26) together represented approximately 68.43% of total recorded sales.

**Business implication:** Sales value is concentrated in a small number of products. In a real business, this would justify monitoring inventory availability, product margins and demand concentration before making purchasing or stocking decisions. High sales value alone does not establish high profitability.

## 3. Monthly performance

| Month (2026) | Recorded sales | MoM growth |
| --- | ---: | ---: |
| January | $50,853.85 | N/A |
| February | $41,265.75 | -18.85% |
| March | $79,523.90 | +92.71% |
| April | $41,477.15 | -47.84% |
| May | $46,888.78 | +13.05% |
| June | $66,451.00 | +41.72% |
| July | $54,182.43 | -18.46% |
| August | $13,689.38 | -74.73% |

March was the highest recorded sales month. Sales rose by $38,258.15 compared with February before declining by $38,046.75 in April.

August's reported decline should be treated cautiously: the last recorded order is dated August 7, and full-month coverage is not established. A fairer comparison would use equivalent month-to-date reporting periods if data coverage can be verified. January has no prior-month comparison in the dataset.

## 4. Drivers of March sales growth

| Category | March vs. February sales variance |
| --- | ---: |
| Storage | +$59,308.05 |
| Racking | -$382.05 |
| Solar | -$1,216.40 |
| Inverters | -$19,451.45 |
| **Net change** | **+$38,258.15** |

The waterfall analysis shows that the increase in storage sales more than offset decreases in the other three categories. This identifies the principal contributor to the overall increase rather than attributing growth to all products equally.

**Business implication:** In a real business, investigate whether the storage increase was driven by changes in sales volume, selling prices, customer mix or individual large orders. The available results identify the contributor but do not establish the underlying cause.

## 5. Data quality and interpretation

- Duplicate transaction IDs were removed in Power Query; the cleaned preview showed 72 unique transaction IDs and no reported column errors.
- Customer type, payment method and order status text were standardized. Missing sales representative values were replaced with `Unknown`.
- Missing discount percentages were preserved. Sample transactions showed that discount percentages did not always reconcile with list prices. The analysis therefore uses the recorded selling price (`UnitPrice`) without reapplying the discount.
- Orders can contain multiple transaction rows with different statuses. The order completion KPI counts orders with at least one completed transaction, not necessarily fully completed orders.
- Sales totals and unit counts include all statuses unless explicitly filtered. Distinct order counts should not be added across categories or locations because the same order can appear in multiple groups.
- No full-month reporting coverage is assumed for August. The simulated dataset is small and should not be used to infer seasonality, forecast demand or establish causal relationships.

## Conclusion

The report demonstrates how transaction-level data can be transformed into financial and operational KPIs, product and location analysis, month-over-month comparisons and category-level variance explanations. Its interactive filters, drillthrough page and supporting transaction table allow users to investigate summary results while preserving visibility into the underlying records.

For a real deployment, priorities would include confirming the business definitions of completed orders and recorded sales, validating pricing and discount rules, and establishing reporting-period completeness before using the findings for operational decisions.
