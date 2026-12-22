## Tech Stack
SQL Server 2022, SQL Server Management Studio (SSMS 22), T-SQL

## Database
`DataWarehouseAnalytics` is a star-schema sales data warehouse (`gold` schema):
- `fact_sales`: 60,398 order lines (Dec 2010 to Jan 2014)
- `dim_customers`: 18,484 customers across 6 countries
- `dim_products`: 295 products (bikes, components, clothing, accessories)

## How to Run
1. Restore `datasets/DataWarehouseAnalytics.bak` in SSMS, or run `scripts/00_init_database.sql` (update the CSV paths in it first).
2. Run scripts 01 to 13 in `scripts/` in order. Scripts 12 and 13 create the views `gold.report_customers` and `gold.report_products`.
Requires SQL Server 2022 or later (uses `DATETRUNC`).

## Scripts
| Script | What it does |
|---|---|
| 00_init_database | Creates the database, the `gold` schema, the three tables, and loads the CSVs |
| 01_database_exploration | Lists tables and columns using INFORMATION_SCHEMA |
| 02_dimensions_exploration | Distinct countries, categories, subcategories, products |
| 03_date_range_exploration | First/last order date, order span, youngest/oldest customer |
| 04_measures_exploration | Key business metrics: sales, quantity, orders, customers |
| 05_magnitude_analysis | Customers, products, and revenue broken down by country, gender, category |
| 06_ranking_analysis | Top/bottom products and customers using TOP and RANK() |
| 07_change_over_time_analysis | Monthly sales, customers, and quantity trends |
| 08_cumulative_analysis | Running total of sales and moving average price by year |
| 09_performance_analysis | Year-over-year product sales with LAG() vs. product average |
| 10_data_segmentation | Product cost ranges and customer segments (VIP/Regular/New) |
| 11_part_to_whole_analysis | Each category's share of total sales |
| 12_report_customers | View of customer KPIs: segment, age group, recency, average order value |
| 13_report_products | View of product KPIs: segment, recency, average monthly revenue |

## Key Insights
- Total sales were about 29.4M across 27,659 orders and 60,423 items sold, with an average price of about 486.
- Bikes drive 96.5% of revenue; Accessories (2.4%) and Clothing (1.2%) are small.
- The United States (9.16M) and Australia (9.06M) generate about 62% of sales. The US has the most customers, but Australia earns almost as much from half as many.
- The top 5 products are all Mountain-200 bikes, each earning about 1.3M to 1.37M.
- 2013 was the biggest year (16.3M), nearly triple 2012 (5.8M), and the customer count grew from about 3,300 to about 17,400. (2010 and 2014 are partial years.) Sales peaked in Oct to Dec 2013.
- Most customers are new: 14,631 New, 2,198 Regular, 1,655 VIP, so repeat buyers are a small share.
- Of the 130 products that sold, 66 are High-Performers (over 50K sales), 58 are Mid-Range, and 6 are Low-Performers.




