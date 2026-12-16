# Customer Sales and Retention Analysis

## Project Overview

This project analyses customer-level sales data to evaluate customer value, purchasing behaviour, revenue contribution, profitability, and repeat-purchase patterns using Microsoft Excel.

The analysis transforms raw transaction records into structured customer-level insights and a management dashboard to support data-driven business decisions.

## Business Objectives

- Analyse customer purchasing behaviour and transaction history.
- Segment customers based on revenue contribution.
- Evaluate customer profitability and average order value.
- Identify purchasing frequency and repeat-purchase patterns.
- Assess customer repeat-purchase rates across value segments.
- Develop a dashboard highlighting important customer performance indicators.

## Dataset Description

The project uses a synthetic customer sales dataset containing:

- 500 sales transactions.
- 100 unique customers.
- Transaction dates covering January 2025 to December 2025.
- Customer identifiers and transaction details.
- Product quantities, prices, discounts, revenue, cost, and profit.

## Data Preparation and Validation

The raw dataset was inspected and validated before customer-level analysis.

Key validation activities included:

- Duplicate and unique record checks.
- Missing-value inspection.
- Date validation.
- Quantity and pricing validation.
- Revenue and profit calculation checks.
- Profit margin validation.
- Customer-level order count reconciliation.
- Customer revenue and profit reconciliation.

All 60 documented data inspection checks passed.

## Customer Analysis

The analysis included:

- Customer-level revenue and profit calculations.
- Average order value.
- First and last purchase dates.
- Customer activity days.
- Customer revenue ranking.
- Revenue contribution by customer.
- Customer value segmentation.
- Purchase frequency classification.
- Repeat-purchase analysis.

### Customer Value Segmentation

Customers were classified into three groups:

| Segment | Customer Count | Revenue Contribution |
|---|---:|---:|
| High Value | 20 | 43.72% |
| Medium Value | 40 | 43.28% |
| Low Value | 40 | 13.00% |
| **Total** | **100** | **100%** |

## Key Findings

- Total customer revenue was ₦629,741.11.
- Total customer profit was ₦174,933.14.
- 91% of customers made repeat purchases.
- High-value customers generated 43.72% of total revenue.
- Medium-value customers generated 43.28% of total revenue.
- Nine customers made only one purchase, all within the low-value segment.
- High-value customers averaged 9.5 orders, compared with 2.5 orders among low-value customers.

## Customer Dashboard

The final dashboard presents five key visualisations:

1. Customer Distribution by Value Segment.
2. Revenue Contribution by Customer Value Segment.
3. Customer Purchase Frequency Distribution.
4. Repeat Purchase Rate by Customer Value Segment.
5. Average Profit per Customer by Segment.

![Customer Dashboard](evidence/dashboard/01_customer_dashboard_overview.png)

## Tools and Techniques

**Primary tool:** Microsoft Excel 2019

Techniques used:

- Data cleaning and validation.
- Excel formulas and functions.
- `COUNTIF`, `SUMIF`, `INDEX`, `MATCH`, `RANK`, `AVERAGEIF`, `MINIFS`, and `MAXIFS`.
- Customer segmentation.
- Customer-level aggregation.
- Data reconciliation.
- Charts and dashboard development.

## Project Files

| Folder/File | Description |
|---|---|
| `data/` | Final Excel analysis workbook. |
| `documentation/` | Project methodology, validation results, findings, and recommendations. |
| `evidence/dashboard/` | Final dashboard screenshot. |
| `evidence/data_quality/` | Data inspection, validation, segmentation, and retention evidence. |

## Project Limitations

- The dataset is synthetic and does not represent actual company or customer records.
- The analysis covers a single calendar year, so repeat-purchase behaviour should not be interpreted as confirmed long-term customer retention.
- Customer value segments are based on project-defined revenue rankings.
- Estimated purchase intervals are analytical proxies rather than exact averages of consecutive transaction gaps.

## Conclusion

This project demonstrates practical Excel skills in data preparation, validation, customer-level analysis, segmentation, business interpretation, and dashboard development.

The resulting analysis provides insights into customer value, revenue concentration, profitability, and repeat-purchase behaviour.
