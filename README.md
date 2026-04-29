# Seattle Public Library — Checkouts Analysis

An end-to-end data project built on **Databricks / PySpark** that cleans and analyses the Seattle Public Library's *Checkouts by Title* dataset (2024, ~2 million records).


## Project structure

| File | Description |
|------|-------------|
| `Seattle Library.dbc` | Databricks archive — import into your workspace to get both notebooks |
| `1. Cleaning` | Ingests the raw CSV, renames columns, fixes publication years, normalises subjects into a dimension table |
| `2. Analysis` | SQL + matplotlib queries covering checkout trends, top titles/creators/subjects, material-type breakdown, and decade-level patterns |

## Dataset

The original dataset contains 400M+ rows. For this project, data was filtered to **2024 only** and heavyweight columns (e.g. ISBN) were dropped, leaving ~2 million records.

| | Link |
|---|---|
| **Original source** | [data.seattle.gov — Checkouts by Title](https://data.seattle.gov/Community-and-Culture/Checkouts-by-Title/tmmm-ytt6/about_data) |
| **Pre-filtered download (~480 MB)** | [Checkouts\_by\_Title\_20250629.csv.zip](https://github.com/yuraparkk/uni_projects/releases/download/data_integration/Checkouts_by_Title_20250629-3.csv.zip) |

After downloading, unzip and upload the CSV to your Databricks DBFS at:

```
dbfs:/FileStore/library/Checkouts_by_Title_20250629_3.csv
```

## How to run

1. Import `Seattle Library.dbc` into your Databricks workspace (*File → Import*).
2. Upload the dataset to DBFS (see path above).
3. Run `1. Cleaning` — it writes a cleaned Delta table `clean_checkouts` plus `subjects_dim` and `subject_bridge`.
4. Run `2. Analysis` — all queries read from `clean_checkouts`.

## Key findings

- Checkouts peak in **January and December**, with a sharp dip in summer (July).
- **E-books and audiobooks** now outpace print checkouts.
- **Fiction dominates** subject demand — fantasy, mystery, and romance lead every month.
- Readers strongly prefer **contemporary titles**; demand drops off sharply for older publications.

## Future work

- Join with Amazon / Goodreads ratings to correlate popularity with review scores.
- Scale up to the full 20-year history to surface long-term yearly trends.
