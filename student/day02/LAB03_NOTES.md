# Day 2 — Lab 03 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 03: stage and type the Bronze feeds, merge late data into Silver, then rebuild the same logic with dbt
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8 with dbt-spark 1.9.1
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`
- Workspace: Day 1 handoff restored from Drive into a separate resume folder (status `RESTORED_IN_SEPARATE_WORKSPACE`, 48 files), continuing `outputs/day01_bronze_qo_8n_b1`. dbt ran in its own workspace, `outputs/dbt_validation_me97h_st`.

## What ran

[`day02/STUDENT.ipynb`](../../day02/STUDENT.ipynb), in order: setup, Drive restore, Lab 03a staging, Lab 03b incremental Silver, and the Lab 03 dbt run. The first Drive mount attempt timed out while waiting for permission; rerunning the cell mounted Drive and restored Day 1 normally. No lab cell raised an error.

## Evidence and interpretation

Reports: [staging](../results/day02/day01_bronze_qo_8n_b1/reports/day02_staging_latest.json), [Silver scenarios](../results/day02/day01_bronze_qo_8n_b1/reports/day02_silver.json), [final Silver rows](../results/day02/day01_bronze_qo_8n_b1/reports/day02_expected_vs_actual.json), [dbt](../results/day02/dbt_validation_me97h_st/reports/dbt_attempt.json), [metrics](../results/day02/day02_metrics.json)

**Lab 03a, staging (5 of 5 checks passed):** 144 staged trip rows (both Bronze deliveries), 6 drivers and 216 GPS events. Values were cast to proper types and matched an independent source oracle. City labels are now clean: the 10 messy values from Day 1, such as ` riyadh `, appear as `Riyadh`.

**Lab 03b, Silver (5 of 5 checks passed):** 75 trips, one row per `trip_id`, with a total fare of SAR 1,875.60. That is the 72 base trips (SAR 1,794.60) plus 3 late trips, `SYN_LATE001`–`003`, worth SAR 25 + 27 + 29 = 81. The late trips are dated 2026-06-01 (local), which gives 27 / 24 / 24 trips for 1, 2 and 3 June.

**dbt (status `PASSED_DBT_NATIVE`, 0 warnings):** every phase ran 3 staging models, 13 pre-merge tests, 3 source-freshness checks and a 29-node `dbt build`. `docs generate` then documented 6 models and 3 sources.

| dbt phase | Business rows | Fare total (SAR) |
|---|---|---|
| base | 72 | 1794.60 |
| rerun | 72 | 1794.60 |
| late | 75 | 1875.60 |
| late_replay | 75 | 1875.60 |

**Grain:** Silver has one row per business trip (`trip_id`), holding the latest approved revision. Staging still has one row per received copy (144).

**What this proves:** the Spark MERGE and the dbt models reach the same answer (75 trips, SAR 1,875.60), and that answer agrees with the course's independent expected values for this fixed dataset. Repeating a delivery doesn't change it.

**What it does not prove:** correct handling of *changed* fares for an existing trip (that's Day 3), safety with several writers at once, or behaviour at real data volumes.

## Rerun and recovery

| Silver scenario | Bronze receipts | Silver rows | Delta version | Business digest |
|---|---|---|---|---|
| base_and_replay | 144 | 72 | 0 | `436a9e8c…` |
| same_input_rerun | 144 | 72 | 0 | `436a9e8c…` |
| late_batch | 147 | 75 | 1 | `0d16e279…` |
| same_batch_retry | 147 | 75 | 1 | `0d16e279…` |
| intentional_redelivery | 150 | 75 | 1 | `0d16e279…` |

Rerunning the same input and retrying the same batch were no-ops: the Delta version did not move. Redelivering the late file added 3 more receipts to Bronze (147 → 150), but Silver's row count, version and business digest stayed the same. The receipt history grows while business content stays fixed, which is the intended behaviour.

## Decision and next step

**Decision:** keep `trip_id` as the Silver merge key, so a repeated or retried delivery can never create extra trips or extra revenue. All receipts stay in Bronze for audit.
**Limitations:** the batch guard assumes a single writer. If two copies of the same trip disagree at the same revision, the pipeline stops ("explicit correction handling" needed) rather than picking one. dbt's incremental Silver model only looks back 3 days of ingestion time unless `reprocess_all` is set.
**Next:** Day 3 adds an approved-correction policy, Delta constraints and time travel for changed values.

## Daily question

See [REFLECTION.md](REFLECTION.md).
