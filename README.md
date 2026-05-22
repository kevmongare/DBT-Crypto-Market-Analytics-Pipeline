# Crypto Market Analytics Pipeline (Binance → PostgreSQL → dbt → Grafana)

This repository implements a simple ELT pipeline that fetches Binance market data, loads raw tables into PostgreSQL, and models data using dbt Core into analytics-ready tables.

## Contents
- ingestion/ingest_binance.py — Python script to fetch klines, trades, and 24h tickers and load into raw PostgreSQL tables
- setup_postgres.py — helper to initialize a local PostgreSQL instance/database (if present)
- requirements.txt — Python dependencies for ingestion and dbt
- dbt_project/ — dbt project with `staging`, `intermediate`, and `marts` models

## Prerequisites
- Python 3.9+ (recommended)
- PostgreSQL (locally accessible on port 5433 by default) with a database named `crypto_db`
- dbt Core (dbt-postgres) installed
- Git and GitHub account for submission
- (Optional) Grafana connected to the PostgreSQL `public` schema for dashboards

## Quick Setup
1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/Scripts/activate    # Windows: .venv\Scripts\activate
```

2. Install Python dependencies:

```bash
pip install -r requirements.txt
```

3. Ensure PostgreSQL is running and reachable. Default connection values used by the project:
- host: `127.0.0.1`
- port: `5433`
- database: `crypto_db`
- user: `postgres`
- password: `postgres_password`

You can override using environment variables: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`.

If you need to create the database, run the optional helper (if you have `psycopg2` and permissions):

```bash
python setup_postgres.py
```

## Run the ingestion script
The ingestion script will create the raw tables and fetch recent data for a set of symbols.

```bash
python ingestion/ingest_binance.py
```

Watch the console for progress and any error messages. It will insert or upsert into `raw_binance_klines`, `raw_binance_trades`, and `raw_binance_tickers`.

## dbt
1. Confirm your `~/.dbt/profiles.yml` or `dbt_project/profiles.yml` is configured to point to the same database. This repo uses `dbt_project/profiles.yml` with the `crypto_profile` target configured to the same defaults.

2. Run dbt compile (no DB connection required) to validate SQL syntax:

```bash
dbt compile --project-dir dbt_project
```

3. Run dbt run to build models (requires DB connection):

```bash
dbt run --project-dir dbt_project
```

4. Optional dbt test:

```bash
dbt test --project-dir dbt_project
```

## Using a .env file
You can store environment variables in a `.env` file at the project root. The ingestion script loads it automatically using `python-dotenv`.

Example `.env` (do not commit secrets):

```
# Postgres connection (individual fields)
DB_HOST=127.0.0.1
DB_PORT=5433
DB_NAME=crypto_db
DB_USER=postgres
DB_PASSWORD=postgres_password

# Or provide a full DSN/URL (useful for Aiven)
DATABASE_URL=postgresql://user:password@host:5432/dbname?sslmode=require

# Optional SSL settings for Aiven
DB_SSLMODE=require
DB_SSLROOTCERT=path/to/ca_bundle.pem
```

After creating the `.env` file, run the ingestion script as usual:

```bash
python ingestion/ingest_binance.py
```

## Aiven & DBeaver notes
- For Aiven, use the provided connection string as `DATABASE_URL` or set the individual `DB_*` variables above. If Aiven requires SSL, set `DB_SSLMODE` and download the CA certificate, then set `DB_SSLROOTCERT` to the file path.
- In DBeaver you can import the connection using the same JDBC/PSQL connection details; if using the CA file, configure the SSH/SSL tab to use the certificate and set the SSL mode to `require` or `verify-full` depending on Aiven instructions.

## What I checked
- `ingestion/ingest_binance.py` creates raw tables and implements upserts.
- `dbt_project` contains staging (`stg_`), intermediate (`int_`) and mart models consistent with the project specification.
- `requirements.txt` lists `requests`, `psycopg2-binary`, and `dbt-postgres`.

## Suggested commit message
"feat: add Binance ingestion script, dbt models, and README for crypto analytics pipeline"

## How to submit
- Push your repository to GitHub:

```bash
git add .
git commit -m "feat: add Binance ingestion script, dbt models, and README for crypto analytics pipeline"
git push origin main
```

- Share the GitHub repository URL with the instructor.

## Notes & Next steps
- I did not run the ingestion or dbt commands here (may require PostgreSQL and network). Follow the Quick Setup to run locally and share any errors if you want me to help debug.
- To add Grafana dashboards, connect Grafana to the PostgreSQL datasource and create panels querying `dbt` mart tables.

---
If you'd like, I can:
- Run a dry dbt compile here (if you want) or
- Add example Grafana queries/dashboards or
- Open a PR with the README and commit on your behalf.
# DBT-Crypto-Market-Analytics-Pipeline
# DBT-Crypto-Market-Analytics-Pipeline
# DBT-Crypto-Market-Analytics-Pipeline
