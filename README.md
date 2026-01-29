Project: SQL Data Modeling – Star Schema (Global Superstore)

Description:
This project demonstrates the design and implementation of a star schema data model
using the Global Superstore dataset to simulate a real-world data warehouse used
for business intelligence (BI) reporting.

Objective:
- Transform raw transactional data into a structured warehouse model
- Separate data into fact and dimension tables
- Enable efficient analytical queries

Schema Design:
Fact Table:
- fact_sales (stores measurable business data such as sales, profit, quantity, discount)

Dimension Tables:
- dim_customer (customer details)
- dim_product (product details)
- dim_region (geographical details)
- dim_date (date attributes)

Steps Performed:
1. Loaded dataset in Google Colab using pandas
2. Identified fact and dimension entities
3. Created dimension tables using distinct values
4. Generated surrogate keys for each dimension
5. Built the fact table using foreign key mappings
6. Validated data integrity (no missing keys)
7. Performed analytical queries using the star schema
8. Exported results as analysis_outputs.csv
9. Created a star schema diagram

Tools Used:
- Python (pandas)
- Google Colab
- dbdiagram.io

Deliverables:
- task9_star_schema.sql (SQL schema)
- analysis_outputs.csv (analytics results)
- star_schema_diagram.png (schema diagram)

Outcome:
A complete star schema data model suitable for BI-style analytical reporting.
*/

