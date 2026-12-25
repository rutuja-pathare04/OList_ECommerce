# Olist E-Commerce Performance Analysis

**Interactive Power BI Dashboard | Business Intelligence Portfolio Project**

## Project Overview

This project analyzes the historical Olist Brazilian E-Commerce Dataset to explore marketplace performance across sales, products, delivery operations, customers, geography, payments, and reviews.

The report contains **6 pages** including a dedicated Home page and five analytical pages designed around business questions.

## Project Objectives

- Analyze marketplace sales and order trends.
- Identify leading product categories and products.
- Evaluate delivery speed and reliability.
- Understand customer distribution across Brazilian states.
- Compare regional revenue and customer experience.
- Analyze payment methods, installment usage, and customer reviews.

## Tools and Technologies

- **Power BI Desktop** — Interactive report development
- **Power Query** — Data cleaning and transformation
- **DAX** — Business measures, calculated columns and KPIs
- **Data Modeling** — Relationships across multiple tables
- **Data Visualization** — Charts, maps, KPI cards and navigation

## Dashboard Pages

### 1. Home

- Custom landing page with a navy and teal theme
- Interactive navigation buttons
- Direct access to all five analytical pages

### 2. Executive Overview

**Business objective** — Monitor overall marketplace performance.

- Total orders and item revenue
- Delivered orders and order status distribution
- Monthly sales and order trends
- Late delivery rate
- Average review score

### 3. Sales & Product Performance

**Business objective** — Identify the categories driving sales.

- Revenue by product category
- Items sold by category
- Pareto analysis of revenue concentration
- Monthly sales trends by category
- Average selling price
- Distinct products sold

### 4. Delivery & Fulfilment

**Business objective** — Evaluate delivery performance and identify delays.

- Average delivery days
- Average days to carrier
- Early, on-time and late delivery distribution
- Late delivery rate by state
- Customer ratings by delivery outcome

### 5. Customer & Geographic Insights

**Business objective** — Understand regional marketplace performance.

- Interactive map of Brazilian states
- Orders and revenue by state
- Average order value by state
- Unique customers
- Regional delivery performance and review scores

### 6. Payments & Customer Experience

**Business objective** — Explore payment behavior and customer feedback.

- Payment method distribution
- Payment value by method
- Installment usage
- Review score distribution
- Payment and review KPIs

## Data Preparation

The dataset was prepared using Power Query.

Key transformations included

- Setting appropriate data types
- Separating date and time fields
- Handling missing dates
- Standardizing column names
- Creating delivery duration columns
- Calculating delay days
- Categorizing deliveries as Early, On time or Late
- Preparing geographic locations for Brazilian state analysis

## Data Model

The report uses related tables covering

- Customers
- Orders
- Order items
- Products
- Product category translations
- Sellers
- Payments
- Reviews
- Geolocation

Relationships allow measures to respond to filters across the relevant tables.

## Key DAX Measures

Examples of measures used in the report.

```DAX
Total Orders =
DISTINCTCOUNT(all_orders[order_id])
```

```DAX
Item_Revenue =
SUM(order_items[price])
```

```DAX
Items Sold =
COUNTROWS(order_items)
```

```DAX
Average Review Score =
AVERAGE(order_reviews[review_score])
```

```DAX
Total Payment Value =
SUM(order_payments[payment_value])
```

## Business Metrics

| Metric | Purpose |
|---|---|
| Total Orders | Measures order volume |
| Item Revenue | Measures sales value from item prices |
| Items Sold | Counts item records |
| Average Order Value | Measures item revenue per order |
| Late Delivery Rate | Measures delivery lateness |
| Average Delivery Days | Measures time from purchase to delivery |
| Average Review Score | Summarizes customer ratings |
| Unique Customers | Counts distinct customer identifiers |
| Total Payment Value | Measures recorded payment value |

## Dashboard Walkthrough

The video walkthrough demonstrates

- Home page navigation
- Executive KPIs
- Sales and product analysis
- Delivery performance
- Brazilian geographic analysis
- Payment and customer experience analysis

## Dataset

**Source** — Brazilian E-Commerce Public Dataset by Olist

[View the dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The analysis uses historical marketplace records.

## How to Explore

1. Download the Power BI `.pbix` report from this repository.
2. Open it in Power BI Desktop.
3. Start from the Home page.
4. Use navigation buttons to explore each analytical page.
5. Interact with charts and filters to examine the metrics.

## Skills Demonstrated

- Business intelligence
- Data cleaning and transformation
- Relational data modeling
- DAX calculations
- KPI development
- Geographic visualization
- Dashboard design
- Business storytelling

## Conclusion

This project demonstrates how multi-table e-commerce data can be transformed into an interactive business intelligence report. It provides a structured view of commercial performance, delivery operations, regional demand, payment behavior, and customer experience.
