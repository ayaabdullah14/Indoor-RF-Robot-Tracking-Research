# Group 2 — Localization, Tracking and Sensor Fusion

Member 2 owns measurement models, position estimation, temporal filtering, initialization, and motion fusion.

[Research index](../../Research_Index.md) · [Reading schedule](../../planning/reading-plan.md) · [Team progress](../../planning/progress.md)

Records below document desk review of published evidence. Student reading and analysis have not been reported. See the progress tracker for current team status.

## T1

**Tracking Mobile Robot in Indoor Wireless Sensor Networks**

- **Authors** — Liping Zhang; Cheng-Chew Lim; Yiping Chen; Hamid Reza Karimi
- **Publication** — 2014, Mathematical Problems in Engineering 2014, Article 837050 (Hindawi; Wiley archive)
- **Source** — [DOI 10.1155/2014/837050](https://doi.org/10.1155/2014/837050) · [Full-text PDF](https://pdfs.semanticscholar.org/e3a2/dcaf9c476ecca70e760eca726bdfe21c61a4.pdf#page=1) · [Repository PDF](../../research/papers/T1_Zhang_2014.pdf)
- **Access** — Creative Commons Attribution license stated in the version of record
- **Evidence type** — Physical indoor ground robot trajectory and velocity; Zigbee
- **Research objective** — Track position and velocity of a Zigbee-equipped mobile robot using fixed RSS anchors and filtering.
- **Published evidence and limitations** — Forty anchors were deployed in a 20 × 20 m chamber. Five nearby measurements fed the estimator. On the measured straight path, mean tracking error decreased from 2.23 m to 1.10 m and maximum error from 10 m to 7.3 m with Kalman filtering.
- **Essential reading** — Eq. (12), §4, Figs. 5–10; compare raw and filtered trajectory and velocity.
- **Project relevance and learning outcome** — Design a same-trace raw-versus-filtered baseline and measure lag at a turn and a stop as additional tests.
- **Code and data** — [Institutional record](https://digital.library.adelaide.edu.au/items/f2f29245-a2fd-496c-8c1d-e7dd9b83acc3); no dataset or author code verified.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

## T2

**Self-Adaptive Filtering Approach for Improved Indoor Localization of a Mobile Node with Zigbee-Based RSSI and Odometry**

- **Authors** — Anbalagan Loganathan; Nur Syazreen Ahmad; Patrick Goh
- **Publication** — 2019, Sensors 19(21), 4748
- **Source** — [DOI 10.3390/s19214748](https://doi.org/10.3390/s19214748) · [Full-text PDF](https://mdpi-res.com/d_attachment/sensors/sensors-19-04748/article_deploy/sensors-19-04748.pdf) · [Repository PDF](../../research/papers/T2_Loganathan_2019.pdf)
- **Access** — CC BY 4.0
- **Evidence type** — Physical ground robot on four indoor trajectories; Zigbee and odometry
- **Research objective** — Adapt the contribution of Zigbee-derived position and encoder odometry to straight and turning motion.
- **Published evidence and limitations** — The authors report scatter in RSS estimates and wheel slip in a curved run. Fused and odometry-only results for trajectory 1 in Table 7 are 510.00 and 821.96 cm·s, respectively, on their time-integrated error measure. The circular case exposes the vulnerability of a fixed weighting.
- **Essential reading** — Eqs. (14)–(15), (24)–(26), §3, Fig. 9 and Table 7.
- **Project relevance and learning outcome** — Separate RF-only, odometry-only and fusion baselines. Tune weights on a development route and test on a separate route and motion regime.
- **Code and data** — Author implementation and trajectory archive were not verified.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

## T3

**Optimization-Based Single Anchor UWB Positioning System for Mobile Robots**

- **Authors** — Xidong Zhou; Hang Zhong; Hui Zhang; Yiming Jiang; Yaonan Wang
- **Publication** — 2024, IEEE Transactions on Instrumentation and Measurement 73, Article 7510111
- **Source** — [DOI 10.1109/TIM.2024.3481589](https://doi.org/10.1109/TIM.2024.3481589) · [Full-text PDF](https://xidong-zhou.github.io/Robot.github.io/Optimization-Based_Single_Anchor_UWB_Positioning_System_for_Mobile_Robots.pdf#page=1) · [Repository PDF](../../01_Research_Papers/P07_Zhou_2024.pdf)
- **Access** — Existing P07 copy; new redistribution permission not assumed
- **Historic identifier** — P07, same publication and original PDF.
- **Evidence type** — Physical indoor ground robot; one UWB anchor plus wheel odometry
- **Research objective** — Use motion and UWB ranges to initialize and track a robot with one surveyed anchor.
- **Published evidence and limitations** — Graph optimization improves reported mean initial-position error from 0.059 m to 0.022 m compared with triangulation. Tracking run 1 reports 0.199 m RMSE versus 0.501 m for odometry, using AMCL/LiDAR as reference. Tracking baselines share a starting point.
- **Essential reading** — PDF pp. 6–9, Tables I–II and Figs. 7–8; distinguish initialization and tracking.
- **Project relevance and learning outcome** — Identify motion and initial-pose assumptions. Contrast the information from a single range with that from a range history and odometry.
- **Code and data** — [Author-hosted paper](https://xidong-zhou.github.io/Robot.github.io/Optimization-Based_Single_Anchor_UWB_Positioning_System_for_Mobile_Robots.pdf); a corresponding executable release was not verified.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

## T4

**Robot Localisation Using UHF-RFID Tags: A Kalman Smoother Approach**

- **Authors** — Farhad Shamsfakhr; Andrea Motroni; Luigi Palopoli; Alice Buffi; Paolo Nepa; Daniele Fontanelli
- **Publication** — 2021, Sensors 21(3), 717
- **Source** — [DOI 10.3390/s21030717](https://doi.org/10.3390/s21030717) · [Full-text PDF](https://mdpi-res.com/d_attachment/sensors/sensors-21-00717/article_deploy/sensors-21-00717.pdf) · [Repository PDF](../../research/papers/T4_Shamsfakhr_2021.pdf)
- **Access** — CC BY 4.0
- **Evidence type** — Physical indoor ground robot pose and trajectories; separate simulation
- **Research objective** — Use phase differences from fixed tags and wheel inputs to estimate robot position and yaw.
- **Published evidence and limitations** — A moving RFID reader interrogates surveyed tags. Phase-wrap ambiguity and sparse reads constrain observability and accuracy. The physical experiment reports approximately 0.15 m position and 0.2 rad orientation RMSE. Fixed-lag estimates are retrospective within the lag window; the comparison assumes known initial conditions.
- **Essential reading** — Measurement model, §3.3, physical results in Figs. 11–12; simulations in Figs. 8–10.
- **Project relevance and learning outcome** — Compare a causal filter with a fixed-lag smoother. Define separate ground truth and error measures for yaw and course over ground.
- **Code and data** — Verified publisher full text; downloadable source and test data were not verified.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.
