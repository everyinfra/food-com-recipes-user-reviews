# Food.com Recipes & User Ratings Interactions Dataset

> 180K+ structured recipes and 700K+ user ratings/reviews from Food.com for recommender systems — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,690,865-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,690,865` total rows, `259.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `RAW_interactions.parquet` | 536,872 | 136.48 MB | [Download Parquet](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/do |
| `RAW_recipes.parquet` | 232,273 | 73.01 MB | [Download Parquet](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/do |
| `PP_recipes.parquet` | 178,265 | 39.33 MB | [Download Parquet](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/do |
| `interactions_train.parquet` | 698,901 | 7.23 MB | [Download Parquet](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/do |
| `PP_users.parquet` | 25,076 | 2.96 MB | [Download Parquet](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/do |
| `interactions_test.parquet` | 12,455 | 0.19 MB | [Download Parquet](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/do |
| `interactions_validation.parquet` | 7,023 | 0.11 MB | [Download Parquet](https://github.com/everyinfra/food-com-recipes-user-reviews/releases/do |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `RAW_interactions.parquet` | 536,872 | 136.48 MB | user_id, recipe_id, date, rating, review |
| `RAW_recipes.parquet` | 232,273 | 73.01 MB | name, id, minutes, contributor_id, submitted |
| `PP_recipes.parquet` | 178,265 | 39.33 MB | id, i, name_tokens, ingredient_tokens, steps_tokens |
| `interactions_train.parquet` | 698,901 | 7.23 MB | user_id, recipe_id, date, rating, u |
| `PP_users.parquet` | 25,076 | 2.96 MB | u, techniques, items, n_items, ratings |
| `interactions_test.parquet` | 12,455 | 0.19 MB | user_id, recipe_id, date, rating, u |
| `interactions_validation.parquet` | 7,023 | 0.11 MB | user_id, recipe_id, date, rating, u |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/food-com-recipes-user-reviews/releases/download/v2026.12/RAW_interactions.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("RAW_interactions.parquet")
```

## Schema Preview (`RAW_interactions.parquet`)

| Column | Parquet Type |
| --- | --- |
| `user_id` | `VARCHAR` |
| `recipe_id` | `VARCHAR` |
| `date` | `VARCHAR` |
| `rating` | `VARCHAR` |
| `review` | `VARCHAR` |
| `column005` | `VARCHAR` |
| `column006` | `VARCHAR` |
| `column007` | `VARCHAR` |
| `column008` | `VARCHAR` |
| `column009` | `VARCHAR` |
| `column010` | `VARCHAR` |
| `column011` | `VARCHAR` |
| `column012` | `VARCHAR` |
| `column013` | `VARCHAR` |
| `column014` | `VARCHAR` |
| `column015` | `VARCHAR` |
| `column016` | `VARCHAR` |
| `column017` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Pair historical food review corpora with live consumer social reviews via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-foodcom-a&utm_source=github&utm_medium=dataset&utm_campaign=food-com-recipes-user-reviews
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset shuyangli94/food-com-recipes-and-user-interactions and original public platform records) and enriched with reproducible refresh tooling._
