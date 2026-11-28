<p align="center">
  <img src="assets/orbit.svg" width="100%" alt="V Saatwik at the centre, technologies in orbit and repositories passing as comets">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/saatwik-v-75a4b0326/">LinkedIn</a> ·
  <a href="https://leetcode.com/u/Saatwik_V/">LeetCode</a> ·
  <a href="https://github.com/Saatwik-V?tab=repositories">All repositories</a>
</p>

## `~ $ whoami`

```text
V Saatwik
B.Tech Computer Science & Engineering, PES University, Bengaluru (2024 - 2028)
CGPA 9.94/10 · Prof. MRD Scholarship (3 semesters)
Research Associate, CCBD-CDSAML Lab (Jul 2026 - present)
focus: full-stack and backend software engineering · data systems · ML
Captain, PES University cricket team · Infini Cup and Udaan Cup champions
```

## `~ $ ls projects --pinned`

<img src="assets/project-map.svg" width="100%" alt="Map of six pinned projects">

| # | Project | In one line | Headline result |
|:-:|---|---|---|
| 01 | [**Fraud Monitor**](https://github.com/Saatwik-V/Distributed-Fraud-Monitoring-System) | Near real-time distributed fraud detection | **0** mismatches on baseline |
| 02 | [**Drug Interactions**](https://github.com/Saatwik-V/drug-interaction-risk-discovery) | Indirect interaction paths across a medication list | **219,040** pairs preprocessed |
| 03 | [**Jackfruit**](https://github.com/Saatwik-V/Software-Engineering-Jackfruit) | Lossless Huffman file compressor | **131** tests passing |
| 04 | [**GigKavach**](https://github.com/Saatwik-V/DEVTrails) | Parametric income protection for gig workers | Hackathon build |
| 05 | [**PathSnap**](https://github.com/Saatwik-V/PathSnap-MapMatching) | Noisy GPS to the road route driven | **88.9%** point accuracy, **99.0%** continuity |
| 06 | [**UDP Alerts**](https://github.com/Saatwik-V/reliable-group-notification) | Reliable group notifications over UDP | **300** ACKs, 15 local clients |

## `~ $ git log --projects`

<img src="assets/timeline.svg" width="100%" alt="Timeline of the pinned projects by first commit">

## `~ $ cat fraud-monitor.md`

**[Near real-time distributed fraud monitoring](https://github.com/Saatwik-V/Distributed-Fraud-Monitoring-System)** · team project

```text
Kafka → Spark Structured Streaming → Iceberg on HDFS → Streamlit dashboard
```

| Run | Result |
|---|---|
| Baseline | 1,990 decisions and 129 alerts, **0 mismatches** |
| Executor failure | Pass |
| Data under 1 minute late | 7 late rows accepted, no decision changed |
| Master and driver failure | Pass, after manual restart from the same checkpoint |
| Data later than the watermark | 7 late rows absent, as expected |

- 2,000 transactions in, scored in 10-second micro-batches by 3 sliding-window rules and 1 stateless rule
- **My part:** Kafka ingestion (KRaft broker, `acks=all` producer, on-time and late-data modes), topic verification, producer-side evidence
- `Kafka` `PySpark` `HDFS` `Apache Iceberg` `Streamlit`

## `~ $ cat drug-interactions.md`

**[Multi-hop drug interaction discovery](https://github.com/Saatwik-V/drug-interaction-risk-discovery)** · academic prototype, synthetic patients

```text
PostgreSQL (patients, prescriptions) + Neo4j (interaction edges)
  → paths up to 3 hops → review
```

- Preprocessing of two public sources produced **219,040** canonical pairs; the demo seeds a curated set of 10 drugs and 9 pairs
- Normalized relational schema, PL/pgSQL functions, an audit trigger and role-based access control
- bcrypt password hashing and JWT sessions in HttpOnly cookies
- `Next.js` `TypeScript` `PostgreSQL` `Neo4j` `Docker`

## `~ $ cat jackfruit.md`

**[Jackfruit](https://github.com/Saatwik-V/Software-Engineering-Jackfruit): Huffman file compressor** · team project

```text
file → frequency table → Huffman tree → bit stream → .jack archive + CRC-32
```

- **131** unit, integration, system and fuzz tests, with CI and sanitizer builds
- Builds with GCC and Clang, warnings treated as errors
- **My part:** led a 4-member Scrum team (48 story points in Sprint 1); architecture, compression pipeline and interactive menu
- `C++17` `CMake` `GoogleTest` `GitHub Actions`

## `~ $ cat gigkavach.md`

**[GigKavach](https://github.com/Saatwik-V/DEVTrails): parametric income protection** · team hackathon project

```text
weather and disruption signals → pin-code disruption index
  → eligibility and fraud checks → payout
```

- Built for delivery workers whose income drops during local disruptions; payouts run in test mode
- Isolation Forest for GPS-spoofing detection, with optional HuggingFace news classification
- **My part:** ML and fraud detection, plus frontend, integration and WhatsApp bot work
- `FastAPI` `React` `XGBoost` `scikit-learn`

## `~ $ cat pathsnap.md`

**[PathSnap](https://github.com/Saatwik-V/PathSnap-MapMatching): map matching and route reconstruction** · team project

```text
GPS points → KD-tree candidates → classifier → HMM + Viterbi → connectivity repair → route
```

| 10 held-out trips | Classifier only | Full pipeline |
|---|:-:|:-:|
| Pointwise accuracy | 86.3% | **88.9%** |
| Route continuity | 76.8% | **99.0%** |

- Continuity measures whether the route is connected, not whether it is correct; the main error is picking the wrong direction of a street
- **My part:** ML architecture, model comparison and tuning, HMM/Viterbi decoder
- Five model families compared with trip-grouped cross-validation, then Optuna tuning
- `Python` `scikit-learn` `Optuna` `FastAPI` `Streamlit`

## `~ $ cat udp-alerts.md`

**[Reliable group notification](https://github.com/Saatwik-V/reliable-group-notification)** · team project

```text
server ── prioritised ALERT ──▶ clients
server ◀──────── ACK ───────── clients      (retransmit on timeout)
```

- A recorded localhost run with 15 clients and 20 messages logged **300** acknowledgements and 100% delivery
- **My part:** reliability layer, priority queue, queue-full handling, selective messaging, performance scripts
- `Python` `UDP sockets` `threading`

## `~ $ cat research.md`

**Research Associate, CCBD-CDSAML Lab, PES University** · Jul 2026 - present

- Real-time breath-cycle detection on Android, using audio and pose signals with on-device inference

## `~ $ stats --languages`

<img src="assets/languages.svg" width="100%" alt="Languages by code lines added in my commits">

## `~ $ stats --activity`

<img src="assets/activity.svg" width="100%" alt="Commit activity across public repositories">

## `~ $ cat stack.txt`

| Area | Tools |
|---|---|
| Languages | Python, TypeScript, JavaScript, C++, C, SQL, HTML/CSS |
| Web and backend | React, Next.js, Node.js, FastAPI, REST APIs, HTTP, JWT, PostgreSQL, Neo4j |
| Engineering | Data structures and algorithms, OOP, GoogleTest, Vitest/Jest, GitHub Actions, Git, Docker, Linux, Claude Code |
| Data and ML | Kafka, PySpark Structured Streaming, Iceberg, HDFS, TensorFlow, scikit-learn, XGBoost, HuggingFace |

## `~ $ ls repos --rest`

| Repository | What it is |
|---|---|
| [CREDIT_CARD_FRAUD_DETECTION](https://github.com/Saatwik-V/CREDIT_CARD_FRAUD_DETECTION) | Fraud detection through linear algebra: rank analysis, QR decomposition, eigenanalysis |
| [SDN_MININET_CS509](https://github.com/Saatwik-V/SDN_MININET_CS509) | Topology change detection with Mininet and the POX controller |
| [PES1UG24CS509-PES-VCS](https://github.com/Saatwik-V/PES1UG24CS509-PES-VCS) | A small version control system in C (coursework) |
| [SE-Labs-PES1UG24CS509](https://github.com/Saatwik-V/SE-Labs-PES1UG24CS509) | Software engineering lab work |
| [LEETCODE-DSA](https://github.com/Saatwik-V/LEETCODE-DSA) | LeetCode solutions in C and C++ |
| [21_checkers](https://github.com/Saatwik-V/21_checkers) | Terminal checkers game (course fork) |
| [static-web-demo](https://github.com/Saatwik-V/static-web-demo) | Static web lab submission (course fork) |
| [OS-U3-BANANA](https://github.com/Saatwik-V/OS-U3-BANANA) | Memory management lab (course fork) |
| [OS-Jackfruit](https://github.com/Saatwik-V/OS-Jackfruit) | Container runtime assignment (course fork) |
