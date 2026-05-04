# Currency Exchange Data Pipeline (Databricks)

## Overview

This project implements an end-to-end data pipeline for processing
currency exchange rates using Databricks, PySpark, and Spark SQL.

The pipeline extracts historical exchange rate data from the NBP API,
processes and validates the data, and creates analytical datasets for
further use.

## Architecture

NBP API → RAW → PROCESSED → CURATED

## Technologies

-   Databricks
-   PySpark
-   Spark SQL
-   Delta Lake
-   REST API (NBP API)

## Data Pipeline Steps

### 1. Extract

-   Fetch historical currency exchange rates from NBP API
-   Dynamic date range (last 10 days)
-   Multiple currencies (USD, EUR, GBP, CHF)

### 2. Raw Layer

-   Store raw data in Databricks Volume
-   Saved in Parquet and Delta format

### 3. Processed Layer

-   Data type casting (date, numeric)
-   Removal of duplicates
-   Handling missing values
-   Data quality validation

### 4. Curated Layer

-   Average exchange rates per currency
-   Min/Max analysis
-   Daily change and percentage change
-   Volatility calculation

## Data Quality

-   Null value detection
-   Duplicate detection
-   Invalid value checks (e.g. negative rates)
-   Data range verification

## Example Use Cases

-   Monitoring exchange rate trends
-   Detecting volatility in currencies
-   Supporting financial analysis

## Key Features

-   Layered data architecture (raw/processed/curated)
-   Dynamic pipeline execution
-   Use of Spark SQL window functions
-   Delta Lake storage
-   Data quality checks
