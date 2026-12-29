<picture>
  <source media="(max-width: 640px)" srcset="assets/hero-phone-v4.svg">
  <img src="assets/hero-v4.svg" width="100%" alt="V Saatwik, computer science undergraduate at PES University and research associate. I build backend, data and machine learning systems. CGPA 9.94, 267 LeetCode problems, 470+ GitHub contributions, 4 semesters of MRD scholarship. A laptop runs the fraud monitoring and drug interaction pipelines.">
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
<a href="https://github.com/Saatwik-V/Distributed-Fraud-Monitoring-System"><img src="assets/tile-fraud.svg" width="404" alt="Fraud Monitor: three detectors score payments within seconds, 86% of synthetic fraud flagged, live demo"></a>
<a href="https://github.com/Saatwik-V/drug-interaction-risk-discovery"><img src="assets/tile-drug.svg" width="404" alt="Drug Interactions: multi-hop drug interaction discovery, live demo on 343 drugs and 20,217 interactions"></a>
<a href="https://github.com/Saatwik-V/hullbox"><img src="assets/tile-hullbox.svg" width="404" alt="Hullbox: a Linux container runtime in C, 184 integration checks passing on a GitHub runner"></a>
<a href="https://github.com/Saatwik-V/gigkavach-parametric-insurance"><img src="assets/tile-gigkavach.svg" width="404" alt="GigKavach: income protection for gig workers, per pin code disruption index"></a>
<a href="https://github.com/Saatwik-V/PathSnap-MapMatching"><img src="assets/tile-pathsnap.svg" width="404" alt="PathSnap: noisy GPS in, the road route out, 88.9% point accuracy"></a>
<a href="https://github.com/Saatwik-V/reliable-group-notification"><img src="assets/tile-udp.svg" width="404" alt="UDP Alerts: reliable group notifications, 99.95% delivered at 30% simulated packet loss"></a>
</p>

<p align="center">
<a href="https://github.com/Saatwik-V/minigit-c"><img src="assets/tile-minigit.svg" width="808" alt="minigit: a Git-compatible version control system in C, 73,933 checks per run, compared with real Git"></a>
</p>

**Want the engineering details?** Open a file.

<details>
<summary><code>cat fraud-monitor.md</code>&nbsp; three detectors score payments within seconds, failure-tested, with a live demo</summary>
<br>

Kafka feeds Spark Structured Streaming, which scores each payment with fixed rules, a per-account behaviour model and an account graph, and writes the verdict and a plain-English reason to Iceberg tables on HDFS. Team project of three.

- **Live demo:** [dist-fraudwatch.vercel.app](https://dist-fraudwatch.vercel.app), the website Sumukh built: a lens to find fraud in a flood of payments, a control room, a ring of mule accounts and a "break it" test. When the live system is not running it replays a recorded run and says so
- **My part:** Kafka ingestion (an `acks=all` producer that never reorders events, late-data modes, topic verifier). The streaming engine and the experiments were shared with Shashank
- On two days of payments the models never saw (86,532 payments, 793 of them fraud), all three detectors together flag 86% of the fraud, against 26% for the fixed rules alone
- Seven failure tests on the same 5,000 payments (a killed Spark worker, driver, master, Kafka broker and HDFS data node, a stopped NameNode, every payment sent twice) each left 0 stored rows different: [the evidence](https://github.com/Saatwik-V/distributed-fraud-monitoring-system/blob/main/evidence/v2_failures/README.md)
- The payments are synthetic and the fraud was designed by the team, so the scores show the system works, not how it would do at a bank
- [Watch the 95-second walkthrough](https://github.com/Saatwik-V/distributed-fraud-monitoring-system#watch-it)

<a href="https://dist-fraudwatch.vercel.app"><img src="assets/live-fraud-monitor.webp" width="100%" alt="The live Fraud Monitor landing page: a flood of 5,546 payments, 86 stopped, and a lens to find them"></a>

</details>

<details>
<summary><code>cat drug-interactions.md</code>&nbsp; indirect drug interactions, found up to 3 hops away</summary>
<br>

PostgreSQL holds patients and prescriptions, Neo4j holds the interaction edges, and a Next.js app ties them together. Academic prototype on synthetic patients.

- **Live demo:** [rxgraph-demo.vercel.app](https://rxgraph-demo.vercel.app), with four demo doctors, an interactive multi-hop graph and a guided tour. Its landing page is six hands-on screens whose chain search runs in your browser over the same 343-drug DDInter subset; swipe or use the browser's back button to move between them. On the demo patient shown below, a pairwise lookup finds 12 interactions and the graph finds 25 findings, 13 of them running through other drugs. The app runs on Vercel with PostgreSQL on Neon and Neo4j on Aura, all free tiers
- The demo serves 343 drugs and 20,217 interactions from DDInter (CC BY-NC-SA 4.0) with 36 synthetic patients; the full local pipeline preprocessed 219,040 canonical pairs across 1,968 drugs
- PL/pgSQL functions, an audit trigger, role-based access control, bcrypt and JWT sessions in HttpOnly cookies
- [Watch the landing page recording](https://github.com/Saatwik-V/drug-interaction-risk-discovery#try-it-in-the-browser) or the [68-second walkthrough](https://github.com/Saatwik-V/drug-interaction-risk-discovery#watch-the-walkthrough)

<a href="https://rxgraph-demo.vercel.app"><img src="assets/live-rxgraph-patient.webp" width="100%" alt="The live RxGraph demo: a patient page with a graph of six drugs, severity filters and a list of 25 findings"></a>

<a href="https://rxgraph-demo.vercel.app"><img src="assets/live-rxgraph-site.webp" width="100%" alt="The RxGraph landing page, section two: pick two of the patient's medicines and follow the chain through other drugs, with the graph on the left and the two chains found on the right"></a>

</details>

<details>
<summary><code>cat hullbox.md</code>&nbsp; a Linux container runtime in C, tested on Ubuntu's own kernel</summary>
<br>

Starts a program in its own user, mount, PID, network, UTS and IPC namespaces, on an overlayfs root, behind a seccomp allow-list and cgroup v2 limits. No daemon. Personal project, about 4,900 lines of C and no dependencies.

- Container root is an unprivileged user on the host; published ports go through a bridge and an nftables map
- 109 unit tests, 184 integration checks on a GitHub Actions runner, 37 more inside an Ubuntu 24.04 VM, and seeded fuzzers for the parsers and the importer
- Containers are isolated from each other and from host services by default (`--link` opens a pair), and the program runs under an AppArmor profile where the kernel has one
- Its tests found 8 real bugs and the fuzzers 2 more, written up with fixes. One example: the kernel clears the parent-death signal when a process changes user, so a crashed monitor left the container running
- A CI job runs a scripted session of the real thing on the GitHub runner and records it; that recording is below
- **Browser lab:** [hullbox-lab.vercel.app](https://hullbox-lab.vercel.app). A container cannot run inside a web page, so the lab replays runs that CI recorded with the real binary on a GitHub runner: click the five walls of a container, turn the seccomp filter and AppArmor off over 15 escape attempts (4 real runs each) and watch which ones start to work, move the memory, process and CPU limits, and type commands in a terminal that replays 96 recorded ones and does not guess the rest. Some answers are not comforting, and it shows them
- Not production-grade: it runs as root on the host, the AppArmor profile is small, there is no image registry, and it has not been run on bare metal

<a href="https://hullbox-lab.vercel.app"><img src="assets/live-hullbox-lab.webp" width="100%" alt="The Hullbox browser lab: 15 escape attempts, two switches for the system-call filter and AppArmor, 12 of 15 stopped with the filter off"></a>

<img src="https://raw.githubusercontent.com/Saatwik-V/hullbox/demo-media/hullbox-demo.gif" width="100%" alt="Terminal recording made by CI: Hullbox starts containers, shows root mapped to host uid 100000, a published port, containers isolated until linked, a blocked mount and an out-of-memory kill">

</details>

<details>
<summary><code>cat minigit.md</code>&nbsp; a Git-compatible version control system in C, checked against real Git</summary>
<br>

Started as an operating-systems course lab and rebuilt into a small Git in C with no dependencies. Objects are stored by SHA-256 in Git's own byte format. Course skeleton credited in the repo.

- Commands: add, commit, status, diff (Myers), branch, checkout, tag, merge with conflict markers, fsck and a mark-and-sweep gc
- Object ids match real Git in SHA-256 mode on random inputs, and one test run makes 73,933 checks
- Clean under AddressSanitizer and UBSan, and a mutation check plants 16 bugs that all get caught
- Not a full Git: local only, no packfiles, no rename detection
- **Browser demo:** [minigit-demo.vercel.app](https://minigit-demo.vercel.app) runs the same C code compiled to WebAssembly. Type any text and the real code gives it a SHA-256 name (the same name real Git gives it in SHA-256 mode, checked against Git in the tests), then an eight-step tour that makes commits, merges and resolves a conflict while the history graph draws itself. The terminal is a small shell over the real program: pipes, redirects, `$(...)`, history with `!!`, `grep`, `diff`, and `git` as an alias for minigit, with a clear error for anything it does not know. Swipe or use the browser's back button to move between sections Nothing is uploaded; it has no file permission bits or symlinks, which WebAssembly lacks

<a href="https://minigit-demo.vercel.app"><img src="assets/live-minigit-demo.webp" width="100%" alt="The minigit browser demo: change hello to hellp and 59 of the 64 characters of the file's name change"></a>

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
- **Live demo:** [pathsnap-replay.vercel.app](https://pathsnap-replay.vercel.app), a replay of the saved results on all 10 held-out trips: the front page is six screens, one at a time, on one real stretch of a trip (any of the ten can be picked: point at a dot, step through the classifier's wrong picks, flip between classifier, HMM and repair), then a map, a compare page and a method page
- [Watch the front-page recording](https://github.com/Saatwik-V/PathSnap-MapMatching#the-front-page-section-by-section) or the [63-second walkthrough](https://github.com/Saatwik-V/PathSnap-MapMatching#watch-the-walkthrough)
- Route continuity (99.0%) only shows the route is connected, not that it is right; about 40% of the remaining wrong points are the opposite-direction twin of the right road

<a href="https://pathsnap-replay.vercel.app"><img src="assets/live-pathsnap-stages.webp" width="100%" alt="The live PathSnap front page, section three: the classifier's wrong picks on a real stretch of trip 76, with a ringed wrong pick and a switch between classifier, HMM and repair"></a>

<a href="https://pathsnap-replay.vercel.app"><img src="assets/live-pathsnap-replay.webp" width="100%" alt="The live PathSnap replay: a real trip on a map with noisy GPS points, the true route and the matched route"></a>

</details>

<details>
<summary><code>cat udp-alerts.md</code>&nbsp; prioritised alerts over UDP that retry until they are acknowledged</summary>
<br>

The server sends prioritised ALERTs, clients reply with ACKs, and unacknowledged messages are retransmitted after a timeout. Python standard library only. Course team project, later reworked.

- **My part:** reliability layer, priority queue, queue-full handling, selective messaging and performance scripts; later rebuilt the reliability layer with versioned CRC-checked packets, adaptive retransmission timeouts and duplicate suppression
- **Live demo:** [udp-alerts-demo.vercel.app](https://udp-alerts-demo.vercel.app): the project's own Python runs in your browser over a simulated network. Drag the packet loss, open any packet to see its real bytes, turn off duplicate suppression and watch alerts show twice, or read and run the loaded source from a Python prompt in the page
- In a seeded simulation with 30% packet loss, 99.95% of alerts were delivered, against 70.9% for plain UDP (simulated, not a real network)
- On a GitHub runner, with the Linux kernel really dropping packets (`tc netem`, 600 alerts per row): at 30% loss UDP Alerts delivered 600 of 600 and plain UDP 418; at 50% loss 596 and 272. [The CI run](https://github.com/Saatwik-V/reliable-group-notification/actions/runs/52326037004); one run on loopback, not a multi-host network
- [Watch the 57-second demo recording](https://github.com/Saatwik-V/reliable-group-notification#try-it-in-your-browser)
- 301 automated tests, run in CI on Python 3.10 to 3.13

<a href="https://udp-alerts-demo.vercel.app"><img src="assets/live-udp-demo.webp" width="100%" alt="The live UDP Alerts demo at 50% packet loss: plain UDP shows 18 of 32 alerts, UDP Alerts shows 32 of 32"></a>

</details>

## `~ $ cat stack.txt`

<picture>
  <source media="(max-width: 640px)" srcset="assets/toolbox-phone.svg">
  <img src="assets/toolbox.svg" width="100%" alt="Languages: Python, TypeScript, JavaScript, C++, C, SQL. Backend and web: FastAPI, Node.js, Next.js, React, REST APIs, JWT, PostgreSQL, Neo4j. Data and ML: Kafka, PySpark, Iceberg, HDFS, scikit-learn, XGBoost, TensorFlow, HuggingFace. Engineering: Git, GitHub Actions, Docker, Linux, GoogleTest, Vitest, Claude Code.">
</picture>

## `~ $ open portfolio`

<a href="https://v-saatwik.vercel.app/#contact"><picture>
  <source media="(max-width: 640px)" srcset="assets/signoff-phone-v2.svg">
  <img src="assets/signoff-v2.svg" width="100%" alt="Got a hard problem? Send it over. Open the portfolio.">
</picture></a>
