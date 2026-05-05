# Formula 1 Analytics Engineering Pipeline

End-to-end analytics engineering project for Formula 1 data using Python, PostgreSQL, Docker and Power BI.

The goal of this repository is to build a realistic Data Engineering portfolio project step by step. Version 1 focuses on a simple local batch pipeline:

```text
FastF1 data source
-> Python extraction
-> raw CSV files
-> Python transformations
-> processed CSV files
-> PostgreSQL
-> SQL analytics
-> Power BI-ready tables
```

## Tech Stack

- Python
- FastF1
- pandas
- PostgreSQL
- Docker
- SQL
- Power BI

## Project Structure

```text
data/
  raw/                 Original extracted data, ignored by Git
  processed/           Cleaned datasets, ignored by Git
src/
  extract/             Data extraction scripts
  transform/           Data cleaning and transformation scripts
  load/                PostgreSQL loading scripts
sql/
  schema.sql           Database table definitions
  analytics_queries.sql Analytical SQL queries
docker/
  init.sql             Optional database initialization scripts
docs/
  data_model.md        Data model documentation
dashboards/
  powerbi/             Future Power BI files or screenshots
notebooks/             Exploratory notebooks
```

## Getting Started

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a local environment file:

```bash
cp .env.example .env
```

Start PostgreSQL:

```bash
docker compose up -d
```

## Version 1 Scope

- Extract basic Formula 1 data with Python and FastF1.
- Store raw CSV files in `data/raw`.
- Generate cleaned CSV files in `data/processed`.
- Run PostgreSQL locally with Docker.
- Create relational tables for races, drivers, constructors and race results.
- Load processed data into PostgreSQL.
- Write analytical SQL queries for reporting.
- Prepare the database to be consumed from Power BI.

## Roadmap

- V1: Local batch pipeline with Python, PostgreSQL and SQL analytics.
- V2: Add orchestration with Airflow.
- V3: Add dbt models and data quality checks.
- V4: Add cloud deployment or storage.
