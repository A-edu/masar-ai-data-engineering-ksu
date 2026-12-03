# Day 3 — Lab 04 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 04: Delta transactions, an approved fare correction, and safe maintenance and recovery
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`
- Workspace: Day 2 handoff restored from Drive into a separate resume folder (`RESTORED_IN_SEPARATE_WORKSPACE`, 894 files), continuing `outputs/day01_bronze_qo_8n_b1`. Run IDs: transactions `dc9483cd76e14712b7bf06e78e2e1aec`, maintenance `cca9baa747b148718534d073bc3d1752`.

## What ran

[`day03/STUDENT.ipynb`](../../day03/STUDENT.ipynb), in order: setup, Drive restore, Lab 04a transactions and approved revisions, and Lab 04b safe maintenance and recovery. Colab first refused to start a runtime ("too many sessions") because the Day 1 and Day 2 runtimes were still open. I closed them, since both days were already saved, and the run then proceeded. No lab cell raised an error and nothing was skipped.

## Evidence and interpretation

Reports: [transactions](../results/day03/day01_bronze_qo_8n_b1/reports/day03_transactions.json), [maintenance](../results/day03/day01_bronze_qo_8n_b1/reports/day03_maintenance_latest.json), [metrics](../results/day03/day03_metrics.json)

**Lab 04a, the correction (6 of 6 checks passed):**
- The approved revision changed trip `SYN_T0001` from SAR 18.00 to **SAR 23.00**. Silver stayed at **75 rows**, and the total rose by exactly SAR 5, from 1,875.60 to **SAR 1,880.60**, matching the expected value.
- Reading the table at the previous Delta version (1) still returned the pre-correction data, so the history is intact.
- A same-revision conflict (same trip and revision, different payload) was **rejected** instead of guessed. A batch mixing valid and invalid rows was rejected **as a whole**, so nothing partial was committed.
- **Intentional rejection:** writing a fare of −5.00 broke the CHECK constraint `fare_nonnegative` (`DeltaInvariantViolationException`). The committed table stayed at version 2 with the same business digest (`1321d375…`).

**Lab 04b, maintenance on isolated copies (7 of 7 checks passed):**
- **Schema guard:** a write with an unexpected column failed with `AnalysisException` (schema mismatch), and that copy was unchanged.
- **Approved schema evolution:** adding a `surcharge` column kept all 75 business rows. 1 row has a value and 74 are NULL.
- **OPTIMIZE:** compacted 4 files (28,486 bytes) into 1 (12,739 bytes) with identical values. No speed-up is claimed.
- **DELETE then RESTORE:** deleting `SYN_T0001` on a copy left 74 rows (version 1). `RESTORE` to version 0 brought back 75 rows and the original digest, recorded as a *new* commit (version 2) instead of erasing history.
- **VACUUM:** dry run only, with 168-hour retention, 0 candidates and 0 files deleted.
- The trusted Silver table was untouched by all of this. It ended at version 4 with the corrected digest.

**Grain:** still one row per `trip_id` in Silver, holding the highest approved `source_revision`.

**What this proves:** for this dataset, an approved correction is applied exactly once. Replays and stale revisions can't change values, and bad writes are blocked atomically without touching committed data. Risky maintenance can be practised on copies and undone with RESTORE.

**What it does not prove** (listed by the reports themselves): concurrent-writer safety, multi-table ACID, crash durability, cloud deployment, real deletion of expired files by VACUUM, or any performance gain from compaction.

## Rerun and recovery

| Silver step | Delta version | Rows | Business digest |
|---|---|---|---|
| before correction (from Day 2) | 1 | 75 | `0d16e279…` |
| approved correction applied | 2 | 75 | `1321d375…` |
| same revision replayed | 3 | 75 | `1321d375…` |
| older (stale) revision delivered | 4 | 75 | `1321d375…` |

The replay and the stale delivery each created a commit, but the business digest didn't move. The fare stayed SAR 23.00 and was not adjusted again. On the recovery copy, the digest went `1321d375…` → `69ba5ff6…` (after DELETE) → `1321d375…` (after RESTORE).

## Decision and next step

**Decision:** corrections enter Silver only through a revision-aware MERGE on `trip_id`. A newer approved revision wins, an identical replay is a no-op, an older revision is ignored, and a same-revision conflict stops for human review. Keep the `fare_nonnegative` constraint on the trusted table. Do schema changes, compaction and deletes on copies first, and keep VACUUM as a dry run that respects the retention window.
**Limitation:** everything ran with one writer on a 75-row table, so concurrency and scale behaviour are untested.
**Next:** Day 4 streams GPS events through Kafka and adds a Great Expectations quality gate on top of this corrected Silver.

## Daily question

See [REFLECTION.md](REFLECTION.md).
