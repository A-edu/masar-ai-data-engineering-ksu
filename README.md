# 🚕 Masar Mini-Lakehouse

**From messy transport feeds to one trusted source of truth, built in five days.**

An end-to-end data-engineering project. It keeps every raw delivery, removes duplicates, applies late data and approved corrections safely, streams GPS events through Kafka, blocks bad data with a quality gate, and serves reconciled BI and AI-ready outputs.

👥 **Team:** Abdulaziz Alfuraih (AFUR) · Abdulmajeed Alnashwan (a-Nash1)<br/>
🎓 **Project type:** Team course project, Modern Data Engineering for AI Systems (SDA-DSC-214)

![Trips](https://img.shields.io/badge/trusted%20trips-75-257de0?style=for-the-badge)
![Fare](https://img.shields.io/badge/total%20fare-SAR%201%2C880.60-257de0?style=for-the-badge)
![GPS](https://img.shields.io/badge/GPS%20events-217-257de0?style=for-the-badge)
![Checks](https://img.shields.io/badge/lab%20checks-all%20passed-0aac23?style=for-the-badge)

![PySpark](https://img.shields.io/badge/PySpark-3.5.8-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-3.3.3-00ADD4?logo=delta&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-1.9.8-FF694B?logo=dbt&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-4.0.2-231F20?logo=apachekafka&logoColor=white)
![Great Expectations](https://img.shields.io/badge/Great%20Expectations-1.7.0-FF6310)
![Colab](https://img.shields.io/badge/Run%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

> [!TIP]
> **New here? Start with the [📄 full project write-up](student/PROJECT_README.md).** To see the work itself, open any day below in Colab. The notebooks already contain our executed outputs.

---

## 📑 Contents

- [The problem in one picture](#problem)
- [How the pipeline works](#pipeline)
- [The five-day journey](#journey)
- [Key results](#results)
- [Where to find things](#structure)
- [Quick start](#quick-start)
- [Limitations](#limitations)
- [Attribution](#attribution)

---

<a name="problem"></a>

## 🧩 The problem in one picture

Masar is a fictional transport company operating in Riyadh, Jeddah and Dammam. Its data behaves like real data does. The same trip file arrives **twice**, three trips arrive **late**, one fare is **corrected** afterwards, GPS messages are **re-sent**, and a batch arrives with **seven broken rows**.

If you simply count what arrived, you get the wrong business:

![What arrived vs what is real](docs/images/01_received_vs_trusted.png)

> [!IMPORTANT]
> Bronze received **150 trip rows**, but only **75 trips** really happened. Our pipeline keeps every delivery for audit, but publishes exactly **one trusted row per trip and per GPS event**.

---

<a name="pipeline"></a>

## ⚙️ How the pipeline works

```mermaid
flowchart LR
    A["📥 Raw files<br/>trips · drivers · GPS"] --> B["🥉 Bronze<br/>keep every delivery"]
    K["📡 Kafka stream<br/>GPS events"] --> B
    B --> C["🥈 Silver<br/>one row per trip / event<br/>late data + corrections"]
    C --> D{"🛡️ Quality gate<br/>Great Expectations"}
    D -- "❌ bad rows" --> Q["🚧 Quarantine<br/>with reasons"]
    D -- "✅ approved" --> E["🥇 Gold release<br/>8 products"]
    E --> F["📊 BI star schema"]
    E --> G["🤖 AI features"]
```

| Layer | Plain-English job | Tool |
|---|---|---|
| 🥉 **Bronze** | Store everything exactly as it arrived, so nothing is ever lost | Spark + Delta Lake |
| 🥈 **Silver** | Keep one clean, typed, up-to-date row per real trip or event | Spark MERGE, dbt |
| 🛡️ **Quality gate** | Refuse a batch with any bad row, and park the bad rows with a reason | Great Expectations |
| 🥇 **Gold / BI / AI** | Publish ready-to-use tables that all agree on the same totals | Spark + Delta, release pointer |
| 📡 **Streaming** | Bring GPS events in continuously, and resume safely after a restart | Kafka + Structured Streaming |

---

<a name="journey"></a>

## 🗓️ The five-day journey

```mermaid
flowchart LR
    D1["Day 1<br/>🥉 Bronze<br/>144 receipts → 72 trips"] --> D2["Day 2<br/>🥈 Silver + dbt<br/>75 trips"]
    D2 --> D3["Day 3<br/>✏️ Correction<br/>SAR 18 → 23"]
    D3 --> D4["Day 4<br/>📡 Kafka + 🛡️ Quality<br/>7 rows quarantined"]
    D4 --> D5["Day 5<br/>🥇 BI + AI release<br/>SAR 1,880.60"]
```

| Day | What we built | Executed notebook | Our notes |
|---|---|---|---|
| 1 | Raw data kept safely in Bronze, plus a cost comparison | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/A-edu/masar-ai-data-engineering-ksu/blob/main/day01/STUDENT.ipynb) | [Lab 01](student/day01/LAB01_NOTES.md) · [Lab 02](student/day01/LAB02_NOTES.md) · [Reflection](student/day01/REFLECTION.md) |
| 2 | Trusted Silver trips; the same logic rebuilt in dbt | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/A-edu/masar-ai-data-engineering-ksu/blob/main/day02/STUDENT.ipynb) | [Lab 03](student/day02/LAB03_NOTES.md) · [Reflection](student/day02/REFLECTION.md) |
| 3 | A fare correction applied exactly once; safe undo | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/A-edu/masar-ai-data-engineering-ksu/blob/main/day03/STUDENT.ipynb) | [Lab 04](student/day03/LAB04_NOTES.md) · [Reflection](student/day03/REFLECTION.md) |
| 4 | Kafka GPS stream; quality gate and quarantine | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/A-edu/masar-ai-data-engineering-ksu/blob/main/day04/STUDENT.ipynb) | [Lab 05](student/day04/LAB05_NOTES.md) · [Lab 06](student/day04/LAB06_NOTES.md) · [Reflection](student/day04/REFLECTION.md) |
| 5 | 8 published Gold, BI and AI tables; crash recovery | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/A-edu/masar-ai-data-engineering-ksu/blob/main/day05/STUDENT.ipynb) | [Lab 07](student/day05/LAB07_NOTES.md) · [Lab 08](student/day05/LAB08_NOTES.md) · [Reflection](student/day05/REFLECTION.md) |

---

<a name="results"></a>

## 📈 Key results

### 1. Repeated deliveries never inflate the numbers

| Step | Trips | Total fare |
|---|---:|---:|
| Original trips (delivered twice, counted once) | 72 | SAR 1,794.60 |
| ➕ 3 late trips | 75 | SAR 1,875.60 |
| ✏️ Approved correction (`SYN_T0001`: 18 → 23) | 75 | **SAR 1,880.60** |
| 🔁 Same correction delivered again | 75 | SAR 1,880.60 *(unchanged ✅)* |

> [!NOTE]
> A correction says "the fare **is** 23", not "add 5". Replaying it changes nothing, which is exactly what a trustworthy pipeline should do.

### 2. Streaming: deliveries grow, real events don't

![Kafka phases](docs/images/02_streaming_phases.png)

### 3. The quality gate stops bad data at the door

![Quality gate](docs/images/03_quality_gate.png)

### 4. The final release agrees everywhere

![Fare by city](docs/images/04_fare_by_city.png)

- **8 published tables:** 2 Gold summaries, a BI star schema (1 fact table and 3 dimensions), and 2 AI tables.
- 🤖 **AI features** use only data available at the decision time (`completed_trips_24h` = 8 trips per city).
- ❓ **Future outcomes are left blank (NULL)**, not zero, because they hadn't happened yet.
- 💥 **Crash test:** we forced a failure halfway through publishing. Users kept seeing the last good release, and the rebuild was identical.

<details>
<summary><b>🔍 More detail: all checks, per-phase numbers and benchmarks</b></summary>

<br/>

| Day | Checks passed | Highlights |
|---|---:|---|
| 1 | 7 / 7 Bronze checks | Delta version 0 still reads the original 72 rows |
| 2 | 5 / 5 staging, 5 / 5 Silver, dbt `PASSED_DBT_NATIVE` | dbt rows 72 / 72 / 75 / 75, 0 warnings |
| 3 | 6 / 6 transactions, 7 / 7 maintenance | negative fare blocked; DELETE undone with RESTORE |
| 4 | 13 / 13 streaming, 9 / 9 quality | receipts 216 → 219, events 216 → 217 |
| 5 | 4 / 4 recovery, 16 / 16 serving | totals reconcile across Gold, BI and AI |

**Speed check (Day 1):** CSV and Delta gave identical answers. On this tiny table CSV was faster, so we chose Delta for its history and safety, not for speed.

![Benchmark](docs/images/05_benchmark.png)

</details>

---

<a name="structure"></a>

## 🗂️ Where to find things

```text
📦 masar-ai-data-engineering-ksu
├── 📓 day01 … day05/STUDENT.ipynb   ← our executed notebooks (with outputs)
├── 🧑‍🎓 student/
│   ├── 📄 PROJECT_README.md         ← full write-up (start here)
│   ├── 🏗️ DECISIONS.md              ← why a lakehouse, and the trade-offs
│   ├── ⏱️ BENCHMARKS.md             ← CSV vs Delta timings and cost model
│   ├── 🔐 GOVERNANCE.md             ← ownership, lineage, access, retention
│   ├── 📝 day01 … day05/            ← lab notes and daily reflections
│   └── 🧾 results/day01 … day05/    ← evidence files from our runs (JSON/CSV)
├── 🖼️ docs/images/                  ← the charts in this README
├── 🗃️ data/masar-small-v1/          ← fixed synthetic dataset
├── 🧠 src/masar/                    ← course pipeline code
└── 🧱 day02/dbt/                    ← dbt models and tests
```

---

<a name="quick-start"></a>

## 🚀 Quick start

1. Click any **Open in Colab** badge above.
2. In Colab, choose **Runtime → Change runtime type → CPU**, runtime version **2026.07**.
3. Run the setup cell (it installs and checks the exact versions).
4. Run the Drive cell and click **Connect to Google Drive** right away. From Day 2 on, it restores the previous day automatically from `MyDrive/Masar_Project`.
5. Run the lab cells top to bottom, then the save cell.

> [!WARNING]
> The default **"Latest"** Colab runtime fails the course's Python 3.12 check, so pick **2026.07**. The Colab free tier also allows only a few open runtimes, so close yesterday's runtime once it's saved.

---

<a name="limitations"></a>

## ⚖️ Interpretation and limitations

- 🧪 **Synthetic data only:** every ID starts with `SYN_`. No real people, trips or places are involved.
- 🔬 **Small on purpose:** a classroom-sized dataset, with one writer, one Kafka broker and one Spark session. We make no claims about scale, speed or failover.
- 🤖 **No model was trained:** the AI tables are inputs and unobserved future labels only, so no accuracy is claimed.
- 🔐 **Design vs enforcement:** per-layer access rules, broker security and retention periods are documented decisions, not enforced controls ([GOVERNANCE.md](student/GOVERNANCE.md)).
- 📜 The governance notes are not legal advice or a compliance certificate.

---

<a name="attribution"></a>

## 🎓 Training-program attribution

This project was completed for **Modern Data Engineering for AI Systems (SDA-DSC-214)**, King Saud University students, with course materials by **Meaad Al-Marri**, as part of **SDAIA Academy** training.

Built on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy). #SDAIAAcademy
