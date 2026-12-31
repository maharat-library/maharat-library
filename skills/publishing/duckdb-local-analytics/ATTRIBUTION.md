# Attribution

Original workflow text built around DuckDB, MIT License, Copyright Stichting DuckDB Foundation, verified at source and in the 2.0.1 wheel 2026-12-31: https://duckdb.org — pinned `duckdb==2.0.1`. The wheel also ships an experimental Spark layer under Apache-2.0; this skill neither copies nor redistributes it. No upstream code or text copied; tool linked, not bundled.

Trial record (2026-12-31, neutral synthetic data, seed 42): 100,000 Arabic sales rows queried in place from CSV/NDJSON/JSON/Parquet; DECIMAL grand total 238,592,475.12 exact (DOUBLE drifted); Arabic sorting codepoint-exact, hamza variants distinct groups; Arabic-Indic digits cast to NULL silently with a verified translate recipe; Parquet 8.5× smaller than CSV. Verdict: pass for local file analytics.
