# RFM Customer Segmentation | PostgreSQL & Metabase

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Metabase](https://img.shields.io/badge/Visualization-Metabase-509EE3?logo=metabase&logoColor=white)
![Analytics](https://img.shields.io/badge/Domain-Customer%20Analytics-purple)

## Project Overview

This project focuses on customer segmentation using the RFM (Recency, Frequency, and Monetary) analysis framework.

Using PostgreSQL, historical sales transactions are analyzed to understand customer purchasing behavior, identify high-value customers, evaluate customer loyalty, and identify potential re-engagement opportunities.

Metabase is used to visualize customer-level RFM scores and segment-wise sales performance, transforming transactional data into actionable business insights.

---

## Business Objectives

- Understand customer purchasing behavior.
- Identify high-value and loyal customers.
- Measure customer purchase frequency and spending.
- Segment customers based on RFM scores.
- Identify inactive customers and potential retention opportunities.
- Evaluate the sales contribution of each customer segment.
- Support targeted marketing and customer retention strategies.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | Database Management |
| SQL | Data Extraction and Customer Segmentation |
| Metabase | Data Visualization and Business Intelligence |
| GitHub | Project Documentation and Version Control |

---

## Dataset Overview

The project uses historical sales transaction data covering more than two years of business activity.

| Metric | Value |
|---|---:|
| Total Customers | 92 |
| Unique Orders | 307 |
| Sales Transaction Records | 2,823 |
| Total Quantity Ordered | 99,067 |
| Total Recorded Sales | 10,032,628.85 |
| First Business Day | January 6, 2003 |
| Last Business Day | May 31, 2005 |

---

## Database Structure

The SQL script creates three tables under the `rfm_analysis` schema.

| Table Name | Records | Description |
|---|---:|---|
| customer_segment | 75 | RFM score and customer segment mapping |
| fact_payment | 1,200 | Payment identifiers and payment methods |
| sales_rfm_segmentation | 2,823 | Historical sales and customer transactions |

The primary table used for RFM analysis is `sales_rfm_segmentation`.

### Key Dataset Attributes

- Customer Name
- Order Number
- Order Date
- Quantity Ordered
- Product Line
- Product Code
- Sales Amount
- Order Status
- Country
- Deal Size

---

## What is RFM Analysis?

RFM is a customer segmentation technique that evaluates customers based on three purchasing behavior metrics.

| Metric | Definition | Business Interpretation |
|---|---|---|
| Recency (R) | Days since the customer's most recent purchase | How recently the customer purchased |
| Frequency (F) | Number of unique orders placed | How frequently the customer purchases |
| Monetary (M) | Total recorded sales amount for the customer | How much the customer spends |

Customers with more recent purchases, higher purchase frequency, and greater spending generally receive stronger RFM scores.

---

## SQL Concepts & Techniques Applied

- Common Table Expressions (CTEs)
- Window Functions
- NTILE()
- CASE WHEN
- LEFT JOIN
- GROUP BY
- ORDER BY
- COUNT(DISTINCT)
- Aggregate Functions
- Date Arithmetic
- CONCAT()
- Subqueries
- Customer-Level Data Aggregation

---

## Analysis Methodology

### Step 1 — Identify the Analysis Period

Determine the first and last business dates using the MIN() and MAX() functions.

The latest order date, May 31, 2005, is used as the reference date for calculating recency.

### Step 2 — Calculate Customer-Level Metrics

Aggregate transaction data by customer name.

- Recency: Reference Date - Last Order Date
- Frequency: Count of Distinct Order Numbers
- Monetary: Sum of Sales Amount

### Step 3 — Generate RFM Scores

Apply the NTILE(5) window function to assign customers scores between 1 and 5 for each RFM metric.

```sql
NTILE(5) OVER (
    ORDER BY recency_value DESC
) AS r_score,

NTILE(5) OVER (
    ORDER BY frequency_value ASC
) AS f_score,

NTILE(5) OVER (
    ORDER BY monetary_value ASC
) AS m_score
```

A lower recency value receives a higher recency score, while higher frequency and monetary values receive higher scores.

### Step 4 — Combine RFM Scores

Calculate the total RFM score and generate a three-digit score combination.

```sql
(r_score + f_score + m_score) AS total_rfm_score,

CONCAT(r_score, f_score, m_score)
    AS total_rfm_score_combination
```

For example, a customer with scores R = 5, F = 5, and M = 5 receives:

- Total RFM Score: 15
- RFM Score Combination: 555

### Step 5 — Customer Segmentation

Use CASE WHEN logic to assign customers to predefined segments according to their combined RFM scores.

### Step 6 — Segment Performance Analysis

Join customer segmentation results with historical sales transactions to calculate:

- Total Quantity Ordered
- Total Sales Amount
- Segment-Wise Sales Contribution

### Step 7 — Dashboard Visualization

Present customer-level RFM metrics, score combinations, customer segments, and segment-wise sales summaries using Metabase.

---

## Customer Segmentation Framework

| Customer Segment | Customer Characteristics |
|---|---|
| Champions | Highly valuable customers with strong RFM scores |
| Loyal Customers | Customers demonstrating strong purchasing behavior |
| Potential Loyalists | Customers with opportunities for increased loyalty |
| Promising Customers | Customers with potential for further engagement |
| Needs Attention | Customers requiring additional monitoring |
| About to Sleep | Customers with weak recent purchasing activity |
| Other | Customers whose score combinations are not covered by the defined rules |

The segmentation rules are customized for this project.

---

## Segment-Wise Business Performance

The Metabase dashboard reports the following sales and quantity distribution.

| Customer Segment | Quantity Ordered | Sales Amount | Sales Contribution |
|---|---:|---:|---:|
| Other | 34,110 | 3,450,101 | 34.39% |
| Champions | 32,343 | 3,271,708 | 32.61% |
| Loyal Customers | 13,701 | 1,407,626 | 14.03% |
| Promising Customers | 8,740 | 901,102 | 8.98% |
| About to Sleep | 6,639 | 640,520 | 6.38% |
| Potential Loyalists | 3,534 | 361,571 | 3.60% |

Sales amounts are displayed as rounded values, consistent with the Metabase dashboard.

Although the scoring logic includes a Needs Attention category, it does not appear in the exported segment-wise summary.

---

## Metabase Dashboards

### Dashboard 01 — Customer RFM & Segment Performance

The dashboard presents:

- First and Last Business Dates
- Customer Aggregation
- Last Purchase Date
- Recency, Frequency and Monetary Values
- Segment-Wise Quantity Ordered
- Segment-Wise Sales Performance

[View Customer RFM and Segment Performance Dashboard](./1.Metabase%20-%20%20RFM%20Segmentation.pdf)

---

### Dashboard 02 — Detailed RFM Scores & Segments

The dashboard provides customer-level details, including:

- Recency Value
- Frequency Value
- Monetary Value
- Recency Score
- Frequency Score
- Monetary Score
- Total RFM Score
- Combined RFM Score
- Customer Segmentation

The dashboard contains RFM analysis results for 92 customers.

[View Detailed RFM Scoring Dashboard](./2.Metabase%20-%20%20RFM%20Segmentation.pdf)

---

## Key Business Insights

### 1. Valuable Customer Segments

Champions contribute approximately 32.61% of total recorded sales, making them the highest-contributing segment among the specifically named customer groups.

### 2. Customer Loyalty

Champions and Loyal Customers collectively contribute approximately 46.64% of recorded sales.

These segments represent important opportunities for customer relationship management and retention.

### 3. Customer Re-engagement

The About to Sleep segment accounts for approximately 6.38% of historical sales.

These customers represent potential opportunities for targeted re-engagement campaigns.

### 4. Future Customer Development

Promising Customers and Potential Loyalists collectively contribute approximately 12.58% of recorded sales.

Targeted engagement may help develop stronger customer relationships within these groups.

### 5. Segmentation Improvement

The Other segment contributes approximately 34.39% of recorded sales.

This indicates that additional RFM classification rules may be necessary to reduce the number of unclassified customer profiles.

---

## Business Recommendations

| Customer Segment | Recommended Strategy |
|---|---|
| Champions | VIP benefits, personalized offers and loyalty rewards |
| Loyal Customers | Cross-selling, upselling and retention campaigns |
| Potential Loyalists | Personalized recommendations and loyalty programs |
| Promising Customers | Targeted engagement and repeat purchase incentives |
| Needs Attention | Proactive follow-up and personalized communication |
| About to Sleep | Customer win-back and reactivation campaigns |
| Other | Review scoring rules and further analyze customer behavior |

---

## Project Limitations

- Customer names are used as customer identifiers. A unique customer ID would provide more reliable segmentation in a production database.
- The analysis includes all order statuses, including cancelled, disputed and pending transactions.
- NTILE() may assign different scores to customers with identical metric values unless tie handling is defined.
- The CASE WHEN rules do not cover all possible RFM score combinations.
- Some classifications differ between the customer_segment mapping table and the CASE WHEN logic. These rules should be standardized.
- RFM segmentation is based on historical purchasing behavior and does not directly predict future customer churn or lifetime value.
- The Metabase dashboards are provided as static PDF exports.

---

## Repository Contents

| File | Description |
|---|---|
| [PostgreSQL Script](./RFM%20Segmentation.sql) | Database creation, data insertion, RFM scoring and customer segmentation |
| [Dashboard 01](./1.Metabase%20-%20%20RFM%20Segmentation.pdf) | Customer RFM and segment performance analysis |
| [Dashboard 02](./2.Metabase%20-%20%20RFM%20Segmentation.pdf) | Detailed customer RFM score analysis |

---

## How to Run This Project

1. Create a separate PostgreSQL database.
2. Download the SQL script from this repository.
3. Execute the schema creation, table creation and data insertion statements.
4. Run the complete RFM scoring CTE query ending with SELECT * FROM final_rfm_output.
5. Execute the final self-contained segment-wise sales aggregation query.
6. Connect the PostgreSQL database to Metabase.
7. Recreate the customer segmentation reports and dashboard views.

Note: Some intermediate SQL statements require syntax adjustments when executed together. CTEs are scoped to their individual SQL statements.

The SQL script also contains DROP TABLE statements, so it should only be executed in an appropriate project database.

---

## Future Improvements

- Comprehensive RFM segment mapping
- Automated customer segmentation
- Customer Lifetime Value (CLV) Analysis
- Predictive Customer Churn Analysis
- Customer Retention Dashboard
- Country-Wise Customer Segmentation
- Product Category Preference Analysis
- Customer Migration Between RFM Segments
- Marketing Campaign Performance Analysis

---

## Skills Demonstrated

- Customer Analytics
- RFM Customer Segmentation
- Advanced SQL
- Window Functions
- Relational Database Management
- Business Intelligence
- Metabase Dashboard Development
- KPI Analysis
- Data Visualization
- Business Data Storytelling

---

## Conclusion

This project demonstrates how RFM analysis can be implemented using PostgreSQL to understand customer purchasing behavior and identify valuable customer segments.

By combining SQL-based analytical techniques with Metabase visualization, the project translates historical sales records into meaningful insights that can support customer retention, personalized marketing, and business decision-making.

---

## Author

**Junaed Bogdadi**

Data Analytics | PostgreSQL | Business Intelligence

[GitHub Profile](https://github.com/junaed-bogdadi)
