# Governance evidence

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Dataset and ownership

- **Dataset:** `MASAR_SMALL_V1`, a fixed **synthetic** transport dataset (trips, drivers and GPS events, all with `SYN_` identifiers). Manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`.
- **Source path:** `data/masar-small-v1` in the course repository. It is never edited, so every run uses identical inputs.
- **Purpose and permitted use:** learning ingestion, quality, traceability and controlled downstream use in SDA-DSC-214. Course exercises only. It contains no real people, and this file contains no real contact details.
- **Roles:** our team covers all four roles in this exercise.
  - **Data owner:** approves the purpose and who may access each layer.
  - **Operator:** investigates failed runs, such as the Day 2 Drive timeout or Colab's session limit on Day 3.
  - **Data steward:** explains quality rules and reviews quarantined rows.
  - **Consumer:** uses only approved snapshots.

  In a real deployment, a change to `MASAR_QUALITY_V1` would need review by the steward and approval by the owner.

## Lineage and access

**Trips:** `trips.csv` → Bronze (Day 1, 144 receipts) → staging + Silver MERGE on `trip_id` (Day 2, 75 trips) → approved correction (Day 3, SAR 1,880.60) → isolated 82-row candidate → GX + policy → 7 rows quarantined / revalidated 75-row snapshot approved (Day 4) → Gold, BI and AI (Day 5).

**GPS events:** `gps.ndjson` → Kafka topic `masar-day04-a55f2f3c…` (2 partitions, producer offsets reconciled with consumer offsets) → Bronze stream table, one row per delivery, 219 receipts, checkpoint `checkpoints/day04/gps_a55f2f3c…` → Silver events, one row per `event_id` (217).

| Layer | Holds | Intended access |
|---|---|---|
| Bronze (trips + GPS stream) | Raw receipts, source hashes, all identifiers, coordinates | Engineers/operator only |
| Silver (trips, events) | Cleaned, one row per business key, still with trip/driver IDs | Engineers and analysts |
| Quarantine (`mini_lakehouse/quarantine/day04/53e6a695…`) | Rejected rows plus reason codes | Data steward only |
| Approved snapshot (`silver/validated_day04/53e6a695…`) | The 75 trips that passed GX | Source for Day 5 |
| Gold / BI (Day 5) | Aggregates (city, day, zone) | BI consumers. Raw trip/driver IDs and GPS points should stay out of BI outputs. |

**Implemented in this lab:** loopback-only broker (`127.0.0.1`), fixed synthetic inputs, separate run paths per attempt, validation checks, quarantine with reasons, and preserved reports.
**Proposals only, not implemented:** user authentication, TLS, multi-user permissions and row-level access policies. The access column above describes design intent, and a folder name doesn't enforce it.

## Quality and retention

- **Quality evidence:** [quality summary](results/day04/day01_bronze_qo_8n_b1/reports/day04_quality_latest.json) and [quarantine policy with reason codes](results/day04/day01_bronze_qo_8n_b1/reports/day04_quality/53e6a69531564a74b3309fd9b439a6be/mixed_policy.json). 7 of 82 candidate rows were quarantined, the failed candidate was not promoted, and the revalidated 75-row snapshot passed GX.
- **Retention:** daily handoff ZIPs (in Drive, `MyDrive/Masar_Project`) and the Delta history are kept until the project has been assessed, so work can be recovered and reviewed. The broker's 168-hour log setting and Delta's 168-hour VACUUM threshold are exercise settings, not an organisational or legal retention period, and they are separate mechanisms. Checkpoints and failed candidates are not deleted to hide failures.
- **Erasure procedure (training):** to erase a trip, delete it from Bronze, Silver, quarantine and the approved snapshot, then VACUUM past the retention window. **Limit:** the record survives in older Delta versions until vacuumed, and in every earlier handoff ZIP until those are deleted too, so erasure is incomplete while those copies exist.
- Before using this design with real data, the organisation's privacy, access and retention rules and the SDAIA references (S10–S12 in `day04/SOURCES.md`) apply. **This is not legal advice or a compliance certificate.**
