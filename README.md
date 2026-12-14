# Retail Sales Data Warehouse

A data warehouse built in Snowflake to analyse e-commerce sales data.

## What it does
- Cleans and validates raw sales data using Python (Pandas)
- Loads it into Snowflake and models it as a star schema (fact and dimension tables)
- Runs SQL data-quality checks and business queries on revenue, products and customers

## Tech used
Python, Pandas, SQL, Snowflake

## Project structure
```
├── data/        # raw sales data
├── python/      # data cleaning scripts
├── sql/         # warehouse setup, tables and analysis queries
└── README.md
```

## How to run
1. Create a free Snowflake trial account
2. Install the requirements: `pip install -r requirements.txt`
3. Run the Python cleaning script
4. Run the SQL files in numbered order
