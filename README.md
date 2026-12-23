# Vendor Performance Analysis

Exploratory data analysis and a Power BI dashboard on vendor sales, inventory and profitability in retail and wholesale.

![Vendor Performance Dashboard](images/dashboard.png)

## Business Problem
Inefficient pricing, poor inventory turnover and vendor dependency reduce profit. This project aims to:

- Identify underperforming brands that need pricing or promotional changes
- Find the top vendors by sales and gross profit
- Measure the effect of bulk purchasing on unit cost
- Assess inventory turnover
- Compare profitability of high- and low-performing vendors

## Approach
1. Summary statistics and outlier review
2. Filtering out rows with gross profit ≤ 0, profit margin ≤ 0 or zero sales quantity
3. Correlation analysis
4. Confidence intervals and hypothesis testing on profit margins
5. Power BI dashboard

## Key Findings
- **198 brands** have low sales but high profit margins.
- The **top 10 vendors account for 65.69%** of purchases, a concentration risk.
- Large orders have a **72% lower unit price** than small ones ($10.78 vs $39.06).
- **$2.71M** of capital is tied up in unsold inventory.
- Low-performing vendors have higher margins (mean 41.55%, 95% CI 40.48–42.62%) than top vendors (mean 31.17%, 95% CI 30.74–31.61%). The difference is statistically significant.

## Dashboard Highlights
| Metric | Value |
|---|---|
| Total Sales | $441.41M |
| Total Purchase | $307.34M |
| Gross Profit | $134.07M |
| Profit Margin | 38.7% |
| Unsold Capital | $2.71M |

## Recommendations
- Reprice or promote low-sales, high-margin brands
- Diversify vendors
- Use bulk purchasing while controlling inventory levels
- Clear slow-moving stock and adjust purchase quantities
- Improve marketing and distribution for low-performing vendors

## Tools
Power BI

## Repository Contents
- `README.md`: project overview
- `images/dashboard.png`: dashboard screenshot
- `Vendor_performance_project_Report__EDA_.docx`: full report
