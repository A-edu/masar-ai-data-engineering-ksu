# Day 5 — Lab 08 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 08: consume the release as BI and AI outputs, reconcile totals, and check feature timing and label honesty
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, Spark 3.5.8, Delta Lake 3.3.3
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`
- Serving run `aac90e4ccb3c40ec9035367890dc1278`, reading live release `51d7482d7d3641e2bb14a99a46e122f0`

## What ran

The Lab 08 cell (`run_serving_lab`) of [`day05/STUDENT.ipynb`](../../day05/STUDENT.ipynb). It ran the BI reporting query, the reconciliation and grain checks, and the AI feature and label inspection, then exported the eight products as CSV. No errors.

## Evidence and interpretation

Reports: [serving summary](../results/day05/day01_bronze_qo_8n_b1/reports/day05_serving_latest.json), [metrics](../results/day05/day05_metrics.json), and the CSV exports in [`reports/serving/aac90e4c…/`](../results/day05/day01_bronze_qo_8n_b1/reports/serving/aac90e4ccb3c40ec9035367890dc1278/) (for example [bi_fact_trips.csv](../results/day05/day01_bronze_qo_8n_b1/reports/serving/aac90e4ccb3c40ec9035367890dc1278/bi_fact_trips.csv) and [ai_zone_hourly_labels.csv](../results/day05/day01_bronze_qo_8n_b1/reports/serving/aac90e4ccb3c40ec9035367890dc1278/ai_zone_hourly_labels.csv))

**All 16 serving checks passed.** They cover a schema and key check for each of the eight products, plus `fact_grain_75`, `foreign_keys_valid`, `gold_fact_totals_match`, `events_aggregated_before_join`, `group_grains_reconcile`, `labels_not_fabricated`, `feature_availability_checked` and `feature_label_keys_aligned`.

**BI reconciliation:**

| Zone | Trips | Fare (SAR) |
|---|---|---|
| Z_DAMMAM | 25 | 670.40 |
| Z_JEDDAH | 25 | 625.20 |
| Z_RIYADH | 25 | 585.00 |
| **Total** | **75** | **1,880.60** |

This is the same 75 trips and SAR 1,880.60 as Day 3's corrected Silver and Day 4's approved snapshot. The final project also has 217 distinct GPS events. GPS events were aggregated *before* being joined to trips, so they can't multiply trip rows.

**AI feature at the cutoff (Dammam example):** `as_of` 2026-06-04 03:05 UTC, predicting the 04:00 hour. `completed_trips_24h` = **8**, computed over the window from 2026-06-03 03:05 to the cutoff. The newest source used was available at 03:00, before the cutoff. All three zones have `completed_trips_24h` = 8. The model inputs are only `zone_key`, `completed_trips_24h`, `avg_duration_seconds_24h` and `history_available`.

**Future label:** `target_trip_count` = **NULL**, `label_status` = `UNOBSERVED`, `label_available_at_utc` = NULL, for all 3 zones. The next hour hadn't happened at the cutoff, so its trip count is unknown. NULL means "not observed yet", **not** "zero trips". Using it as an input would leak the future into the model.

**What this proves:** BI and AI consumers read one consistent release. The totals reconcile across Gold, fact and dimensions. Features only use data that existed at the cutoff, and labels are not invented.
**What it does not prove** (from the report): any model training or accuracy, a Power BI connection, public deployment, or full course approval.

## Rerun and recovery

The serving run read the rebuilt release `51d7482d…`. Lab 07 showed it has the same business content as the first release `cd8127e1…`, so the BI and AI results would be identical from either one. The CSV exports record a SHA-256 per file in `serving.json`, so a later re-export can be compared byte for byte.

## Decision and next step

**Decision:** BI uses `bi.fact_trips` plus the three dimensions (grain: one trip). AI uses `ai.zone_hourly_features` (grain: zone × cutoff × prediction hour), with the label kept in a separate table that stays NULL until the outcome is observed.
**Limitation:** with three feature rows and no observed labels there is nothing to train on, and that is intentional for this fixture.
**Next:** final project write-up and submission.

## Daily question

See [REFLECTION.md](REFLECTION.md).
