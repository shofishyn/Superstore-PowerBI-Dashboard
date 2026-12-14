# Sales Performance & Profitability Analysis

## Project Overview

This project analyzes the Sample Superstore dataset to evaluate sales performance and profitability across product categories, customer segments, and geographical regions.

The objective is to identify sales trends, evaluate profit contributions, and uncover factors that may affect business profitability. SQL Server was used for data preparation and validation, while Power BI was used to create interactive dashboards and visualize key business insights.

## Tools & Technologies

- **SQL Server & SSMS** – Data cleaning, transformation, and validation.
- **Power BI** – Data visualization and interactive dashboard development.
- **DAX** – Creating calculated measures and business metrics.

## Dataset

- **Source:** Kaggle – Sample Superstore Dataset
- **Records:** 9,994 rows
- **Period:** 2014–2017
- **Key fields:** Order Date, Sales, Profit, Quantity, Discount, Category, Sub-Category, Segment, Region, and State.

## Key Business Insights

### Sales Performance
1. **Technology leads sales**, contributing approximately 36% of total revenue.
2. **West and East regions dominate sales**, accounting for approximately 61% of total revenue.
3. Customers place an average of 6.3 orders, indicating recurring purchase activity.

### Profitability Analysis
4. **Copiers and Phones drive profitability**, contributing approximately 35% of total profit.
5. **Tables, Bookcases, and Supplies generate losses**, with Tables recording the largest loss at approximately $18K.
6. **Discounts above 30% are mostly associated with loss-making orders.**

## DAX Measures

| Measure | DAX Formula |
|---|---|
| Total Sales | `SUM(Orders_Clean[Sales])` |
| Total Profit | `SUM(Orders_Clean[Profit])` |
| Total Orders | `DISTINCTCOUNT(Orders_Clean[Order_ID])` |
| Total Customers | `DISTINCTCOUNT(Orders_Clean[Customer_ID])` |
| Profit Margin | `DIVIDE([Total Profit], [Total Sales], 0)` |
| Average Order Value | `DIVIDE([Total Sales], [Total Orders], 0)` |
| Average Discount | `AVERAGE(Orders_Clean[Discount])` |

## Dashboard Preview

### 1. Sales Performance Overview

![Sales Performance Overview](images/Sales-Overview.png)

### 2. Profitability Analysis

![Profitability Analysis](images/Profitability-Analaysis.png)

## Project Structure

```text
sales-performance-analysis/
│
├── images/
│   ├── sales-overview.png
│   └── profitability-analysis.png
│
├── README.md
├── Superstore Retail Analytics.pbix
│
└── dataset/
    └── Superstore.csv
```

## Conclusion

This project demonstrates the use of SQL and Power BI to transform raw transactional data into meaningful business insights. The analysis highlights sales performance, regional contributions, product profitability, and the relationship between discounts and profit to support data-driven business decisions.
