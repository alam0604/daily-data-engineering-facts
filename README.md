# ✧ Daily Data Engineering Facts

Every morning this repo picks a fresh **article or interview question** on **PySpark & Spark internals, Delta Lake, Azure Data Factory, Microsoft Fabric** and Databricks from **Medium, Hashnode and dev.to**, plus a quick fact.
Updated automatically by GitHub Actions at 06:00 IST.

📚 **Every past pick is kept forever in the [Archive](ARCHIVE.md)**, one file per day under `archive/YYYY/MM/`.

## Today's pick

<!-- FACT:START -->
### ✧ Read of the day

**[AWS Glue 6.1 Benchmarking: Spark 4.1.3, Graviton Workers, and ETL Cost Optimization](https://dev.to/omayrashraf/aws-glue-61-benchmarking-spark-413-graviton-workers-and-etl-cost-optimization-5gp4)** by Muhammad Umair Ashraf · *dev.to*

> A practical guide to benchmarking AWS Glue 6.1, comparing Spark ETL performance, evaluating Graviton workers, and optimizing cloud data pipeline costs.

**Quick fact (PySpark Performance):** Data skew fix: salting. Add a random suffix to the hot key on the big side, explode the small side across the same suffixes, join, then aggregate back.

<sub>updated 2026-12-24</sub>
<!-- FACT:END -->

## As a card

<img src="./cards/2026-12-24-da8d13.svg" alt="Today's data engineering pick" width="100%"/>

Embed it anywhere (e.g. your profile README):

```md
<img src="https://raw.githubusercontent.com/alam0604/daily-data-engineering-facts/main/fact.svg" width="100%"/>
```

## How it works

Two GitHub Actions run every morning:

1. **Daily fact** (06:00 IST) runs `daily_pick.py`. It reads Medium tag feeds, the dev.to API and the Hashnode API, keeps only relevant posts (no course ads or job posts), and picks one. Odd days favour interview questions, even days favour articles. It updates this README, `fact.svg` and `today.json`.
2. **Archive fact** runs right after it and calls `archive_fact.py`. It saves the pick permanently:
   - `archive/YYYY/MM/YYYY-MM-DD.md`, one file per day
   - `archive/index.json`, every pick ever made
   - `ARCHIVE.md`, the list of all days, newest first

Other details:

- `history.json` remembers every pick so nothing repeats.
- If all sources are down, it falls back to the built-in fact bank in `update_fact.py`.
- No API keys and no cost. Change topics by editing the tag lists at the top of `daily_pick.py`.

All articles belong to their authors; this repo only links to them.

Run it now: **Actions → Daily fact → Run workflow**.
