# Day 4 — Lab 06 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 06: reject, quarantine and revalidate a trip candidate with Great Expectations and the `MASAR_QUALITY_V1` policy
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, Spark 3.5.8, Delta Lake 3.3.3, Great Expectations 1.7.0
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`
- Quality run `53e6a69531564a74b3309fd9b439a6be`, on workspace `outputs/day01_bronze_qo_8n_b1`

## What ran

The Lab 06 cell of [`day04/STUDENT.ipynb`](../../day04/STUDENT.ipynb). It ran three real GX checkpoints (trusted, mixed, rechecked), the native rule policy, a Delta quarantine write and an approved-table write. The red text in the cell output is library deprecation warnings (`datetime.utcnow`), not errors.

## Evidence and interpretation

Reports: [quality summary](../results/day04/day01_bronze_qo_8n_b1/reports/day04_quality_latest.json), [mixed-candidate policy with reason codes](../results/day04/day01_bronze_qo_8n_b1/reports/day04_quality/53e6a69531564a74b3309fd9b439a6be/mixed_policy.json), [GX result for the failed candidate](../results/day04/day01_bronze_qo_8n_b1/reports/day04_quality/53e6a69531564a74b3309fd9b439a6be/gx_mixed/checkpoint_result.json), [metrics](../results/day04/day04_metrics.json)

**All 9 quality checks passed.**

| GX checkpoint | Rows | Result |
|---|---|---|
| trusted (current Silver) | 75 | ✅ success |
| mixed candidate | 82 | ❌ failed, as intended |
| rechecked new candidate | 75 | ✅ success |

**Why the 82-row candidate was blocked:** two batch-level blockers, `VOLUME_MISMATCH` (82 rows where 75 are expected) and `ROW_RULE_FAILURE`. The policy found 7 bad rows, a rejection rate of 8.5%, one of each type:

| Row | trip_id | Reason |
|---|---|---|
| 1 | *(null)* | `MISSING_TRIP_ID` |
| 2 | `SYN_BAD002` | `INVALID_FARE` (−5.00) |
| 3 | `SYN_BAD003` | `UNKNOWN_DRIVER` (`SYN_D999`) |
| 4 | `SYN_BAD004` | `INVALID_TIMESTAMP` (no start time) |
| 5 | `SYN_BAD005` | `INVALID_DURATION` (−28,800 s, end before start) |
| 6 | `SYN_BAD006` | `INVALID_DISTANCE` (0.00 km) |
| 7 | `SYN_BAD007` | `INVALID_CITY` |

The whole candidate was **not promoted** (`promote_allowed: false`). The 7 rows went to a Delta quarantine table with their reasons. A *new* 75-row candidate was then built and passed GX. Only then was it written as the approved table, and its business digest (`1321d375…`) is identical to Day 3's corrected Silver. The source Silver table was not touched.

**Other gates:** freshness passed (delivery 240 s old vs a 300 s limit; source event 33,540 s vs 43,200 s). The city distribution matched the baseline (25 / 25 / 25, distance 0.0 vs a 0.1 warning threshold). These are fixture-relative teaching thresholds, not real SLOs.

**Grain:** one row per `trip_id` in the candidate, approved and quarantine tables.

**What this proves:** one bad row is enough to stop a whole batch. Bad rows are kept with a reason rather than silently dropped, and only a separately revalidated snapshot is approved.
**What it does not prove** (from the report): quality performance at production scale, enforcement of access permissions, or legal compliance.

## Rerun and recovery

The 82-row candidate stays on disk for diagnosis. It was not deleted or overwritten. Re-reading the quarantine and approved Delta tables returned the same contents (`quarantine_delta_readback` and `approved_readback_same_business_contents` both true). The data docs exist for all three checkpoints.

## Decision and next step

**Decision:** promote all or nothing. A failed candidate is never "partly approved". Invalid rows are quarantined with reason codes for the data steward, and downstream consumers may only use the newly validated 75-trip snapshot.
**Limitation:** the rules and thresholds are fixed for this classroom dataset, and who may read the quarantine table is a design decision that isn't technically enforced here.
**Next:** Day 5 builds Gold, BI and AI outputs from this approved snapshot.

## Daily question

See [REFLECTION.md](REFLECTION.md).
