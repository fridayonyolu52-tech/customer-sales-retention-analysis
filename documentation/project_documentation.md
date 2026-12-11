# Project 04: Customer-Level Sales and Customer Behavior Analysis

## 1. Project Overview

This project analyses customer-level sales transactions to understand customer purchasing behaviour, revenue contribution, profitability, purchase frequency, and repeat-purchase patterns.

Using Microsoft Excel, a dataset containing 500 sales transactions from 100 unique customers was inspected, validated, analyzed, and transformed into a customer dashboard.

The analysis focuses on identifying high-value, medium-value, and low-value customers, evaluating purchasing frequency, measuring repeat-purchase behaviour, and generating actionable business insights to support customer relationship management and retention strategies.

**Tools Used:** Microsoft Excel 2019

**Dataset Size:** 500 transactions

**Unique Customers:** 100

**Analysis Period:** January 2025 – December 2025


## 2. Business Objectives

The main objectives of this project are to:

1. Inspect and validate customer sales transaction data to ensure accuracy and consistency.
2. Consolidate transaction records into customer-level summaries.
3. Calculate key customer metrics, including total orders, total revenue, total profit, average order value, and profit margin.
4. Segment customers according to their revenue contribution and purchasing behaviour.
5. Analyze purchase frequency and identify single-purchase and repeat customers.
6. Evaluate customer activity and repeat-purchase patterns across different customer value segments.
7. Develop a dashboard to communicate key findings and support business decision-making.
8. Provide actionable recommendations for customer engagement, retention, and revenue growth.

## 3. Dataset Description

The project uses a synthetic customer sales transaction dataset containing 500 transaction records and 100 unique customers.

The dataset covers the period from January 1, 2025, to December 31, 2025.

Each record represents a sales transaction and contains information relating to customer identification, order dates, product quantities, pricing, discounts, revenue, cost, profit, and profit margin.

### 3.1 Key Dataset Fields

| Field | Description |
|---|---|
| Order_ID | Unique transaction reference |
| Customer_ID | Customer identification number |
| Customer_Name | Customer name |
| Order_Date | Date of transaction |
| Quantity | Number of units purchased |
| Unit_Price | Price per unit |
| Discount | Discount applied to the transaction |
| Revenue | Revenue generated |
| Cost | Cost associated with the transaction |
| Profit | Profit generated |
| Profit_Margin | Profit as a percentage of revenue |

**Dataset Characteristics:**
- Total transactions: 500
- Unique customers: 100
- Analysis period: January–December 2025
- Dataset type: Synthetic data
- Primary tool: Microsoft Excel 2019

The dataset was used for analytical and portfolio demonstration purposes. It does not represent actual customer or business records.

## 4. Data Inspection and Validation

A structured data inspection and validation process was performed before the customer-level analysis.

The original dataset contained 500 transaction records across 14 columns. A total of 60 data inspection checks (Q001–Q060) were completed to assess data quality, numerical accuracy, calculation consistency, and customer-level reconciliation.

### 4.1 Transaction-Level Validation

The following checks were performed:

- Verified the transaction date range, from January 1, 2025, to December 31, 2025.
- Checked quantity values for zero and negative entries.
- Inspected unit prices for invalid zero or negative values.
- Examined discount values to confirm they fell within the expected 0%–15% range.
- Checked revenue, cost, profit, and profit margin for invalid values.
- Recalculated revenue using quantity, unit price, and discount to verify calculation accuracy.
- Verified profit and profit margin calculations against the source transaction data.

### 4.2 Customer-Level Validation

Customer records were consolidated into a list of 100 unique Customer IDs.

The following customer-level checks were completed:

- Verified customer order counts against the original transaction records.
- Reconciled total customer revenue and profit against transaction-level totals.
- Checked average order value calculations.
- Validated first and last purchase dates.
- Checked customer activity-day calculations.
- Verified customer profit margins.
- Classified customers as single-purchase or repeat customers.

### 4.3 Validation Results

The validation process confirmed:

| Validation Metric | Result |
|---|---:|
| Transaction records | 500 |
| Unique customers | 100 |
| Revenue calculation mismatches | 0 |
| Profit calculation mismatches | 0 |
| Customer AOV mismatches | 0 |
| Customer margin mismatches | 0 |
| Invalid customer date relationships | 0 |
| Order count reconciliation difference | 0 |
| Revenue reconciliation difference | 0.00 |
| Profit reconciliation difference | 0.00 |

All 60 data inspection checks were completed with a PASS status.

The validation results established that the transaction and customer-level calculations reconciled successfully, providing a reliable foundation for the subsequent analysis.


## 5. Customer-Level Analysis

After validating the transaction data, the 500 sales records were consolidated into customer-level summaries for 100 unique customers.

Microsoft Excel formulas were used to calculate key performance indicators for each customer.

### 5.1 Customer Performance Metrics

The following metrics were calculated:

| Metric | Description |
|---|---|
| Total Orders | Number of transactions made by each customer |
| Total Revenue | Cumulative revenue generated by each customer |
| Total Profit | Cumulative profit generated by each customer |
| Average Order Value | Average revenue generated per transaction |
| First Purchase Date | Date of the customer's earliest transaction |
| Last Purchase Date | Date of the customer's most recent transaction |
| Activity Days | Number of days between first and last purchase |
| Profit Margin | Customer profit as a percentage of customer revenue |
| Revenue Rank | Customer ranking based on total revenue |
| Revenue Contribution | Percentage of total revenue generated by each customer |

### 5.2 Customer Purchasing Classification

Customers were classified according to their purchasing activity:

- **Single Purchase:** Customers with exactly one transaction.
- **Repeat Customer:** Customers with more than one transaction.

The analysis identified 9 single-purchase customers and 91 repeat customers.

### 5.3 Customer Revenue Segmentation

Customers were grouped into three value segments based on their revenue ranking:

- **High Value:** Revenue ranks 1–20.
- **Medium Value:** Revenue ranks 21–60.
- **Low Value:** Revenue ranks 61–100.

The resulting classification contained:

| Customer Segment | Number of Customers |
|---|---:|
| High Value | 20 |
| Medium Value | 40 |
| Low Value | 40 |
| **Total** | **100** |

These are project-defined segmentation thresholds used to compare customer value and purchasing behaviour.

## 6. Customer Segmentation and Purchase Behaviour Analysis

This stage examined how customers contribute to revenue and profit, how frequently they purchase, and how purchasing behaviour differs across customer value segments.

### 6.1 Revenue Contribution by Customer Segment

| Customer Segment | Customers | Total Revenue | Revenue Contribution |
|---|---:|---:|---:|
| High Value | 20 | 275,304.12 | 43.72% |
| Medium Value | 40 | 272,540.83 | 43.28% |
| Low Value | 40 | 81,896.16 | 13.00% |
| **Total** | **100** | **629,741.11** | **100.00%** |

High-value and medium-value customers together generated approximately 87% of total revenue, demonstrating the importance of retaining and developing these customer groups.

### 6.2 Profit Contribution by Customer Segment

| Customer Segment | Total Profit | Profit Contribution |
|---|---:|---:|
| High Value | 76,264.60 | 43.60% |
| Medium Value | 76,844.37 | 43.93% |
| Low Value | 21,824.17 | 12.48% |
| **Total** | **174,933.14** | **100.00%*** |

*Individual percentages are rounded to two decimal places, so their displayed sum may differ slightly from 100%.*

Medium-value customers generated slightly more total profit than high-value customers, despite having twice as many customers.

### 6.3 Average Revenue and Profit per Customer

| Customer Segment | Average Revenue per Customer | Average Profit per Customer |
|---|---:|---:|
| High Value | 13,765.21 | 3,813.23 |
| Medium Value | 6,813.52 | 1,921.11 |
| Low Value | 2,047.40 | 545.60 |

High-value customers generated approximately 6.72 times the average revenue and 7 times the average profit of low-value customers.

### 6.4 Purchase Frequency Distribution

Customers were classified according to the number of transactions:

- **One-Time:** Exactly one order.
- **Occasional:** Between two and five orders.
- **Frequent:** Six or more orders.

| Purchase Frequency | Customer Count |
|---|---:|
| One-Time | 9 |
| Occasional | 57 |
| Frequent | 34 |
| **Total** | **100** |

The results show that 91% of customers made repeat purchases, while 9% purchased only once.

### 6.5 Customer Value and Purchase Frequency Relationship

| Customer Value Segment | One-Time | Occasional | Frequent | Total |
|---|---:|---:|---:|---:|
| High Value | 0 | 2 | 18 | 20 |
| Medium Value | 0 | 26 | 14 | 40 |
| Low Value | 9 | 29 | 2 | 40 |
| **Total** | **9** | **57** | **34** | **100** |

The analysis revealed that:

- 90% of high-value customers were frequent purchasers.
- 65% of medium-value customers were occasional purchasers.
- 72.5% of low-value customers were occasional purchasers.
- All 9 single-purchase customers belonged to the low-value segment.

These results show an association between customer value and purchasing frequency. They do not establish that purchase frequency causes higher customer value.

### 6.6 Customer Activity and Purchase Intervals

| Customer Segment | Average Orders | Average Activity Days | Estimated Days Between Purchases |
|---|---:|---:|---:|
| High Value | 9.50 | 296.15 | 34.84 |
| Medium Value | 5.25 | 234.73 | 55.23 |
| Low Value | 2.50 | 118.70 | 79.13 |

High-value customers demonstrated longer purchasing activity and shorter estimated intervals between purchases than low-value customers.

The estimated days between purchases is a segment-level proxy calculated using average activity days divided by average orders minus one. It is not an exact average of the intervals between individual transactions.


## 7. Customer Retention and Repeat-Purchase Analysis

The customer retention analysis examined repeat-purchase behaviour across the three customer value segments.

### 7.1 Repeat-Purchase Performance

| Customer Segment | Total Customers | Single Purchase | Repeat Customers | Repeat-Purchase Rate |
|---|---:|---:|---:|---:|
| High Value | 20 | 0 | 20 | 100.00% |
| Medium Value | 40 | 0 | 40 | 100.00% |
| Low Value | 40 | 9 | 31 | 77.50% |
| **Total** | **100** | **9** | **91** | **91.00%** |

### 7.2 Key Findings

- Overall, 91% of customers made more than one purchase during the analysis period.
- All high-value customers made repeat purchases.
- All medium-value customers made repeat purchases.
- Low-value customers had the lowest repeat-purchase rate at 77.50%.
- All 9 single-purchase customers belonged to the low-value segment.

### 7.3 Business Interpretation

The results indicate strong repeat-purchase behaviour within the high-value and medium-value segments.

However, the 9 customers who made only one purchase represent an opportunity for targeted follow-up campaigns and second-purchase incentives.

The business should also consider engagement strategies that encourage occasional purchasers to increase their purchasing frequency.

**Methodological Note:** The dataset covers January to December 2025. Therefore, this analysis measures repeat-purchase behaviour within the observed period. It does not establish long-term customer retention or customer lifetime value.

## 8. Customer Dashboard and Key Performance Indicators

A customer sales and behaviour dashboard was developed in Microsoft Excel to present the results of the analysis in a clear and accessible format.

### 8.1 Dashboard KPI Summary

The dashboard displays five key performance indicators:

| KPI | Result |
|---|---:|
| Total Customers | 100 |
| Total Orders | 500 |
| Total Revenue | 629,741.11 |
| Total Profit | 174,933.14 |
| Repeat-Purchase Rate | 91.00% |

### 8.2 Dashboard Visualizations

The dashboard contains nine charts:

1. Customer Distribution by Value Segment.
2. Revenue Contribution by Customer Value Segment.
3. Customer Purchase Frequency Distribution.
4. Repeat-Purchase Rate by Customer Value Segment.
5. Average Revenue per Customer by Segment.
6. Average Profit per Customer by Segment.
7. Average Profit Margin by Customer Segment.
8. Average Customer Activity Days by Segment.
9. Estimated Days Between Purchases by Segment.

### 8.3 Dashboard Purpose

The visualizations allow users to:

- Compare the size and revenue contribution of customer segments.
- Identify differences in customer purchasing frequency.
- Evaluate repeat-purchase behaviour across customer segments.
- Compare average revenue and profit per customer.
- Examine customer profitability and activity patterns.
- Identify opportunities for customer engagement and retention.

The dashboard combines summary KPIs and analytical charts to support business reporting and customer-focused decision-making.

## 9. Key Findings and Business Recommendations

### 9.1 Key Findings

The customer-level analysis produced the following findings:

1. **Strong repeat-purchase behaviour:** 91% of the 100 customers made repeat purchases during the analysis period.
2. **High revenue concentration:** High-value customers represented 20% of the customer base but generated 43.72% of total revenue.
3. **Significant medium-value contribution:** Medium-value customers generated 43.28% of total revenue and slightly more total profit than high-value customers.
4. **Low-value customer opportunity:** Low-value customers represented 40% of the customer base but contributed only 13.00% of total revenue.
5. **Different purchasing patterns:** 90% of high-value customers were frequent purchasers, compared with only 5% of low-value customers.
6. **Single-purchase customers:** All 9 customers who purchased only once belonged to the low-value segment.
7. **Customer activity differences:** High-value customers recorded an average of 296.15 activity days, compared with 118.70 days for low-value customers.

### 9.2 Business Recommendations

Based on these findings, the following actions are recommended:

**1. Prioritize High-Value Customer Retention**

Maintain strong relationships with high-value customers through personalized communication, loyalty programmes, exclusive offers, and consistent customer support.

**2. Develop Medium-Value Customers**

Encourage medium-value customers to increase their purchase frequency and average order value through targeted promotions, product recommendations, and cross-selling opportunities.

**3. Reactivate One-Time Purchasers**

Introduce second-purchase incentives, follow-up communication, and targeted offers to encourage the 9 single-purchase customers to return.

**4. Improve Engagement with Low-Value Customers**

Identify opportunities to increase purchasing frequency among occasional customers through relevant promotions and improved customer engagement.

**5. Monitor Customer Performance Regularly**

Use customer segmentation and dashboard reporting to monitor revenue contribution, profitability, purchasing frequency, and repeat-purchase behaviour over time.

**6. Strengthen Customer Data Management**

Maintain accurate customer records and regularly validate transaction data to support reliable customer analysis and business reporting.


## 10. Tools, Methodology and Project Limitations

### 10.1 Tools Used

The project was completed using:

- **Microsoft Excel:** Data inspection, validation, calculations, customer-level analysis, segmentation, summary tables, and dashboard development.
- **Excel Formulas and Functions:** COUNTIF, SUMIF, INDEX, MATCH, MINIFS, MAXIFS, RANK, IF, and IFERROR.
- **Excel Charts:** Column charts and pie charts for customer performance and behavioral visualization.
- **Excel Data Management Tools:** Sorting, filtering, duplicate removal, formatting, and worksheet organization.

### 10.2 Project Methodology

The project followed a structured analytical workflow:

1. Inspect the original transaction dataset.
2. Perform transaction-level data quality checks.
3. Validate financial calculations and customer records.
4. Consolidate transactions into customer-level summaries.
5. Calculate customer performance metrics.
6. Segment customers by revenue ranking and purchase frequency.
7. Analyze customer value, profitability, activity, and repeat-purchase behaviour.
8. Develop summary tables and dashboard visualizations.
9. Interpret findings and formulate business recommendations.

### 10.3 Project Limitations

The analysis has the following limitations:

- The dataset contains synthetic data and does not represent actual business transactions.
- The analysis covers a single calendar year, so long-term customer retention cannot be established.
- Customer value segments use project-defined revenue ranking thresholds rather than an externally established industry standard.
- The estimated days between purchases is a segment-level proxy, not an exact calculation of individual transaction intervals.
- The analysis describes observed relationships and does not establish causal relationships between purchasing behaviour and customer value.

### 10.4 Conclusion

This project demonstrates the use of Microsoft Excel to transform transaction-level sales records into structured customer-level insights.

Through systematic data validation, customer segmentation, purchasing behaviour analysis, and dashboard development, the project identified differences in customer value, revenue contribution, profitability, and repeat-purchase behaviour.

The resulting analysis provides a practical foundation for customer-focused business reporting and supports data-driven decisions relating to customer engagement, retention, and revenue growth.
