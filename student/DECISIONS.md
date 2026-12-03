# Architecture decision log

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Decision

**Choice:** a small lakehouse, with Delta tables in Bronze → Silver → Gold layers, processed by Spark on a schedule rather than an always-on cluster.

**Context:** synthetic Masar transport feeds (trips, drivers, GPS events) that can arrive more than once, arrive late or need correcting, and that must later serve both BI reports and AI features.

**Alternatives considered:**
- *Plain data lake (CSV/Parquet files only):* cheapest and simplest, but no table versions or history, so a bad overwrite or a duplicate delivery is hard to see or undo.
- *Warehouse only:* strong governed SQL, but a poorer fit for keeping raw files exactly as received and for the streaming and AI-feature work later in the course.

## Reason and evidence

- **Raw history must survive redelivery.** Bronze kept 144 receipts for 72 trips, and Delta version 0 still reads back the original 72 rows ([bronze.json](results/day01/day01_bronze_qo_8n_b1/reports/bronze.json)). A plain overwrite would have lost this.
- **Scheduling is cheaper under our assumption.** 185 TU vs 1460 TU per month at 2 work hours per day ([cost_model_result.json](results/day01/day01_bronze_qo_8n_b1/reports/cost_model_result.json)). TU are a teaching unit, not a price.
- **Speed is not the reason for Delta.** On the 72-row scan, Delta was slower than CSV (median 0.939 s vs 0.137 s, [BENCHMARKS.md](BENCHMARKS.md)). We choose Delta for versioning, constraints and history.

## Consequences

- **Complexity:** more moving parts (Spark, Delta logs, layer rules) than a folder of files.
- **Cost:** the saving depends entirely on the assumed work hours, startup overhead and unit prices.
- **Reliability:** each table commits on its own, and the duplicate-batch guard assumes a single writer.
- **Privacy:** only synthetic data, in a public repository. Access control and retention are not implemented yet (Day 4 governance).
- **What would change the decision:** a workload above about 23.25 hours per day (always-on becomes cheaper), a need for only governed SQL reporting (a warehouse may be enough), or consumers needing results faster than a schedule can deliver.
