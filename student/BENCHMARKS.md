# Benchmark evidence

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Measurement contract

- **Input:** the 72 base trip rows, read once from `trips.csv` and once from Bronze Delta version 0
- **Environment:** Google Colab CPU runtime 2026.07, local-mode Spark 3.5.8, delta-spark 3.3.3, Python 3.12.13, Java 17
- **Query:** count rows, count non-null fares and sum the fares, collected to the driver
- **Repeats:** 1 warm-up and 4 measured runs per format, with the order alternated each round
- **Caching:** no explicit Spark cache. OS, JVM and metadata caches were not controlled.
- **Timed:** query construction, planning, the Spark action and collect. **Not timed:** Spark session startup and ingestion.
- **Equal-result test:** both returned 72 rows, 72 fares and a total of 1794.60, with identical payload hashes (`7257378390b1…6ba`)

## Observed values

Measured on 2026-12-03, in seconds ([benchmark.json](results/day01/day01_bronze_qo_8n_b1/reports/benchmark.json)):

| Format | Run 1 | Run 2 | Run 3 | Run 4 | Median | Min | Max |
|---|---|---|---|---|---|---|---|
| CSV | 0.100 | 0.144 | 0.173 | 0.130 | 0.137 | 0.100 | 0.173 |
| Delta v0 | 0.938 | 1.022 | 0.941 | 0.926 | 0.939 | 0.926 | 1.022 |

In this run the Delta median was about 6.8× the CSV median.

**Hypothetical cost assumptions (not measurements)** ([cost_model_result.json](results/day01/day01_bronze_qo_8n_b1/reports/cost_model_result.json)): 30 days, 4 cores at 0.50 TU per core-hour, 2 work hours plus 0.25 startup hours per day, 100 GiB at 0.20 TU per GiB-month, and 30 TU per month extra for the scheduler.

| Scenario | Compute hours per month | Total TU per month |
|---|---|---|
| Always-on | 720 | 1460 |
| Scheduled | 67.5 | 185 |

## Limits

72 rows on one Colab VM say nothing reliable about cloud bills, behaviour with millions of rows, or which format is faster in general. At this size, Delta's fixed overhead of reading its transaction log dominates, and that overhead shrinks relative to the work as data grows. The cost model also leaves out real provider prices, tax, egress, request fees, latency targets and production sizing.
