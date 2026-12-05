# online_store_etl_pipeline
ETL pipeline for 1 million online store orders using Pythion and SQL
# Online Store ETL Pipeline - 1 Million Orders

A complete ETL (Extract, Transform, Load) pipeline built in Python to clean and prepare 1 million online store orders for analysis.

## What I Did

**Dataset:** 1,000,000 orders from an online store

**Tools:** Python, Pandas, Jupyter Notebook, Git, GitHub

### 1. Extract
- Loaded 1M rows of raw order data from CSV

### 2. Transform (Cleaning)
- Removed duplicate orders
- Handled missing values in customer and order fields
- Fixed incorrect data types (dates, prices, IDs)
- Standardized text columns (e.g. country, product names)
- Removed invalid / cancelled orders
- Created clean, analysis-ready columns

### 3. Load
- Saved cleaned dataset ready for SQL / Power BI / Dashboard

## Project Structure

- `online_store_etl.ipynb` - Full ETL pipeline notebook

## Skills Demonstrated
- Python & Pandas for big data (1M rows)
- Data Cleaning & Data Quality Checks
- ETL Pipeline Design
- Git & GitHub Version Control

## Next Steps
- Load cleaned data into SQL
- Build a Sales Dashboard in Power BI
- Automate pipeline with Airflow

---
Built by Bohlale - Aspiring Data Engineer
