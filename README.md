<picture>
  <source media="(max-width: 640px)" srcset="assets/hero-phone-v3.svg">
  <img src="assets/hero-v3.svg" width="100%" alt="V Saatwik, computer science undergraduate at PES University and research associate. I build backend, data and machine learning systems. CGPA 9.94, 267 LeetCode problems, 470+ GitHub contributions, 4 semesters of MRD scholarship. A laptop runs the fraud monitoring and drug interaction pipelines.">
</picture>

<p align="center">
<br>
<a href="https://v-saatwik.vercel.app/"><img src="assets/btn-portfolio.svg" height="44" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/saatwik-v-75a4b0326/"><img src="assets/btn-linkedin.svg" height="44" alt="LinkedIn"></a>
<a href="https://leetcode.com/u/Saatwik_V/"><img src="assets/btn-leetcode.svg" height="44" alt="LeetCode"></a>
<a href="https://github.com/Saatwik-V?tab=repositories"><img src="assets/btn-github.svg" height="44" alt="All repositories"></a>
<br><br>
</p>

## `~ $ whoami`

- **Studying** Computer Science and Engineering at PES University, Bengaluru (B.Tech, 2024 to 2028), on the Prof. MRD Scholarship.
- **Building** backends and data pipelines that can be tested, measured and trusted.
- **Researching** real-time breath-cycle detection on Android from audio and pose signals, at the CCBD-CDSAML Lab.
- **Off the keyboard:** captain of the PES University cricket team, Infini Cup and Udaan Cup champions.

## `~ $ ls projects`

Click a picture to open the project.

<p align="center">
<a href="https://github.com/Saatwik-V/Distributed-Fraud-Monitoring-System"><img src="assets/tile-fraud.svg" width="404" alt="Fraud Monitor: near real-time distributed fraud detection, 0 mismatches on the baseline run"></a>
<a href="https://github.com/Saatwik-V/drug-interaction-risk-discovery"><img src="assets/tile-drug.svg" width="404" alt="Drug Interactions: multi-hop drug interaction discovery, 219,040 pairs preprocessed"></a>
<a href="https://github.com/Saatwik-V/huffman-file-compressor"><img src="assets/tile-huffman.svg" width="404" alt="Huffman Compressor: lossless file compression with CRC-32 checks, 131 tests passing"></a>
<a href="https://github.com/Saatwik-V/gigkavach-parametric-insurance"><img src="assets/tile-gigkavach.svg" width="404" alt="GigKavach: income protection for gig workers, per pin code disruption index"></a>
<a href="https://github.com/Saatwik-V/PathSnap-MapMatching"><img src="assets/tile-pathsnap.svg" width="404" alt="PathSnap: noisy GPS in, the road route out, 88.9% point accuracy"></a>
<a href="https://github.com/Saatwik-V/reliable-group-notification"><img src="assets/tile-udp.svg" width="404" alt="UDP Alerts: reliable group notifications, 300 ACKs from 15 local clients"></a>
</p>

**Want the engineering details?** Open a file.

<details>
<summary><code>cat fraud-monitor.md</code>&nbsp; 2,000 payments scored in near real time, and checked against an answer key</summary>
<br>

Kafka feeds Spark Structured Streaming, which writes to Iceberg tables on HDFS and a Streamlit dashboard. Team project.

- **My part:** Kafka ingestion (KRaft broker, `acks=all` producer, on-time and late-data modes), topic verification and producer-side evidence
- 1,990 decisions and 129 alerts, with 0 mismatches against the expected answers
- Passed an executor failure, and a master and driver failure after a manual restart from the same checkpoint

</details>

<details>
<summary><code>cat drug-interactions.md</code>&nbsp; indirect drug interactions, found up to 3 hops away</summary>
<br>

PostgreSQL holds patients and prescriptions, Neo4j holds the interaction edges, and a Next.js app ties them together. Academic prototype on synthetic patients.

- 219,040 canonical drug pairs from two public sources; the demo uses a curated set of 10 drugs and 9 pairs
- PL/pgSQL functions, an audit trigger, role-based access control, bcrypt and JWT sessions in HttpOnly cookies

</details>

<details>
<summary><code>cat huffman-compressor.md</code>&nbsp; a Huffman file compressor with 131 tests</summary>
<br>

File to frequency table to Huffman tree to bit stream, saved as a `.jack` archive with a CRC-32 check. C++17, team of 4.

- **My part:** led the Scrum team (48 story points in Sprint 1); architecture, compression pipeline and the interactive menu
- Unit, integration, system and fuzz tests, with sanitizer builds in CI and warnings treated as errors

</details>

<details>
<summary><code>cat gigkavach.md</code>&nbsp; income cover for delivery workers when local disruption hits</summary>
<br>

Weather and disruption signals become a pin-code disruption index, then eligibility and fraud checks, then a payout. Hackathon team project; payouts run in test mode.

- **My part:** ML and fraud detection, plus frontend, integration and WhatsApp bot work
- Isolation Forest for GPS-spoofing detection, XGBoost for payouts

</details>

<details>
<summary><code>cat pathsnap.md</code>&nbsp; from noisy GPS points to the road route driven</summary>
<br>

KD-tree candidates, a classifier, then an HMM with Viterbi decoding and connectivity repair. Team project.

- **My part:** ML architecture, model comparison and tuning, the HMM and Viterbi decoder
- On 10 held-out trips the full pipeline reached 88.9% point accuracy, against 86.3% for the classifier alone
- Route continuity (99.0%) only shows the route is connected, not that it is right; the main error is the wrong direction of a street

</details>

<details>
<summary><code>cat udp-alerts.md</code>&nbsp; prioritised alerts over UDP that retry until they are acknowledged</summary>
<br>

The server sends prioritised ALERTs, clients reply with ACKs, and unacknowledged messages are retransmitted after a timeout. Python sockets and threads, team project.

- **My part:** reliability layer, priority queue, queue-full handling, selective messaging and performance scripts
- A recorded localhost run with 15 clients and 20 messages logged 300 acknowledgements

</details>

## `~ $ cat stack.txt`

<picture>
  <source media="(max-width: 640px)" srcset="assets/toolbox-phone.svg">
  <img src="assets/toolbox.svg" width="100%" alt="Languages: Python, TypeScript, JavaScript, C++, C, SQL. Backend and web: FastAPI, Node.js, Next.js, React, REST APIs, JWT, PostgreSQL, Neo4j. Data and ML: Kafka, PySpark, Iceberg, HDFS, scikit-learn, XGBoost, TensorFlow, HuggingFace. Engineering: Git, GitHub Actions, Docker, Linux, GoogleTest, Vitest, Claude Code.">
</picture>

## `~ $ open portfolio`

<a href="https://v-saatwik.vercel.app/#contact"><picture>
  <source media="(max-width: 640px)" srcset="assets/signoff-phone.svg">
  <img src="assets/signoff.svg" width="100%" alt="Looking for a Summer 2027 software engineering internship? Open the portfolio.">
</picture></a>
