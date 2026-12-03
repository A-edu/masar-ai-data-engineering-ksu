# Day 5 — Lab 07 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 07: build a validated Gold/serving release, survive a deliberate failure, and rebuild
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`
- Workspace: `outputs/day01_bronze_qo_8n_b1`, restored from the Day 4 handoff into a separate resume folder

## What ran

The Lab 07 cell (`run_recovery_exercise`) of [`day05/STUDENT.ipynb`](../../day05/STUDENT.ipynb). Spark executed. This lab doesn't use Kafka or dbt, and nothing was skipped. Before starting, I closed the saved Day 4 runtime, which also stopped its Kafka broker.

## Evidence and interpretation

Reports: [recovery summary](../results/day05/day01_bronze_qo_8n_b1/reports/day05_recovery.json), [failed candidate](../results/day05/day01_bronze_qo_8n_b1/reports/day05_failures/fb9ba6cb9c254144859a719564f03a83.json), [live release pointer](../results/day05/day01_bronze_qo_8n_b1/reports/day05_gold_latest.json), release manifests [`cd8127e1…`](../results/day05/day01_bronze_qo_8n_b1/mini_lakehouse/serving_releases/cd8127e194e747c085d9cf84d565954c/release.json) and [`51d7482d…`](../results/day05/day01_bronze_qo_8n_b1/mini_lakehouse/serving_releases/51d7482d7d3641e2bb14a99a46e122f0/release.json)

**Inputs (pinned in each manifest):** the approved 75-trip snapshot from Day 4 (`silver/validated_day04/53e6a695…`, version 0) and the 217 unique GPS events from the Day 4 stream (`silver/gps_events_day04/a55f2f3c…`, version 0). Decision cutoff `as_of` = `2026-06-04T03:05:00Z`.

**The eight products in a release:**

| Product | Rows | One row means… |
|---|---|---|
| `gold.zone_hourly_demand` | 75 | one zone in one hour |
| `gold.driver_daily` | 18 | one driver on one local date |
| `bi.fact_trips` | 75 | one trip |
| `bi.dim_zone` | 3 | one zone (Riyadh, Jeddah, Dammam) |
| `bi.dim_driver` | 6 | one driver |
| `bi.dim_date` | 3 | one date (1–3 June) |
| `ai.zone_hourly_features` | 3 | one zone × cutoff × prediction hour |
| `ai.zone_hourly_labels` | 3 | one zone × prediction hour (future, unobserved) |

**The deliberate failure:** run `fb9ba6cb…` raised `InjectedFailure` ("Deliberate failure after table 1") after writing only `gold.zone_hourly_demand`. The report shows `committed_release_exists: false` and `previous_pointer_preserved: true`. The half-built release was never published, and consumers kept reading the previous good one.

**All 4 recovery checks passed:** `injected_failure_observed`, `previous_release_preserved`, `rebuild_has_new_identity`, `content_equal`.

**What this proves:** publishing works like a pointer switch. A candidate only becomes "live" once all eight tables are written and validated, so a crash mid-build can't expose partial data.
**What it does not prove** (from the manifests): atomicity across all tables at once, safety with several publishers, production-scale performance, or dbt execution. The recovery report also notes it ran in the same Spark session, not a fresh environment.

## Rerun and recovery

| Step | Run ID | Result |
|---|---|---|
| first valid release | `cd8127e1…` | published |
| injected failure | `fb9ba6cb…` | 1 of 8 tables written, not published, pointer unchanged |
| rebuild | `51d7482d…` | published, now the live pointer |

The rebuild has a new identity (new run ID and manifest), but its business contents are equal to the first release (`content_equal: true`). Same inputs plus the same cutoff gave the same answer.

## Decision and next step

**Decision:** serve consumers only through the release pointer. Build each release completely, validate it, and only then switch the pointer, keeping the previous release until the new one is proven.
**Limitation:** one publisher, one Spark session, a tiny dataset.
**Next:** Lab 08 queries the published release as BI and AI consumers.

## Daily question

See [REFLECTION.md](REFLECTION.md).
