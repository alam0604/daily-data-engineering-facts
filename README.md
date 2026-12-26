# ✧ Daily Data Engineering Facts

Every morning this repo picks a fresh **article or interview question** on **PySpark & Spark internals, Delta Lake, Azure Data Factory, Microsoft Fabric** and Databricks from **Medium, Hashnode and dev.to**, plus a quick fact.
Updated automatically by GitHub Actions at 06:00 IST.

📚 **Every past pick is kept forever in the [Archive](ARCHIVE.md)**, one file per day under `archive/YYYY/MM/`.

## Today's pick

<!-- FACT:START -->
### ✧ Read of the day

**[Fixing a Slow Delta Table in Microsoft Fabric with OPTIMIZE, Z-Order and V-Order](https://isaactonyloi-it.medium.com/fixing-a-slow-delta-table-in-microsoft-fabric-with-optimize-z-order-and-v-order-346fe21386c3)** by Isaac Tonyloi · *Medium*

> I asked a sales table in Microsoft Fabric for the orders of one customer, and it took 4.2 seconds. That may not sound slow, but the table… Continue reading on Medium »

**Quick fact (PySpark Performance):** Avoid count() just to check emptiness. df.isEmpty() (Spark 3.3+) or len(df.take(1)) == 0 stops after the first row.

<sub>updated 2026-12-26</sub>
<!-- FACT:END -->

## As a card

<img src="./cards/2026-12-26-d37ecf.svg" alt="Today's data engineering pick" width="100%"/>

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
