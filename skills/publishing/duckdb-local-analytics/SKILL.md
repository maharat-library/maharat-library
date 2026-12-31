---
name: duckdb-local-analytics
description: Ask SQL questions directly over local CSV, JSON, NDJSON, and Parquet files with pinned DuckDB — no import step — with exact DECIMAL money sums, Arabic grouping and digit rules, and clear lines against SQLite, pandas, and jq. Original workflow text; tool linked, not bundled.
---

# DuckDB Local Analytics — SQL Over Files in Place

Original workflow built around DuckDB (MIT, DuckDB Foundation, https://duckdb.org), pinned as `duckdb==2.0.1`. The job it owns: analytical questions over local files — aggregate, join, rank — answered by one SQL statement pointed at the file, with no schema-and-import ceremony first. No upstream text or code is copied; see `ATTRIBUTION.md`.

## 1. Pin, local only

Install into a virtual environment, binary wheel only: `pip install --only-binary=:all: 'duckdb==2.0.1'`. Do not install extras blindly; the core wheel has no runtime dependencies. Keep queries on local files: no remote reads and no downloaded extensions unless the job explicitly asks for them and the source is trusted.

## 2. Query the file, not a copy of it

```python
import duckdb
rows = duckdb.sql("""
  SELECT city, category, sum(CAST(amount AS DECIMAL(14,2))) AS total
  FROM 'sales.csv'
  GROUP BY city, category
  ORDER BY total DESC
""").fetchall()
```

CSV, NDJSON, JSON (including nested arrays via `UNNEST`), and Parquet all read in place, with types sniffed. Joins between files and window functions (`rank()`, running `sum() OVER (...)`) work in the same statement. Converting a CSV you will query repeatedly to Parquet is worth it: in the trial the Parquet copy was 8.5× smaller and aggregation over it ran roughly 8× faster than over the CSV.

## 3. Money is DECIMAL, never DOUBLE

Numeric columns sniff as DOUBLE, and float sums drift: the trial's grand total came out 238592475.11999893 as DOUBLE and exactly 238,592,475.12 as `sum(CAST(amount AS DECIMAL(14,2)))`. Cast before summing, every time, and say so in the methodology note beside any published figure.

## 4. Arabic data rules

- **Grouping is exact.** Hamza and alef variants are different groups: أحمد and احمد, إبراهيم and ابراهيم stay separate. That is honest, but it means a published total can silently split one name into two rows. Decide a normalization policy before grouping names, apply it in a visible expression, and keep the original spelling in the output.
- **Sorting is codepoint order**, matching Python's default string sort — consistent and reproducible, but not linguistic Arabic collation. If a reader-facing list needs dictionary order, sort at presentation and say so.
- **Arabic-Indic digits do not cast.** `try_cast('١٢٣' AS INTEGER)` returns NULL silently. Normalize first, then assert no new NULLs appeared:

```sql
CAST(translate(replace(x, '٫', '.'), '٠١٢٣٤٥٦٧٨٩', '0123456789') AS DECIMAL(14,2))
```

- Arabic headers, quoted commas, and quoted newlines in CSV parse exactly; `length()` counts characters, not bytes.

## 5. Pick the neighbour when it fits better

SQLite remains the tool for application state and transactions. pandas fits when the data already lives in a DataFrame workflow. jq stays the JSON-shaping tool for reshaping documents; DuckDB is the tabular join-and-aggregate tool. Reaching for the neighbour is part of the method, not a failure of it.

## Trial record (2026-12-31)

100,000 synthetic sales rows with Arabic cities, categories, and products, plus a city dimension table, 20,000 NDJSON rows, nested JSON, and an edge-case CSV. All correctness checks passed: 70 city×category groups, join plus window functions in one query, DECIMAL grand total matching SQLite and pandas exactly, Parquet round-trip identical, Arabic sorting identical to Python and SQLite, hamza variants kept distinct, Arabic-Indic digit recipe verified. End-to-end first answer over the CSV took roughly 0.2–0.6 seconds against about 2.5–3.3 seconds for SQLite import-plus-query and about 0.8 seconds for pandas on the same machine; once data is inside SQLite, query speed is comparable — the win is skipping the import.

## Honest limits

Not a transactional database replacement, not a JSON reshaper, and no linguistic Arabic collation out of the box. Remote files, extensions, and cloud variants were outside the trial; verify before relying on them.
