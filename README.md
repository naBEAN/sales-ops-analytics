# Sales Ops Analytics

An end-to-end analytics project simulating a B2B sales operation: raw data →
PostgreSQL → dbt transformation layer → Power BI dashboard.

## Project Overview

This project models a mid-size B2B company selling software and hardware
products to accounts across four US regions, with a team of sales reps and a
two-year history of orders. The goal is to demonstrate a realistic data
pipeline: messy raw data in, clean and trustworthy reporting out.

**Business questions this project answers:**
- What does revenue look like by region and by month?
- Which sales reps and products are driving the most revenue?
- How much revenue is lost to returns and cancellations, and where?
- Are there data quality issues affecting reporting accuracy, and how were they resolved?

## Tech Stack

- **PostgreSQL** — raw data storage
- **dbt** — staging, cleaning, and transformation into a star schema
- **Power BI** — dashboard and reporting layer

## Data

Raw CSVs live in `/data/raw`. They intentionally include realistic data
quality issues to mirror a real ingestion pipeline:

- Missing `customer_id` / `rep_id` values on a subset of orders
- Duplicate order rows
- Inconsistent date formatting (a small percentage of rows use `MM/DD/YYYY`
  instead of `YYYY-MM-DD`)
- Inconsistent casing/whitespace in customer names and regions
- Returns represented as negative quantities

| Table | Description | Rows |
|---|---|---|
| `orders.csv` | Fact table: one row per order line | ~3,030 |
| `customers.csv` | Dimension: customer accounts | 150 |
| `sales_reps.csv` | Dimension: sales team | 15 |
| `products.csv` | Dimension: product catalog | 40 |

## Pipeline

1. **Load** — raw CSVs loaded into PostgreSQL as source tables.
2. **Clean & model (dbt)** — staging models resolve nulls, deduplicate
   records, standardize date formats and text casing, and build a star
   schema (`fct_orders` + `dim_customers`, `dim_reps`, `dim_products`, `dim_dates`).
3. **Visualize (Power BI)** — connects to the modeled tables and presents
   revenue, returns, and rep/product performance in an interactive dashboard.

## How to Run

```bash
# 1. Create the database and load raw tables
psql -f sql/create_tables.sql
psql -f sql/load_raw_data.sql

# 2. Run the dbt models
cd dbt
dbt run

# 3. Open the Power BI file and refresh
# dashboard/sales_ops_dashboard.pbix
```

## Status

- [x] Raw data generated
- [ ] PostgreSQL schema created and data loaded
- [ ] dbt staging + mart models built
- [ ] Power BI dashboard built and published
- [ ] Writeup of findings added below

## Findings

_(To be added once the dashboard is complete.)_
