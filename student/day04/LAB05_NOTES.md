# Day 4 — Lab 05 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab 05: GPS events through a local Kafka broker into Delta, using one checkpointed Structured Streaming query
- Run date: 2026-12-03 (Asia/Riyadh)
- Code: course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Environment: Google Colab CPU runtime 2026.07, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3, Kafka broker 4.0.2 (local, `127.0.0.1:9092`, status `STARTED_HEALTHY_LOCAL_BROKER`)
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`
- Run `a55f2f3c4853426fa13b14b1f5351619`, topic `masar-day04-a55f2f3c4853426fa13b14b1f5351619` (2 partitions), on workspace `outputs/day01_bronze_qo_8n_b1` restored from the Day 3 handoff

## What ran

[`day04/STUDENT.ipynb`](../../day04/STUDENT.ipynb): setup, Drive restore, the Kafka broker start, then Lab 05. Kafka and Spark both really executed (`kafka_executed: true`). Nothing was skipped. Before starting, I closed the saved Day 3 runtime so Colab's free tier would allow a new session.

## Evidence and interpretation

Reports: [stream summary](../results/day04/day01_bronze_qo_8n_b1/reports/day04_stream_latest.json), [per-phase producer and consumer files](../results/day04/day01_bronze_qo_8n_b1/reports/day04/a55f2f3c4853426fa13b14b1f5351619/), [metrics](../results/day04/day04_metrics.json)

**All 13 streaming checks passed**, among them `producer_consumer_offsets_reconcile`, `transport_keys_always_unique`, `checkpoint_same_for_all_phases`, `late_event_retained` and `all_events_link_to_trusted_trips` (every GPS event points at a trip that exists in trusted Silver).

**Two different counts, on purpose:**
- **Transport receipts**, one per Kafka message (topic + partition + offset): 216 → 216 → 218 → **219**
- **Business events**, one per `event_id`: 216 → 216 → 216 → **217**

These are exactly the expected counts. The Bronze stream table keeps every receipt for lineage, and the Silver event table keeps one row per `event_id`.

**What this proves:** a redelivered message adds a receipt but not a new event, a late event is kept, and a restarted query continues from its checkpoint instead of re-reading everything.
**What it does not prove** (from the report): crash-recovery under stress, broker failover, a distributed deployment, or watermark-based late-data cut-offs.

## Rerun and recovery

| Phase | Transport rows | Unique events | Micro-batches | Run ID | Event digest |
|---|---|---|---|---|---|
| base | 216 | 216 | 0–2 | `979f342e…` | `e28fad43…` |
| restart | 216 | 216 | 3 | `655ef9bf…` | `e28fad43…` |
| replay | 218 | 216 | 3 | `c68a6806…` | `e28fad43…` |
| late | 219 | 217 | 4 | `a6fe48eb…` | `9ef81690…` |

All four phases shared one checkpoint (`checkpoints/day04/gps_a55f2f3c…`) and one query ID (`1f3684df…`), with a new run ID each time. That is the "same query identity, new execution" pattern the checks look for. The restart processed no new data. The replay added 2 receipts but left the event digest unchanged. Only the late phase changed business content, by adding one event.

## Decision and next step

**Decision:** keep every Kafka delivery in Bronze, de-duplicate on `event_id` for Silver, and give each streaming query exactly one checkpoint that is never deleted, so restarts resume instead of reprocessing.
**Limitation:** one local, unauthenticated broker and no watermark, so failover, security and late-data limits are untested.
**Next:** Lab 06 makes trip data pass a quality gate before anything is promoted.

## Daily question

See [REFLECTION.md](REFLECTION.md).
