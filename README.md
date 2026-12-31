Sales-Performance-and-Profitability-Analysis
Business sales and profitability analysis using Python, exploring revenue trends, cost of sales, gross profit, pricing, sales volume and price elasticity of demand to support business decision-making.

# Sales Performance and Profitability Analysis
### Sales Case Study — Pricing, Sales Volume and Price Elasticity of Demand

An exploratory business analytics project that uses Python and Databricks to investigate sales performance, the relationship between pricing and sales volume, and persistent gross losses.

**Author:** Tobani Kanise  
**Analysis period:** 30 December 2013 – 16 November 2016  
**Project type:** Exploratory Data Analysis (EDA), profitability analysis and business insights

[View the Python analysis notebook](1Sales_Case_Study.xlsx 2026-07-30 16_38_49 (1).ipynb)

## Table of Contents

- [About the Project](#about-the-project)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Analysis Workflow](#analysis-workflow)
- [Dataset](#dataset)
- [Data Review and Preparation](#data-review-and-preparation)
- [Business Metrics and Calculations](#business-metrics-and-calculations)
- [Business Performance Summary](#business-performance-summary)
- [Exploratory Data Analysis](#exploratory-data-analysis)
  - [Daily Selling Price](#daily-selling-price)
  - [Daily Quantity Sold](#daily-quantity-sold)
  - [Daily Gross Profit](#daily-gross-profit)
  - [Daily Price and Quantity Relationship](#daily-price-and-quantity-relationship)
- [Monthly Data Coverage](#monthly-data-coverage)
- [Monthly Sales Performance](#monthly-sales-performance)
- [Cost and Profitability Analysis](#cost-and-profitability-analysis)
  - [Selling Price versus Cost per Unit](#selling-price-versus-cost-per-unit)
  - [Gross Profit per Unit and Gross Margin](#gross-profit-per-unit-and-gross-margin)
  - [Best and Worst Performing Months](#best-and-worst-performing-months)
- [Correlation Analysis](#correlation-analysis)
- [Price Elasticity of Demand](#price-elasticity-of-demand)
  - [Midpoint Method](#midpoint-method)
  - [Monthly PED Results](#monthly-ped-results)
  - [Sensitivity Analysis](#sensitivity-analysis)
- [Promotional Period Analysis](#promotional-period-analysis)
- [Key Findings and Business Insights](#key-findings-and-business-insights)
- [Business Recommendations](#business-recommendations)
- [Tools Used](#tools-used)
- [Project Structure](#project-structure)
- [How to Run the Analysis](#how-to-run-the-analysis)
- [Project Limitations](#project-limitations)
- [Conclusion](#conclusion)
- [Author](#author)

---

## About the Project

This project analyses historical daily sales data to evaluate the financial and operational performance of a business. It explores the relationships between sales revenue, cost of sales, quantities sold, average selling prices and gross profitability.

The business generated substantial revenue during the study period but recorded an overall gross loss. The analysis was designed to understand when those losses occurred, how unit profitability changed and what the observed price–quantity relationships could mean for future business decisions.

The project follows an analytical process that includes data inspection, cleaning, feature engineering, business metric calculation, daily and monthly trend analysis, correlation analysis, exploratory price elasticity of demand (PED), visualisation and recommendations.

## Business Problem

The business generated approximately **R186.91 million in revenue**, yet incurred approximately **R194.03 million in cost of sales**. This resulted in a gross loss of **R7.12 million** before other expenses.

The main business problem is therefore not simply how to increase sales, but how to improve profitability while balancing selling prices, sales volumes and costs.

Management needs to understand whether higher sales volumes are associated with better financial performance and whether selling prices adequately recover the cost of goods sold.

## Project Objectives

The main objectives are to:

1. Calculate total revenue, cost of sales, quantity sold and gross profit.
2. Determine the weighted average selling price and weighted average cost per unit.
3. Analyse daily and monthly sales, pricing and profitability trends.
4. Identify profitable and loss-making periods.
5. Compare the best and worst months using revenue, volume, selling price, cost and unit profitability.
6. Investigate relationships between selling prices, quantity sold and gross profit.
7. Assess exploratory price elasticity using the midpoint method and sensitivity analysis.
8. Identify the information required to evaluate promotional effectiveness reliably.
9. Develop evidence-based recommendations to improve gross profitability.

## Analysis Workflow

The workflow below summarises the analytical process implemented in the notebook.

```mermaid
flowchart TD
    A[Define business problem] --> B[Load and inspect Excel dataset]
    B --> C[Clean and validate data]
    C --> D{Data quality checks passed?}
    D -->|No| C
    D -->|Yes| E[Calculate business metrics]
    E --> F[Analyse daily patterns and overall KPIs]
    F --> G[Aggregate monthly sales and check calendar coverage]
    G --> H[Compare complete months and unit profitability]
    H --> I[Investigate price, volume and gross profit relationships]
    I --> J[Estimate observed monthly PED and test sensitivity]
    J --> K[Visualise and interpret the findings]
    K --> L[Develop recommendations and document limitations]
```

This structure ensures that business conclusions are based on checked data and consistently calculated metrics.

## Dataset

The analysis uses an Excel workbook named `Sales_Case_Study_2021_1.xlsx`. The notebook loads the file using Pandas in Databricks or in a local Python environment.

### Dataset Overview

| Characteristic | Description |
| --- | --- |
| Original data source | Excel workbook (.xlsx) |
| Recorded observations | 1,053 |
| Original columns | 4 |
| Start date | 30 December 2013 |
| End date | 16 November 2016 |
| Recorded calendar months | 36 |
| Complete calendar months for comparison | 34 |
| Currency | South African Rand (R) |

### Dataset Columns

| Column | Description |
| --- | --- |
| `Date` | Date of the recorded daily sales observation |
| `Sales` | Total sales revenue for that observation, in rand |
| `Cost Of Sales` | Cost of goods sold, in rand |
| `Quantity Sold` | Number of units sold |

The dataset does not identify individual products, customers, stores, discounts or confirmed promotional periods.

**Source verification:** The raw Excel workbook was not available when the organised notebook and this documentation were prepared. The daily results and charts were retained from the original notebook export. The overall and monthly figures, correlations and PED results were independently reconciled or recomputed from the original notebook's saved monthly aggregation tables. The raw workbook is needed to refresh and verify every daily calculation from source.

## Data Review and Preparation

The dataset was reviewed before the financial metrics were calculated.

The preparation process included:

- Checking the required column names.
- Converting the date column into a consistent datetime format.
- Converting sales, cost and quantity fields to numeric data types.
- Checking missing values and duplicate records.
- Checking invalid dates, non-positive sales and quantities, and negative costs.
- Sorting observations chronologically.
- Checking monthly coverage using distinct recorded dates.

### Data Quality Results

| Validation check | Reported issues |
| --- | ---: |
| Missing values in Date, Sales, Cost Of Sales or Quantity Sold | 0 |
| Duplicate records | 0 |
| Invalid dates | 0 |
| Zero or negative sales | 0 |
| Negative cost of sales | 0 |
| Zero or negative quantity sold | 0 |

The supplied notebook reports no flagged issues for these checks and no observations were removed.

**Business usefulness:** Checking data quality before calculating financial ratios reduces the risk of misleading results. A negative gross profit is a genuine analytical result when costs exceed revenue; it is not automatically a data error.

## Business Metrics and Calculations

The following metrics were derived using the original data fields.

| Metric | Formula | Business purpose |
| --- | --- | --- |
| Selling price per unit | Sales ÷ Quantity sold | Measures realised average revenue per unit |
| Cost per unit | Cost of sales ÷ Quantity sold | Measures average direct cost per unit |
| Gross profit | Sales − Cost of sales | Measures revenue remaining after cost of sales |
| Gross profit per unit | Gross profit ÷ Quantity sold | Measures gross return or loss per unit |
| Gross profit margin (%) | Gross profit ÷ Sales × 100 | Measures gross profitability relative to revenue |

The notebook uses a reusable calculation function so the same definitions are applied consistently to daily, monthly and overall data.

### Weighted Average Selling Price

The weighted average selling price is calculated as total sales divided by total units sold, not as an unweighted average of daily selling prices.

```python
total_sales = df["Sales"].sum()
total_quantity = df["Quantity Sold"].sum()

average_unit_price = total_sales / total_quantity

print(f"Average Unit Selling Price: R{average_unit_price:.2f}")
```

**Result:** R35.40 per unit.

This method gives each sold unit the appropriate weight. A simple average of daily price ratios would give a low-volume day the same influence as a high-volume day and does not represent average realised revenue per unit across the full study period.

The same weighted approach is used for cost per unit and gross profit per unit. Overall and monthly gross margin rates are calculated from aggregated gross profit and revenue, not by averaging daily percentages.

## Business Performance Summary

The following KPIs include all recorded observations, including the valid data from the two partial months.

| Key performance indicator | Result |
| --- | ---: |
| Total sales revenue | R186,909,828.26 |
| Total cost of sales | R194,026,109.45 |
| Total quantity sold | 5,279,872 units |
| Total gross profit | −R7,116,281.19 |
| Weighted average selling price | R35.40 per unit |
| Weighted average cost | R36.75 per unit |
| Gross profit per unit | −R1.35 |
| Gross profit margin | −3.81% |

![Overall weighted average selling price compared with weighted average cost](screenshots/selling-price-vs-unit-cost.png)

*Figure 1. Overall weighted unit economics, all recorded dates.*

### Business Insight

The weighted average unit cost exceeded the weighted average selling price by approximately R1.35. For every R100 of recorded revenue, the business incurred approximately R103.81 in cost of sales, resulting in a gross loss of R3.81.

This demonstrates that high revenue and sales volumes do not necessarily indicate financial success. Management should monitor the amount earned after direct product costs alongside revenue and volume.

## Exploratory Data Analysis

Daily analysis was conducted to identify short-term variations and unusual patterns that might be hidden by monthly aggregation. The following charts are actual saved outputs from the analysis notebook.

### Daily Selling Price

![Daily selling price per unit over time](screenshots/daily-selling-price.png)

*Figure 2. Daily selling price per unit.*

The chart shows how the realised average selling price changed over the study period, with noticeable fluctuations and shifts in price levels.

**Business usefulness:** Monitoring selling-price movements helps management identify periods requiring further investigation and assess whether pricing changes coincide with changes in volume or costs.

### Daily Quantity Sold

![Daily quantity sold over time](screenshots/daily-quantity-sold.png)

*Figure 3. Daily sales volume.*

Sales volume fluctuated substantially across recorded days, indicating differences in sales activity.

**Business usefulness:** Quantity sold can be used for stock and operational planning. Unusually high or low sales days should be investigated alongside pricing, availability and promotional information.

### Daily Gross Profit

![Daily gross profit and zero reference line](screenshots/daily-gross-profit.png)

*Figure 4. Daily gross profit and the zero-gross-profit reference.*

The gross profit series contains both profitable and loss-making days, including periods of substantial negative gross profit.

**Business usefulness:** Management can identify dates when cost of sales exceeded revenue and investigate the contributing factors.

The red zero reference is the point at which sales equal cost of sales; it is not the overall business break-even point because operating expenses are excluded.

### Daily Price and Quantity Relationship

![Daily selling price versus quantity sold scatter plot](screenshots/daily-price-vs-quantity.png)

*Figure 5. Daily selling price versus quantity sold.*

The scatter plot suggests that higher selling prices tend to coincide with lower quantities sold, although the relationship varies.

**Business usefulness:** The chart motivates a more structured analysis of the price–quantity relationship. It does not demonstrate that price changes alone caused changes in demand.

## Monthly Data Coverage

Before comparing monthly results, the number of distinct recorded dates was assessed against the expected number of calendar days.

Two months in the source data are incomplete:

| Month | Recorded days | Expected days | Unrecorded calendar days |
| --- | ---: | ---: | ---: |
| December 2013 | 2 | 31 | 29 |
| November 2016 | 16 | 30 | 14 |

The 34 complete months from January 2014 to October 2016 were used in monthly performance comparisons, correlations and PED analysis. Both partial months remain included in the overall KPIs and daily analysis.

**Business usefulness:** A partial month's revenue or quantity is not directly comparable with a complete month's total. Excluding the two boundary months from these comparisons avoids creating misleading trends while preserving all valid observations.

Unrecorded calendar days outside the observed study window have not been assumed to have zero sales.

## Monthly Sales Performance

Monthly sales, quantities sold, selling prices and gross profit were examined using the same complete-month sample.

![Four monthly charts showing sales revenue, quantity, selling price and gross profit](screenshots/monthly-performance-trends.png)

*Figure 6. Monthly business performance across 34 complete months.*

| Performance indicator | Complete-month result |
| --- | --- |
| Highest monthly revenue | August 2014 — R10,010,378.29 |
| Lowest monthly revenue | October 2016 — R2,329,172.70 |
| Highest monthly quantity | August 2014 — 310,572 units |
| Lowest monthly quantity | October 2016 — 56,667 units |
| Lowest weighted monthly selling price | September 2014 — R32.15 |
| Highest weighted monthly selling price | October 2016 — R41.10 |

### Business Insight

Sales volumes were generally higher in 2014 and lower during later periods. Most complete months had negative gross profits, although profitability improved in several months towards the end of the observed period.

October 2016 recorded the lowest sales volume and total revenue among complete months, yet it also recorded the highest gross profit. This is important because revenue and profitability can move in different directions.

## Cost and Profitability Analysis

### Selling Price versus Cost per Unit

![Monthly weighted selling price and cost per unit](screenshots/monthly-price-vs-cost.png)

*Figure 7. Monthly weighted average selling price compared with cost per unit.*

The difference between selling price and cost per unit represents gross profit per unit. When the cost line is above the price line, the business experiences an average gross loss per unit for that month.

Costs exceeded selling prices during most of the complete months, particularly in 2015.

**Business usefulness:** This comparison can help management monitor the unit cost–price gap and investigate whether changes in sourcing, pricing or product mix might improve gross margins.

### Gross Profit per Unit and Gross Margin

![Monthly gross profit per unit and gross profit margin](screenshots/monthly-profitability.png)

*Figure 8. Monthly gross profit per unit and gross margin.*

| Month classification | Number | Share |
| --- | ---: | ---: |
| Gross-profitable months | 7 | 20.59% |
| Gross-loss-making months | 27 | 79.41% |
| Zero gross-profit months | 0 | 0.00% |
| Total complete months | 34 | 100.00% |

**Business insight:** Approximately four out of five complete months recorded gross losses. The profitability problem was therefore recurring rather than limited to one unusual month.

Gross profit per unit makes months with different quantities sold easier to compare. Gross margin measures the proportion of revenue retained after cost of sales.

### Best and Worst Performing Months

The best and worst complete months were identified separately by total gross profit and gross profit per unit. The same two months ranked at the extremes on both measures.

| Metric | Worst: November 2015 | Best: October 2016 |
| --- | ---: | ---: |
| Sales revenue | R6,538,148.88 | R2,329,172.70 |
| Cost of sales | R7,138,833.45 | R2,109,211.06 |
| Quantity sold | 185,868 | 56,667 |
| Weighted selling price per unit | R35.18 | R41.10 |
| Weighted cost per unit | R38.41 | R37.22 |
| Gross profit per unit | −R3.23 | R3.88 |
| Total gross profit | −R600,684.57 | R219,961.64 |
| Gross profit margin | −9.19% | 9.44% |

The difference in gross profit between the two observed months was **R820,646.21** (calculated from the full-precision aggregates).

### Interpretation

November 2015 generated substantially higher sales revenue and volume, but the weighted cost per unit exceeded the weighted selling price.

October 2016 generated less revenue and sold fewer units, yet its selling price exceeded its unit cost. It achieved a positive gross margin of 9.44%.

**Business usefulness:** Management should evaluate the profitability of sales, not just their volume. The observed improvement could reflect price, cost, product mix or other business conditions; the dataset does not establish which factors caused it.

## Correlation Analysis

Pearson correlation coefficients were calculated using the 34 complete months to describe the strength and direction of linear relationships.

![Monthly selling price versus quantity sold and gross profit scatter plots](screenshots/price-quantity-profit-relationships.png)

*Figure 9. Price–quantity and price–gross-profit relationships.*

| Variables compared | Correlation | Interpretation |
| --- | ---: | --- |
| Selling price and quantity sold | -0.6995 | Substantial negative association |
| Selling price and gross profit | +0.2778 | Weak positive association |
| Cost per unit and gross profit | -0.2113 | Weak negative association |
| Quantity sold and gross profit | -0.6727 | Substantial negative association |
| Sales revenue and gross profit | -0.7299 | Strong negative association |

### Business Insight

Higher selling prices tended to coincide with lower sales volumes, while higher sales volumes and revenue tended to coincide with lower gross profit in this sample.

Management should therefore assess pricing and sales targets in conjunction with costs and margins.

These correlations do not establish causation. Gross profit and revenue are mathematically connected to costs, price and quantity. Product mix, seasonal patterns and other factors may also affect the observed relationships.

## Price Elasticity of Demand

Price elasticity of demand (PED) measures the percentage responsiveness of quantity demanded to a percentage change in price, holding other demand factors constant.

Because the dataset records aggregate sales and does not control for underlying demand factors, its PED values are **exploratory observed price–quantity change ratios**, not reliable causal estimates of demand elasticity.

### Midpoint Method

The midpoint (arc elasticity) method calculates each percentage change relative to the average of the two observations.

```text
Midpoint price change (%) =
    (P2 − P1) / ((P2 + P1) / 2) × 100

Midpoint quantity change (%) =
    (Q2 − Q1) / ((Q2 + Q1) / 2) × 100

Observed PED = midpoint quantity change / midpoint price change
```

Where P1 and P2 are weighted selling prices for two consecutive complete months, and Q1 and Q2 are the corresponding monthly quantities sold.

Example Python implementation using the monthly data:

```python
price = monthly["Selling Price Per Unit"]
quantity = monthly["Quantity Sold"]

# Compare only consecutive calendar months.
consecutive = pd.Series(
    monthly.index.asi8, index=monthly.index
).diff().eq(1)

price_change = (
    100 * price.diff() / ((price + price.shift(1)) / 2)
).where(consecutive)

quantity_change = (
    100 * quantity.diff() / ((quantity + quantity.shift(1)) / 2)
).where(consecutive)

ped = (
    quantity_change / price_change.replace(0, np.nan)
).replace([np.inf, -np.inf], np.nan)
```

The original daily exploratory ratios were highly unstable because tiny changes in unit price sometimes produced very large results. The main analysis therefore uses consecutive complete calendar months.

### Monthly PED Results

| Classification | Observations | Share |
| --- | ---: | ---: |
| Elastic observations (negative PED with magnitude > 1) | 23 | 69.70% |
| Inelastic observations (negative PED with magnitude < 1) | 0 | 0.00% |
| Unit elastic | 0 | 0.00% |
| Zero quantity response | 0 | 0.00% |
| Positive PED observations | 10 | 30.30% |
| Valid comparisons | 33 | 100.00% |

![Observed monthly PED classifications](screenshots/monthly-ped-classifications.png)

*Figure 10. Distribution of observed monthly PED classifications.*

| Descriptive measure | Result |
| --- | ---: |
| Mean observed PED | +1.06 |
| Median observed PED | -6.71 |
| Minimum observed PED | -26.43 |
| Maximum observed PED | +104.45 |

The positive ratios indicate that price and quantity moved in the same direction on some occasions. They are reported separately rather than classified as ordinary elastic demand.

The discrepancy between the positive mean and negative median highlights the effect of extreme ratios.

**Business usefulness:** Pricing changes should be evaluated together with volume, revenue and margin. It would be incorrect to interpret the median as proof that increasing price by 1% causes demand to fall by 6.71%.

### Sensitivity Analysis

A small denominator can create extreme PED values. For example, September 2014 produced an observed ratio of approximately +104.45 following a midpoint monthly price change of just −0.2543%.

To assess sensitivity, observations with small absolute price changes were progressively excluded from the exploratory sample.

| Minimum absolute price change | Observations | Excluded | Mean PED | Median PED | Elastic share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.0% | 33 | 0 | +1.06 | -6.71 | 69.70% |
| 0.5% | 31 | 2 | -2.69 | -6.84 | 74.19% |
| 1.0% | 27 | 6 | -5.55 | -7.16 | 81.48% |
| 2.0% | 24 | 9 | -6.95 | -7.20 | 87.50% |

![Observed mean and median PED across price-change thresholds](screenshots/ped-sensitivity-analysis.png)

*Figure 11. Sensitivity of exploratory PED to minimum absolute price-change thresholds.*

The mean changes considerably as small-price-change observations are excluded, whereas the median remains negative and relatively stable between −6.71 and −7.20.

The median is therefore a more stable descriptive statistic in these particular samples. However, each threshold creates a different sample and cannot be assumed to improve the accuracy of a true elasticity estimate.

The thresholds are exploratory choices, not official statistical standards. No raw observations were deleted.

## Promotional Period Analysis

Identifying promotional periods requires evidence of planned discounts or promotion dates, normal selling prices and a suitable comparison baseline.

The available dataset contains only daily sales, costs, quantities and dates. It does not include a promotion flag, a discount schedule or product-level pricing.

Consequently, **verified promotional windows and promotion-specific PED have not been calculated in this project**. A fall in the average selling price may reflect a change in product mix or other factors rather than a promotion.

### Proposed Method for Future Promotional Evaluation

If confirmed promotion records become available:

1. Define the start and end dates for each promotion.
2. Identify comparable pre-promotion or matched non-promotional periods.
3. Compare selling prices, quantities, revenue, cost and gross profit across those periods.
4. Adjust comparisons for differing period lengths and relevant demand factors.
5. Calculate midpoint elasticity for the documented promotion and baseline.
6. Evaluate changes in gross profit and margin alongside sales responses.

This is a proposed extension, not an analysis already completed with the supplied data.

## Key Findings and Business Insights

| Key finding | Business interpretation |
| --- | --- |
| Gross loss of R7.12 million and a gross margin of −3.81% | Revenue did not recover the recorded cost of sales. |
| Weighted price of R35.40 was below weighted unit cost of R36.75 | The average recorded unit generated a gross loss of R1.35. |
| 27 of 34 complete months were loss-making (79.41%) | The issue was recurring, requiring continued monitoring. |
| October 2016 had the lowest complete-month sales but highest gross profit | High sales volume alone is not a sufficient profitability measure. |
| Monthly price–quantity correlation of −0.6995 | Prices and revenue should be evaluated against changes in volume. |
| Median observed monthly PED of −6.71 | The historical price–quantity relationship warrants further investigation, not a causal pricing forecast. |
| No confirmed promotion information | Promotion-specific conclusions require additional data. |

## Business Recommendations

### 1. Investigate and Reduce Cost of Sales

The average cost of sales per unit was approximately R1.35 above the weighted selling price. Management should investigate cost components, supplier terms and possible operational efficiencies while maintaining product quality.

### 2. Review Pricing Carefully

The negative price–quantity association suggests that sales volume should be monitored closely during price changes. Controlled pricing tests with comparable products and periods could provide stronger evidence than historical aggregate correlations.

Avoid blanket price increases based on the exploratory PED ratio alone.

### 3. Prioritise Profitable Sales

Evaluate sales targets using gross profit, gross margin and unit profitability alongside revenue and sales volume. Selling more units at a negative gross margin can increase gross losses.

### 4. Investigate the Best and Worst Months

Compare the business conditions in October 2016 and November 2015. Investigate changes in product mix, sourcing, unit costs, pricing and any documented promotions.

### 5. Implement Regular Performance Monitoring

Track the following indicators consistently:

- Total revenue and cost of sales.
- Quantity sold.
- Weighted selling price and cost per unit.
- Gross profit and gross profit per unit.
- Gross profit margin.
- Observed changes in price and sales volume.

### 6. Improve Future Data Collection

Collect product-level sales, costs, confirmed promotions, discounts, stock availability, competitor pricing and other demand-related information. These fields would help management evaluate product profitability and develop better-supported pricing strategies.

## Tools Used

| Tool | Purpose |
| --- | --- |
| Python | Data processing, analytical calculations and analysis |
| Databricks | Notebook-based data analytics environment |
| Pandas | Excel import, date conversion, cleaning, grouping and aggregation |
| NumPy | Numerical calculations and handling invalid ratios |
| Matplotlib | Line charts, bar charts and scatter plots |
| OpenPyXL | Excel file reading dependency where needed |
| GitHub | Project documentation and portfolio hosting |

The technical implementation is Python/Pandas. No SQL script, Excel pivot-table analysis or external dashboard is claimed as a completed component of this case study.

## Project Structure

The documented files included in the GitHub-ready project bundle are organised as follows:

```text
Sales-Performance-and-Profitability-Analysis/
├── README.md
├── Sales_Case_Study_Final_Organised.ipynb
└── screenshots/
    ├── selling-price-vs-unit-cost.png
    ├── daily-selling-price.png
    ├── daily-quantity-sold.png
    ├── daily-gross-profit.png
    ├── daily-price-vs-quantity.png
    ├── monthly-performance-trends.png
    ├── monthly-price-vs-cost.png
    ├── monthly-profitability.png
    ├── price-quantity-profit-relationships.png
    ├── monthly-ped-classifications.png
    └── ped-sensitivity-analysis.png
```

The screenshots are original chart outputs extracted from the supplied organised notebook.

For reproducibility, add the original authorised workbook at `data/Sales_Case_Study_2021_1.xlsx`, if it may be shared. The raw workbook is not included in this bundle. This structure describes the supplied bundle rather than claiming the files have already been uploaded to GitHub.

## How to Run the Analysis

### Databricks

1. Import `Sales_Case_Study_Final_Organised.ipynb` into the Databricks workspace.
2. Ensure the original workbook is available in the configured Databricks Volume or change the workbook path in the loading cell.
3. If required, install the Excel-reading dependency in a separate notebook cell:

```python
%pip install openpyxl
```

4. Run all cells from top to bottom to regenerate results.

### Local Jupyter Environment

Install the necessary Python packages:

```bash
pip install jupyter pandas numpy matplotlib openpyxl
```

Place the original workbook in:

```text
data/Sales_Case_Study_2021_1.xlsx
```

Start Jupyter from the project directory, open the organised notebook and select **Run All**.

The original workbook is required for a complete rerun. Saved outputs allow the existing results to be viewed without it, but they do not replace the raw dataset.

## Project Limitations

- The raw workbook was unavailable during documentation and notebook reorganisation; saved monthly aggregates were used to verify and refresh monthly results.
- Only four original fields are available, limiting product, customer and supplier analysis.
- The dataset lacks confirmed promotions, discount details and other conditions affecting demand.
- Two partial boundary months were excluded from complete-month comparisons but retained in overall results.
- Even complete months differ in duration.
- Quantity sold is an observed sales measure and may differ from unconstrained quantity demanded.
- Correlation and observed price–quantity changes do not establish causation.
- Small price movements may exaggerate calculated PED values.
- Product costs are available only as aggregate cost of sales. Operating expenses and taxes are unavailable, so gross profitability should not be interpreted as net profitability.

## Conclusion

This case study demonstrates how historical sales data can be transformed into business insights using Python, data visualisation and economic analysis.

The business generated considerable revenue but incurred a gross loss of approximately R7.12 million. Average cost per unit exceeded average selling price, and most complete months recorded gross losses.

The comparison of the best and worst performing months illustrates that higher sales volumes do not automatically result in greater gross profitability. The exploratory PED analysis also highlights the importance of understanding potential price–volume trade-offs without assuming a causal relationship from aggregate data.

The main recommendation is to improve unit profitability through evidence-based cost management, careful pricing evaluation and regular gross-margin monitoring, supported by more detailed business data.

## Author

**Tobani Kanise**

Data Analytics | Business & Data Analysis | Agricultural Economics

[GitHub profile](https://github.com/thobanikanise99-source)
