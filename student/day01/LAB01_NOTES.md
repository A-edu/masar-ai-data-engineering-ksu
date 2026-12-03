# Day 1 — Lab 01 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 01: land the raw feeds, inspect them and preserve them in Bronze
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f` (`git rev-parse HEAD` in the Colab project folder)
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, delta-spark 3.3.3. The default "Latest" runtime failed the setup's Python check, so I switched to 2026.07.
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`
- Workspace: `outputs/day01_bronze_qo_8n_b1`

## What ran

All Day 1 cells of [`day01/STUDENT.ipynb`](../../day01/STUDENT.ipynb), in order: setup and version check, Drive mount and project creation, source inspection, business-key check, and Bronze ingestion with verification. Nothing was skipped and no cell raised an error after the runtime change. The dependency preflight listed no issues.

## Evidence and interpretation

Evidence: [source_inspection.json](../results/day01/day01_bronze_qo_8n_b1/reports/source_inspection.json), [bronze.json](../results/day01/day01_bronze_qo_8n_b1/reports/bronze.json)

| Measure | Observed |
|---|---|
| Source rows (trips / drivers / GPS events) | 72 / 6 / 216 |
| Duplicate keys, missing fields, orphan links, invalid coordinates | 0 |
| Bronze trip receipts | 144 (72 `base_001` + 72 `replay_002`) |
| Distinct `trip_id` in Bronze | 72 |
| Bronze checks passed | 7 of 7 |

**Grain:** one Bronze trips row = one trip as received in one delivery batch. `trip_id` is the business key; `_batch_id` tells deliveries apart.

**What this proves:** the files landed unchanged as real Delta tables (every column kept as a string, source hashes preserved), both deliveries were recorded, and the original 72-row snapshot is still readable.

**What it does not prove:** that fares, times or cities are correct for the business, that the data meets privacy requirements, or that ingestion is exactly-once in general.

**Data-quality observations:**
1. **Seen in the data:** 10 trip rows have city values in lower case with surrounding spaces (` riyadh ` ×4, ` jeddah ` ×3, ` dammam ` ×3). A naive group-by city would show six cities instead of three. Bronze keeps them as received; cleaning belongs in Silver.
2. **Risk:** any count or fare sum taken straight from Bronze trips would double the numbers because of the replay.
3. **Risk:** because CSV values land as strings, a bad fare or timestamp would pass Bronze silently and only fail when Silver casts types.

## Rerun and recovery

The repeat test was the deliberate second delivery of `trips.csv`: the trips table went from 72 rows at Delta version 0 to 144 rows at version 1, while distinct trips stayed at 72. Both batches have the same payload digest (`7257378390b1239dd31bb94fb9f8277f0bba15044b797f639cd31a094dd966ba`), so the content is identical. Only the delivery metadata (`_batch_id`, `_ingested_at`) differs, and that is excluded from the digest on purpose. I did not record a second full notebook run.

## Decision and next step

**Decision:** keep both deliveries in Bronze and resolve duplicates in Silver using `trip_id`, so the arrival history stays auditable.
**Limitation:** the repeated-batch protection assumes one writer, and each Bronze table commits separately, so there is no cross-table transaction.
**Next:** Day 2 builds typed, de-duplicated Silver tables and normalises the city labels.

## Daily question

See [REFLECTION.md](REFLECTION.md).
