# Day 1 — Lab 02 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 02: compare cost assumptions and measure a small local scan
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, delta-spark 3.3.3
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`

## What ran

The Lab 02 cell of [`day01/STUDENT.ipynb`](../../day01/STUDENT.ipynb): the cost model, then a Spark benchmark reading the same trips from CSV and from Bronze Delta version 0 (workspace `day01_bronze_qo_8n_b1`). It finished without errors, and the stage validation (`lab02_scan`) passed.

## Evidence and interpretation

Evidence: [cost_model_result.json](../results/day01/day01_bronze_qo_8n_b1/reports/cost_model_result.json), [benchmark.json](../results/day01/day01_bronze_qo_8n_b1/reports/benchmark.json)

**Cost model (TU = hypothetical teaching units, not money):**
- Always-on: 720 compute hours → 1460 TU per month
- Scheduled (2 work hours plus 0.25 startup hours per day): 67.5 hours → 185 TU per month
- Saving: 1275 TU, about 87%. Break-even is at 23.25 work hours per day.

**Scan:** both formats returned 72 rows, 72 non-null fares and a fare total of 1794.60, with matching payload hashes. Median time was 0.137 s for CSV and 0.939 s for Delta v0.

**Grain:** the population is one row per trip (72 rows, the base delivery only), and the query returns a single aggregate row.

**What this proves:** the two read paths give identical answers, and on this 72-row sample CSV was about 6.8× faster.
**What it does not prove:** real cloud cost, behaviour at production scale, or that CSV is generally faster than Delta. Delta's overhead (reading the transaction log) dominates on a file this small.

## Rerun and recovery

The benchmark did 1 warm-up and 4 measured runs per format, alternating which format went first (csv→delta, delta→csv, …). The results were identical every time, but timings moved: CSV 0.100–0.173 s, Delta 0.926–1.022 s. So the content is stable while elapsed time is noisy. I did not repeat the whole notebook.

## Decision and next step

**Decision:** use scheduled processing. At the assumed 2 hours of work per day it costs about one-eighth of always-on, and it only loses once work exceeds 23.25 hours per day.
**Limitation:** the sample is tiny, and OS, JVM and metadata caches were not controlled, so the timings are anecdotal.
**Next:** keep Delta for Silver because of its versioning and history (Day 3 corrections), not because of speed.

## Daily question

See [REFLECTION.md](REFLECTION.md).
