# Retail Sales Data Model (dbt)

This project takes the raw Olist Brazilian e-commerce data and turns it into clean, tested tables that are easy to report on. I used dbt to build the models and DuckDB as the database, so it runs on a laptop without any cloud account. I also wrote the setup for Snowflake, but I haven't run that part against a live account yet.

The data is the public [Brazilian E-Commerce (Olist)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) dataset from Kaggle. It comes as 9 separate CSV files, so even a simple question like "what is our revenue by category?" means joining several tables. The aim was to do that work once, properly, so reports can use simple queries.

## Tools

SQL, dbt, DuckDB, Docker, Python, Snowflake (set up, not yet tested live), Power BI (layout planned)

## What I built

- **Staging models** that clean each raw table (8 models).
- **A star schema** with one fact table, `fact_order_items` (one row per item in an order), and dimension tables for customers, products, sellers and dates.
- **Metric tables** for revenue, orders, average order value, delivery times, on time delivery %, cancellation rate, seller performance and customer RFM groups. These are defined once in dbt so the numbers are the same everywhere.
- **144 tests** to check things like unique keys, missing values and that revenue adds up the same way at order level and item level. 143 pass and 1 gives a known warning that I've documented.

## What I found

- Revenue grew about 4 times from early 2017 to mid 2018, but the average order value stayed around 137 BRL, so growth came from more orders, not bigger orders.
- The Southeast of Brazil makes 65% of revenue, and the top 100 sellers (3% of sellers) make 45% of it.
- Orders delivered on time get an average review of 4.29, compared to 2.57 for late orders. Late delivery is the biggest reason for bad reviews. On time delivery dropped to 77% in March 2018.
- Bed, bath and table is the 3rd biggest category but has some of the worst reviews (3.90). Freight costs are 16.6% of product revenue, which hits bulky items hardest.
- Only 3.1% of customers ever ordered again, so almost all growth came from new customers.

More detail is in `analysis/business-insights.md`, and the queries behind each number are in `analysis/`.

## How to run it

You need Docker, `make` and a Kaggle account for the data download (see `DATA_SETUP.md`).

```bash
make image       # build the Docker image with dbt
make data        # download the Olist CSVs into data/raw/
make load        # load them into DuckDB
make deps        # install dbt packages
make build-all   # run all models and tests
make docs        # build the dbt docs site
```

To use Snowflake instead, follow `SNOWFLAKE_SETUP.md` and add `DBT_TARGET=snowflake` to the make commands.

## Folders

```
dbt/models/staging/        cleaned raw tables
dbt/models/intermediate/   helper models (payments and reviews per order)
dbt/models/marts/core/     fact and dimension tables
dbt/models/marts/metrics/  KPI tables
dbt/tests/                 business rule tests
analysis/                  queries and findings
docs/                      data model, data dictionary and metric definitions
```

## Limitations

- The Snowflake part is written but not yet tested on a real account. The DuckDB results are real.
- The Power BI report is planned (layout and connection notes in `dashboard/`), not built yet.
- The data only covers 2016 to 2018.

## Licence

Code is MIT. The Olist dataset is CC BY-NC-SA 4.0 and is not included in this repo.

Saianirudh Boorla
[LinkedIn](https://www.linkedin.com/in/sai-anirudh-boorla-17a110142/)
