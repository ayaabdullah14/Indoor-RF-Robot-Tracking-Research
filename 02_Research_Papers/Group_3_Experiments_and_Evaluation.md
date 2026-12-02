# Group 3 — Experiments and Evaluation

[All groups](README.md) · [Team Workspace](../08_Team_Workspace/README.md)

Learn to evaluate a moving robot with independent ground truth, shared test conditions and measures of error, delay and recovery.

## Reading order

1. [E1 · Bluetooth tracking with obstructions](#e1)
2. [E2 · Wi-Fi localization and robot navigation](#e2)
3. [E3 · EVARILOS benchmarking platform](#e3)
4. [E4 · UTIL UWB trajectory dataset](#e4)

**Group output** — Share a short test manifest with routes, ground truth, obstructions, dropout trials, baselines and a latency measurement plan.

Save your analysis in your member workspace. The evidence below summarizes results from the cited publications.

## E1

**Bluetooth RSSI-Based Lightweight Indoor Robot Localization for Edge Devices in Obstructed Environments**

- **Source** — [DOI 10.1109/ACCESS.2025.3632470](https://doi.org/10.1109/ACCESS.2025.3632470) · [Full-text PDF](https://kumoh.scholarworks.kr/api/assets/23ce29d0-315d-43d6-a46e-4a2944bed905/download#page=1) · [Repository PDF](PDFs/E1_Ok_2025.pdf)
- **Essential reading** — Figs. 3, 9–12, Table 1 and the four-receiver appendix.
- **Project relevance and learning outcome** — Design receiver-removal and obstruction ablations and report both error and coverage when excluding measurements.
- **Reading question** — When a receiver or measurement is excluded, how can you report both position error and the fraction of time a position is available?
- **Code and data** — No downloadable author code or raw test dataset was verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Kisu Ok; Geunyoung Heo; Sunghoon Bae; Cheonghwa Lee; Sung-Hoon Ahn
- **Publication** — 2025, IEEE Access 13
- **Access** — CC BY 4.0, stated on the IEEE version of record
- **Evidence type** — Physical ground robot; sampled stationary BLE measurements
- **Research objective** — Localize a mobile manipulator using a lightweight RSS model and reject blocked receiver signals.
- **Published evidence and limitations** — Eight BLE receivers surround a 3.6 × 3.6 m testbed. Samples were gathered for 30 s at each surveyed location. Table 1 shows 7.23 cm MAE with eight receivers versus 27.57 cm with four without obstacles. Known fixed obstacles used retraining and unknown obstacles used quality-based exclusions. The grid test does not provide continuous tracking error.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## E2

**WiFi Localization and Navigation for Autonomous Indoor Mobile Robots**

- **Source** — [DOI 10.1109/ROBOT.2010.5509842](https://doi.org/10.1109/ROBOT.2010.5509842) · [Full-text PDF](https://www.cs.cmu.edu/~mmv/papers/10icra-joydeep.pdf)
- **Essential reading** — §II, Incidental Observations, §V and Figs. 7–10.
- **Project relevance and learning outcome** — Design continuous trajectories at different speeds, timestamp the observations, and define RF recovery separately from navigation recovery.
- **Reading question** — Which observations describe navigation recovery, and how would you measure RF recovery separately on a route with stops and speed changes?
- **Code and data** — [CMU record](https://publications.ri.cmu.edu/wifi-localization-and-navigation-for-autonomous-indoor-mobile-robots); an author data/code package for these runs was not verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Joydeep Biswas; Manuela Veloso
- **Publication** — 2010, 2010 IEEE International Conference on Robotics and Automation (ICRA)
- **Access** — Author-hosted full text; public redistribution permission not verified
- **Evidence type** — Physical continuous ground robot navigation and separate stationary missing-observation test
- **Research objective** — Localize and navigate a ground robot on a graph using Wi-Fi strength, odometry, and Monte Carlo localization.
- **Published evidence and limitations** — Eight indoor runs totaled over 6.5 km. Two had periodically annotated position truth. Mean localization error was 1.2 m and more than 80% of evaluated errors were under 1.8 m. Motion errors were greater; the authors discuss odometry, late RSS observations, and missing readings. Recovery from 33 navigation action failures is distinct from reacquisition after RF dropout.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## E3

**Platform for Benchmarking of RF-Based Indoor Localization Solutions**

- **Source** — [DOI 10.1109/MCOM.2015.7263356](https://doi.org/10.1109/MCOM.2015.7263356) · [Full-text PDF](https://www.tkn.tu-berlin.de/tkn-projects/evarilos/docs/vanhaute15_platform.pdf#page=1) · [Repository PDF](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P10_VanHaute_2015.pdf)
- **Essential reading** — §§3, 5–6, Table I and Fig. 4.
- **Project relevance and learning outcome** — Build a test manifest and compare accuracy, availability, latency, and energy jointly. Keep original measurement traces for replay.
- **Reading question** — What should a test manifest hold fixed for a fair comparison, and which metrics should it report alongside accuracy?
- **Code and data** — [EVARILOS publications and resources](https://www.tkn.tu-berlin.de/tkn-projects/evarilos/publications.php); live access to testbed services was not verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Tom Van Haute; Eli De Poorter; Filip Lemic; Vlado Handziski; Niklas Wirström; Thiemo Voigt; Adam Wolisz; Ingrid Moerman
- **Publication** — 2015, IEEE Communications Magazine 53(9), 126–133
- **Access** — Existing P10 copy; new redistribution permission not assumed
- **Historic identifier** — P10, same publication and original PDF.
- **Evidence type** — Implemented benchmarking platform and physical RF testbed comparisons
- **Research objective** — Make indoor localization comparisons repeatable across testbeds, settings, and functional metrics.
- **Published evidence and limitations** — Under the same TWIST hybrid setup, changing the transmit power setting from 3 to 31 changes mean position error from 4.63 m to 8.31 m and response time from 1503 ms to 460 ms. These are experiment-specific response times, not browser latency measurements.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## E4

**UTIL: An ultra-wideband time-difference-of-arrival indoor localization dataset**

- **Source** — [DOI 10.1177/02783649241230640](https://doi.org/10.1177/02783649241230640) · [Full-text PDF](https://www.dynsyslab.org/wp-content/papercite-data/pdf/zhao-ijrr24.pdf#page=1) · [Repository PDF](PDFs/E4_Zhao_2024.pdf)
- **Essential reading** — Dataset protocol, LOS/NLOS identification, ESKF/batch evaluation, Table 4.
- **Project relevance and learning outcome** — Replay one unobstructed and one obstructed sequence and report error, availability, and the role of surveyed anchors and independent truth.
- **Reading question** — Which sequences would help isolate an obstruction effect, and what metadata would make the replay reproducible?
- **Code and data** — [Data and evaluation tools](https://learnsyslab.github.io/util-uwb-dataset/) · [Source](https://github.com/learnsyslab/util-uwb-dataset)

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Wenda Zhao; Abhishek Goudar; Xinyuan Qiao; Angela P. Schoellig
- **Publication** — 2024, The International Journal of Robotics Research 43(10), 1443–1456
- **Access** — CC BY-NC 4.0 per SAGE; unmodified version of record for noncommercial academic use
- **Evidence type** — Physical indoor quadrotor trajectories with Vicon truth; UWB TDoA and IMU
- **Research objective** — Provide real TDoA measurements and baseline estimates under multiple anchor constellations and controlled obstructions.
- **Published evidence and limitations** — The archive includes about 150 minutes of real flight and distinct link tests. ESKF with chi-square rejection and batch estimation are benchmarked. Table 4 includes approximately 0.1 m in multiple unobstructed trials and 0.563–0.919 m across columns for obstructed sequence 3.1. Transfer the replay and evaluation method, accounting for flight dynamics and anchor infrastructure.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>
