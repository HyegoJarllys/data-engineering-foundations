# Data Engineering Foundations

A curated, hands-on trail through the foundations of data engineering and analytics, built
as a deliberate progression: from Python and pandas, to API ingestion, to SQL analytics,
to clean ETL engineering. Each stage builds on the previous one.

This repository is the **foundations layer** of my work. The production systems that build
on these skills live in separate repos (linked at the bottom).

## The trail

| Stage | Folder | Focus | Stack |
|-------|--------|-------|-------|
| 1 | [`01-python-pandas`](01-python-pandas) | Ingest, normalize and visualize data with pandas | Python, pandas, matplotlib |
| 2 | [`02-api-ingestion`](02-api-ingestion) | Consume a real public API and turn it into analysis | Python, requests, pandas |
| 3 | [`03-sql-analytics`](03-sql-analytics) | Model data in SQL, run multi-table joins, segment customers | SQLite, SQL, pandas |
| 4 | [`04-etl-challenges`](04-etl-challenges) | Production-style ETL: pure functions, immutability, data quality | JavaScript, SQL |

---

## Stage 1 - Python & pandas

| Project | What it does |
|---------|--------------|
| [`api-to-metrics-and-viz`](01-python-pandas/api-to-metrics-and-viz.ipynb) | Consume an API, build a DataFrame, compute metrics (averages, extremes) and produce charts. |
| [`ecommerce-json-normalization`](01-python-pandas/ecommerce-json-normalization.ipynb) | Normalize a nested JSON order feed into orders / items / customers tables, then compute business metrics and visualize. |

**Skills:** DataFrame manipulation, JSON normalization, aggregation, feature creation, matplotlib.

## Stage 2 - API ingestion

| Project | What it does |
|---------|--------------|
| [`crypto-coingecko-api`](02-api-ingestion/crypto-coingecko-api.ipynb) | Consume the live CoinGecko API, transform the JSON response into a pandas DataFrame, and analyze market cap, trading volume and 24h price variation, with matplotlib charts. |

**Skills:** REST API ingestion (`requests`), JSON to tabular transformation, exploratory analysis.

## Stage 3 - SQL analytics

Working over the public **Superstore** dataset (auto-downloaded via `kagglehub`).

| Project | What it does |
|---------|--------------|
| [`superstore-sql-python`](03-sql-analytics/superstore-sql-python.ipynb) | Dataset to SQLite to SQL queries to analysis to visualization: the Python + SQL loop that shows up in real pipelines. |
| [`superstore-multitable-joins`](03-sql-analytics/superstore-multitable-joins.ipynb) | Split the dataset into orders / customers / products tables and answer business questions with `JOIN` queries. |
| [`customer-segmentation`](03-sql-analytics/customer-segmentation.ipynb) | Customer analytics: who the best customers are, where the revenue concentrates, who is underused. Segmentation over aggregated customer metrics. |

![Customer segmentation output](03-sql-analytics/customer-segmentation-output.png)

**Skills:** SQLite modeling, `GROUP BY` / `JOIN` / aggregation, customer segmentation, Python + SQL integration.

## Stage 4 - ETL engineering challenges

Two focused challenges solved the way production data work should be: pure functions,
immutability, conservative type coercion and documented decisions.

| Challenge | What it does |
|-----------|--------------|
| [`challenge-1-ecommerce-event-cleaning`](04-etl-challenges/challenge-1-ecommerce-event-cleaning) | Sanitize a GA4 / `dataLayer` purchase event with a chained pure-function JS pipeline (dedup, price normalization, validation, total computation). |
| [`challenge-2-database-recovery-sql`](04-etl-challenges/challenge-2-database-recovery-sql) | Recover a corrupted JSON database (JS ETL) and model a single analytics-ready reporting table in SQL via `CREATE TABLE AS SELECT`. |

**Skills:** ETL sanitation, immutability, idempotency, canonical-data-at-rest, SQL modeling (CTAS), data quality.

---

## Skills map

**Languages:** Python, SQL, JavaScript
**Libraries:** pandas, numpy, matplotlib, requests
**Data:** SQLite, JSON, REST APIs, data cleaning, normalization, aggregation, segmentation
**Engineering:** pure functions, immutability, idempotent transforms, conservative type coercion

## Where this leads

These foundations feed directly into my production work:

- **[Olist Data Platform](https://github.com/HyegoJarllys/olist-data-platform)** - Airflow + dbt + BigQuery, Medallion architecture, 300+ data-quality tests.
- **[insights-llm (architecture)](https://github.com/HyegoJarllys/insights-llm-architecture)** - production agentic system integrating data, LLMs and tools.

---

*Author: **Hyego Maia** - Junior AI / Data Engineer · [GitHub](https://github.com/HyegoJarllys) · [LinkedIn](https://www.linkedin.com/in/hyego-maia-640ba0343)*
