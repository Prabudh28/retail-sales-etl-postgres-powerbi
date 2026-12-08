# Retail sales ETL: Python → PostgreSQL → Power BI

An end-to-end pipeline that takes **1.07 million raw transactions** from a UK online retailer, cleans them in Python, loads them into **PostgreSQL**, answers business questions in **SQL** and presents the results in a **Power BI** dashboard.

![Power BI dashboard: revenue over time, best-selling products and highest-value customers](Outputs/powerbi-dashboard.png)

## Business questions

1. Which products sell the most units?
2. How does revenue move over time?
3. Who are the highest-value customers, and how concentrated is revenue?

## Pipeline

```
online_retail_II.xlsx ──► Python (pandas) ──► PostgreSQL ──► SQL analysis ──► Power BI
   2 sheets, 1.07M rows      clean + enrich       transactions     sql/analysis_     dashboard
                                                   table           queries.sql
```

| Step | What happens | Result |
|---|---|---|
| **Extract** | Read both yearly sheets (2009–10, 2010–11) and combine | 1,067,371 rows |
| **Transform** | Drop rows without a customer ID; fix data types; remove 18,744 cancelled orders (`C` invoices) and non-positive quantities; add `total_price = quantity × price`; standardise column names | **805,620 clean rows** |
| **Load** | Write to a PostgreSQL `transactions` table with SQLAlchemy | queryable in pgAdmin / Power BI |
| **Analyse** | SQL: top products by units, revenue by month, top customers by spend | `sql/analysis_queries.sql` |
| **Visualise** | Power BI connected live to PostgreSQL | `Outputs/powerbi-dashboard.pdf` |

## Findings

- **£17.7M** of revenue across Dec 2009 – Dec 2011 after cleaning.
- **Best sellers are cheap, high-volume gift and party lines:** "World War 2 gliders" (≈109k units) and the "White hanging heart T-light holder" (≈94k units) lead the ranking.
- **Revenue is concentrated in a few wholesale-style buyers:** the top customer alone spent **£609k** (≈3.4% of all revenue), and each of the top 12 spent over £120k. That's typical of a business that sells to retailers as well as consumers, and it's a key-account risk worth monitoring.

## Tech stack

Python (pandas, SQLAlchemy, psycopg2) · PostgreSQL · SQL · Power BI · Jupyter

## Run it

1. **Get the data:** download *Online Retail II* from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and save it as `online_retail_II.xlsx` in the repo folder.
2. **Create the database:** in PostgreSQL, `CREATE DATABASE retail_sales;`
3. **Install and run:**
   ```bash
   pip install -r requirements.txt
   set PGPASSWORD=your_postgres_password      # macOS/Linux: export PGPASSWORD=...
   jupyter notebook etl_pipeline.ipynb
   ```
4. **Analyse:** run `sql/analysis_queries.sql` in pgAdmin, or connect Power BI to the `retail_sales` database.

## Files

```
etl_pipeline.ipynb           extract → transform → load
sql/analysis_queries.sql     business questions in SQL
Outputs/powerbi-dashboard.*  dashboard (PNG and PDF)
requirements.txt
```
