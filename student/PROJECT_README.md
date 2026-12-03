# Masar Mini-Lakehouse: our project

**Team:** Abdulaziz Alfuraih (AFUR) · Abdulmajeed Alnashwan (a-Nash1)

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

Masar is a fictional transport company whose data arrives messily. The same trip file is delivered twice, three trips turn up late, one fare is later corrected from SAR 18 to SAR 23, GPS messages are re-sent, and a candidate batch contains seven broken rows. A report that just counts whatever arrived gets the wrong answer. Our Bronze layer held **144** trip receipts for only **72** real trips, so a naive count would double the business. Two reports run at different times would also disagree with each other.

Our pipeline turns all of that into **one trusted version of the truth** and serves it in three forms that agree with each other: Gold summaries (zone-hourly demand and driver-daily), a BI star schema (`fact_trips` plus zone, driver and date dimensions), and AI feature and label tables built at a fixed decision cutoff. Every output reconciles to **75 trips, SAR 1,880.60 and 217 distinct GPS events**.

## Architecture

```mermaid
flowchart LR
    subgraph Sources
      CSV[trips / drivers CSV]
      GPS[gps NDJSON]
    end
    CSV --> BR[Bronze · Delta<br/>every delivery kept<br/>144 receipts]
    GPS --> KF[(Kafka topic)] -->|Structured Streaming<br/>one checkpoint| BRS[Bronze GPS stream<br/>219 receipts]
    BR --> ST[Staging<br/>typed + cleaned]
    ST -->|MERGE on trip_id<br/>revision-aware| SV[Silver trips · 75]
    ST -. same logic as tested SQL .-> DBT[dbt models + tests]
    BRS -->|dedupe on event_id| SVE[Silver events · 217]
    SV --> CAND[Candidate] --> GX{Great Expectations<br/>+ MASAR_QUALITY_V1}
    GX -->|7 bad rows| Q[Quarantine + reasons]
    GX -->|75 approved| APP[Approved snapshot]
    APP --> REL[[Serving release<br/>8 Delta products]]
    SVE --> REL
    REL --> BI[BI star schema]
    REL --> AI[AI features + NULL labels]
```

| Tool | What it does in our project |
|---|---|
| **Spark (PySpark 3.5.8)** | Runs every ingest, transformation, stream and check |
| **Delta Lake 3.3.3** | Stores each layer with version history: MERGE corrections, CHECK constraints, schema enforcement, time travel, RESTORE |
| **dbt (core 1.9.8, spark 1.9.1)** | Rebuilds the Silver logic as tested SQL models; got the same 72 → 75 rows as Spark |
| **Kafka 4.0.2** | Carries GPS events, with redelivery and late arrival, into Bronze through a checkpointed stream |
| **Great Expectations 1.7.0** | Gates the candidate batch; failing rows go to quarantine with reason codes |

**Where it runs:** Google Colab, CPU runtime 2026.07. **Recovery copy:** each day's `dayNN_handoff.zip` in our Google Drive (`MyDrive/Masar_Project`). This repository holds the executed notebooks, our notes and the small evidence reports, not the full Delta tables.

## How to run

**Notebooks:** [Day 1](../day01/STUDENT.ipynb) · [Day 2](../day02/STUDENT.ipynb) · [Day 3](../day03/STUDENT.ipynb) · [Day 4](../day04/STUDENT.ipynb) · [Day 5](../day05/STUDENT.ipynb)

**Code version:** course repository at commit `e5d3d6977e9ae159b2df23e6d41625fd1029131f`.
**Environment:** Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8, dbt-spark 1.9.1, Great Expectations 1.7.0, kafka-python 2.2.15, pandas 2.2.3. See [runtime_preflight.json](results/day01/runtime_preflight.json).

**Steps:**
1. Open the day's notebook in Colab and choose **Runtime → Change runtime type → CPU, runtime version 2026.07**. The default "Latest" runtime fails the course's Python 3.12 check.
2. Run the setup cell. It installs and checks the pinned versions.
3. Run the Drive cell and approve "Connect to Google Drive" promptly, because it times out if left waiting. From Day 2 on, it finds the previous `dayNN_handoff.zip` in `MyDrive/Masar_Project` and restores it into a separate workspace without overwriting older work.
4. Run the lab cells in order, write the reflection, then run the save cell.

The Colab free tier allows only a few active runtimes. Close the previous day's runtime, which is safe once it's saved, before opening the next day.

## Our observed results

| Stage | What we observed | Evidence |
|---|---|---|
| Bronze (Day 1) | 144 trip receipts for 72 unique trips (2 identical deliveries); 6 drivers, 216 GPS events; 7 of 7 checks; Delta v0 still reads 72 rows | [bronze.json](results/day01/day01_bronze_qo_8n_b1/reports/bronze.json) · [Lab 01](day01/LAB01_NOTES.md) · [Lab 02](day01/LAB02_NOTES.md) |
| Silver and dbt (Day 2) | 75 trips, SAR 1,875.60 after 3 late trips; replays and redelivery didn't change the business digest; dbt `PASSED_DBT_NATIVE`, rows 72 / 72 / 75 / 75 | [day02_silver.json](results/day02/day01_bronze_qo_8n_b1/reports/day02_silver.json) · [dbt_attempt.json](results/day02/dbt_validation_me97h_st/reports/dbt_attempt.json) · [Lab 03](day02/LAB03_NOTES.md) |
| Delta correction (Day 3) | `SYN_T0001` SAR 18 → 23 once, total SAR 1,880.60; replay and stale revision were no-ops; −5 fare blocked by CHECK; DELETE undone by RESTORE on a copy | [day03_transactions.json](results/day03/day01_bronze_qo_8n_b1/reports/day03_transactions.json) · [Lab 04](day03/LAB04_NOTES.md) |
| Streaming and quality (Day 4) | Kafka receipts 216 / 216 / 218 / 219, unique events 216 / 216 / 216 / 217; 82-row candidate failed GX, 7 rows quarantined, 75-row snapshot approved | [stream](results/day04/day01_bronze_qo_8n_b1/reports/day04_stream_latest.json) · [quality](results/day04/day01_bronze_qo_8n_b1/reports/day04_quality_latest.json) · [Lab 05](day04/LAB05_NOTES.md) · [Lab 06](day04/LAB06_NOTES.md) |
| AI/BI and final release (Day 5) | 8 products; BI 75 trips, SAR 1,880.60 (25 per zone); 3 AI feature rows (`completed_trips_24h` = 8 each); 3 labels NULL/unobserved; injected failure left the previous release live; rebuild content-equal | [serving](results/day05/day01_bronze_qo_8n_b1/reports/day05_serving_latest.json) · [recovery](results/day05/day01_bronze_qo_8n_b1/reports/day05_recovery.json) · [Lab 07](day05/LAB07_NOTES.md) · [Lab 08](day05/LAB08_NOTES.md) |

Shared notes: [architecture decisions](DECISIONS.md) · [benchmarks](BENCHMARKS.md) · [governance](GOVERNANCE.md)

## Five daily reflections

1. [Day 1](day01/REFLECTION.md): why 144 receipts are still only 72 trips
2. [Day 2](day02/REFLECTION.md): why redelivering the late file keeps Silver at 75
3. [Day 3](day03/REFLECTION.md): why a replayed correction stays SAR 23, not 28
4. [Day 4](day04/REFLECTION.md): what has to happen before 75 of 82 rows can be approved
5. [Day 5](day05/REFLECTION.md): why 75 fact rows and 3 feature rows don't mean lost trips

## Governance and limitations

All data is the course's **synthetic** `MASAR_SMALL_V1` fixture, with IDs like `SYN_T0001` and `SYN_D001`. No real people, trips or locations are involved, which is why this repository can be public. Purpose, roles, lineage, intended access per layer, retention and the erasure procedure are in [GOVERNANCE.md](GOVERNANCE.md). The architecture choice and its trade-offs are in [DECISIONS.md](DECISIONS.md).

**Controls we actually executed:** keeping every Bronze receipt, Silver de-duplication on business keys, the revision-aware MERGE, Delta CHECK constraints and schema enforcement, the GX gate with quarantine and reason codes, the Kafka checkpoint and restart, the release-pointer publish and recovery, and the 16 serving checks.
**Design decisions only (not enforced in code):** role-based access per layer, authentication or TLS on the broker, and the retention periods.

**Limitations:** a tiny dataset, one writer, one local Kafka broker and one Spark session, so we make no claims about production scale, concurrency, failover or speed. The AI tables are features and **unobserved** labels only. No model was trained, no accuracy is claimed and no future target was observed. Power BI was not connected.

## Final version

- **Repository:** https://github.com/A-edu/masar-ai-data-engineering-ksu
- **Branch:** `main`
- **Commit SHA:** the final commit on `main` at submission (copied from the repository's commit history and sent through the instructor's private channel).
