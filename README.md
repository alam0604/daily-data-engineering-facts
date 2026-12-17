# ✧ Daily Data Engineering Facts

Every morning this repo picks a fresh **article or interview question** on **PySpark & Spark internals, Delta Lake, Azure Data Factory, Microsoft Fabric** and Databricks from **Medium, Hashnode and dev.to**, plus a quick fact.
Updated automatically by GitHub Actions at 06:00 IST.

📚 **Every past pick is kept forever in the [Archive](ARCHIVE.md)**, one file per day under `archive/YYYY/MM/`.

## Today's pick

<!-- FACT:START -->
### ✧ Interview question of the day

**[Azure Data Engineer Interview Question - The Copy Activity: ADF’s Most-Used Feature That Most…](https://medium.com/@sriwworldofcoding/azure-data-engineer-interview-question-the-copy-activity-adfs-most-used-feature-that-most-8227d5a10dc4)** by Sriw World of Coding · *Medium*

> If Azure Data Factory had a “most valuable player,” it would be the Copy Activity, hands down. It’s the single most-used component in… Continue reading on Medium »

**Quick fact (Spark Internals):** Dynamic Partition Pruning (Spark 3.0+) pushes a filter from a dimension table into the scan of a partitioned fact table at runtime, so unneeded partitions are never read.

<sub>updated 2026-12-17</sub>
<!-- FACT:END -->

## As a card

<img src="./cards/2026-12-17-4e955e.svg" alt="Today's data engineering pick" width="100%"/>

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
