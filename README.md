# Indoor RF Robot Tracking — Research Library

**Current phase: Research and Learning.** We are studying how radio signals from a mobile robot can be received by fixed devices and used to estimate its indoor position and trajectory. We have not selected the final technology or algorithm.

**What to read:** Everyone reads the 3 foundational excerpts and 3 common papers. Each member then reads 4 papers from their own group (Member 1 = SDR, Member 2 = Tracking, Member 3 = Evaluation). That is **10 assigned publications per person**. Supporting references are optional.

For each paper, understand the system, measurements, methods, problems, solutions, and what we can learn for our project.

## Shared foundations — everyone

Read selected sections, not the entire reviews.

| Paper | Why we need it | Access |
|---|---|---|
| **P01** — Indoor Positioning Systems of Mobile Robots: A Review (2023) | Understand robot localization, measurement geometry and sensor fusion. | [PDF](Papers/Foundations/P01_Huang_2023.pdf) · [DOI](https://doi.org/10.3390/robotics12020047) |
| **P02** — A Survey of Indoor Localization Systems and Technologies (2019) | Compare RF technologies, measurement methods and receiver architectures. | [PDF](Papers/Foundations/P02_Zafari_2019.pdf) · [DOI](https://doi.org/10.1109/COMST.2019.2911558) |
| **P09** — Advancing Indoor Positioning Systems: Innovations, Challenges, and Applications in Mobile Robotics (2025) | Understand evaluation metrics, current challenges and changing indoor conditions. | [PDF](Papers/Foundations/P09_Deshmukh_2025.pdf) · [DOI](https://doi.org/10.1017/S0263574725101872) |

## Group 0 — common experimental papers

Everyone reads these three.

| Paper | Why we need it | Access |
|---|---|---|
| **C1** — GROF: Indoor Localization Using a Multiple-Bandwidth General Regression Neural Network and Outlier Filter (2018) | Study a robot-mounted SDR transmitter, fixed receivers and RSS fingerprinting. | [PDF](Papers/Group_0_Common/C1_Chen_Wang_2018.pdf) · [DOI](https://doi.org/10.3390/s18113723) |
| **C2** — Channel Charting in Real-World Coordinates With Distributed MIMO (2025) | Understand CSI, receiver geometry and localization using recorded robot trajectories. | [Full text / source](https://arxiv.org/pdf/2406.13722) · [DOI](https://doi.org/10.1109/TWC.2025.3559723) |
| **C3 / P06** — An Experimental Evaluation of Indoor Localization in Autonomous Mobile Robots (2025) | Compare real robot experiments using Wi-Fi, BLE and UWB, including web monitoring. | [PDF](Papers/Group_0_Common/P06_Khoshrangbaf_2025.pdf) · [DOI](https://doi.org/10.3390/s25072209) |

## Group 1 — SDR and signal processing

Member 1 reads these four.

| Paper | Why we need it | Access |
|---|---|---|
| **R1** — A Measurement Study of Adalm-PLUTO Software Defined Radio with IEEE 802.15.4 (2022) | Learn Pluto packet transmission, reception and buffer-related losses. | [Full text / source](https://nsl.cau.ac.kr/papers/ictc/ictc2022-yonghan-adalm-pluto.pdf) · [DOI](https://doi.org/10.1109/ICTC55196.2022.9952931) |
| **R2** — A Wi-Fi-Based Wireless Indoor Position Sensing System with Multipath Interference Mitigation (2019) | Study SDR timing, correlation and multipath mitigation for TDoA. | [PDF](Papers/Group_1_SDR/R2_Xie_2019.pdf) · [DOI](https://doi.org/10.3390/s19183983) |
| **R3** — TyrLoc: A Low-cost Multi-technology MIMO Localization System with A Single RF Chain (2021) | Learn angle estimation with switched antennas and phase calibration. | [Full text / source](https://medianet.azurewebsites.net/wp-content/uploads/2023/02/tyrloc2021.pdf) · [DOI](https://doi.org/10.1145/3458864.3467677) |
| **R4** — Indoor Positioning of Low-Cost Narrowband IoT Nodes: Evaluation of a TDoA Approach in a Retail Environment (2022) | Study SDR receiver placement, timing and angle measurements in a real indoor site. | [PDF](Papers/Group_1_SDR/R4_Neunteufel_2022.pdf) · [DOI](https://doi.org/10.3390/s22072663) |

## Group 2 — localization and tracking

Member 2 reads these four.

| Paper | Why we need it | Access |
|---|---|---|
| **T1** — Tracking Mobile Robot in Indoor Wireless Sensor Networks (2014) | Understand RSS-based robot tracking and Kalman filtering. | [PDF](Papers/Group_2_Tracking/T1_Zhang_2014.pdf) · [DOI](https://doi.org/10.1155/2014/837050) |
| **T2** — Self-Adaptive Filtering Approach for Improved Indoor Localization of a Mobile Node with Zigbee-Based RSSI and Odometry (2019) | Study adaptive fusion of RF and wheel odometry under movement errors. | [PDF](Papers/Group_2_Tracking/T2_Loganathan_2019.pdf) · [DOI](https://doi.org/10.3390/s19214748) |
| **T3 / P07** — Optimization-Based Single Anchor UWB Positioning System for Mobile Robots (2024) | Understand how range, motion history and optimization can constrain position. | [PDF](Papers/Group_2_Tracking/P07_Zhou_2024.pdf) · [DOI](https://doi.org/10.1109/TIM.2024.3481589) |
| **T4** — Robot Localisation Using UHF-RFID Tags: A Kalman Smoother Approach (2021) | Study phase measurements, position, robot heading and smoothing. | [PDF](Papers/Group_2_Tracking/T4_Shamsfakhr_2021.pdf) · [DOI](https://doi.org/10.3390/s21030717) |

## Group 3 — experiments and evaluation

Member 3 reads these four.

| Paper | Why we need it | Access |
|---|---|---|
| **E1** — Bluetooth RSSI-Based Lightweight Indoor Robot Localization for Edge Devices in Obstructed Environments (2025) | Study the effects of obstructions and receiver count in stationary robot localization tests. | [PDF](Papers/Group_3_Evaluation/E1_Ok_2025.pdf) · [DOI](https://doi.org/10.1109/ACCESS.2025.3632470) |
| **E2** — WiFi Localization and Navigation for Autonomous Indoor Mobile Robots (2010) | Learn from long moving-robot trials, missing observations and navigation recovery. | [Full text / source](https://www.cs.cmu.edu/~mmv/papers/10icra-joydeep.pdf) · [DOI](https://doi.org/10.1109/ROBOT.2010.5509842) |
| **E3 / P10** — Platform for Benchmarking of RF-Based Indoor Localization Solutions (2015) | Learn how to compare localization accuracy and response time fairly. | [PDF](Papers/Group_3_Evaluation/P10_VanHaute_2015.pdf) · [DOI](https://doi.org/10.1109/MCOM.2015.7263356) |
| **E4** — UTIL: An ultra-wideband time-difference-of-arrival indoor localization dataset (2024) | Use recorded flying-robot trajectories to study UWB, obstruction and evaluation methods. | [PDF](Papers/Group_3_Evaluation/E4_Zhao_2024.pdf) · [DOI](https://doi.org/10.1177/02783649241230640) |

## Optional supporting references

Use these only when a technical question requires more depth.

| Paper | Why we need it | Access |
|---|---|---|
| **P03** — Localization via Ultra-Wideband Radios (2005) | Understand ranging, bandwidth and accuracy limits. | [PDF](Papers/Supporting/P03_Gezici_2005.pdf) · [DOI](https://doi.org/10.1109/MSP.2005.1458289) |
| **P04** — ITU-R P.1238-13 (2025) | Understand indoor propagation and path loss. | [PDF](Papers/Supporting/P04_ITU-R_2025.pdf) · [Full text / source](https://www.itu.int/rec/R-REC-P.1238-13-202509-I/en) |
| **P05** — Statistical NLOS Identification Based on AOA, TOA, and Signal Strength (2009) | Understand how to identify unreliable non-line-of-sight measurements. | [PDF](Papers/Supporting/P05_Yu_2009.pdf) · [DOI](https://doi.org/10.1109/TVT.2008.924975) |
| **P08** — A Survey of Indoor Positioning Systems Based on a Six-Layer Model (2023) | Understand the architecture from devices to applications. | [PDF](Papers/Supporting/P08_Sartayeva_2023.pdf) · [DOI](https://doi.org/10.1016/j.comnet.2023.110042) |
| **P11** — ISO/IEC 18305:2016 — Test and evaluation of localization and tracking systems | Learn the scope of standardized evaluation; full standard requires authorized access. | [Official catalog](https://www.iso.org/standard/62090.html) |
| **P12** — Survey of CSI Fingerprinting-Based Indoor Positioning and Mobility Tracking Systems (2020) | Explore CSI features, radio maps and mobility tracking. | [PDF](Papers/Supporting/P12_Rocamora_2020.pdf) · [DOI](https://doi.org/10.1049/iet-spr.2020.0028) |
| **—** — OpenCSI: An Open-Source Dataset for Indoor Localization Using CSI-Based Fingerprinting (2021) | Study SDR-based robot data collection and fingerprint training limitations. | [Full text / source](https://arxiv.org/abs/2104.07963) |
| **—** — Time of Flight Measurement with Sub-Sampling Period Resolution Using Software Defined Radio (2023) | Study timing precision and calibration in a controlled SDR experiment. | [Full text / source](https://pubs.gnuradio.org/index.php/grcon/article/view/142) |
| **—** — GNU Radio/USRP phase calibration and AoA (2022) | Understand phase calibration for coherent receiver arrays. | [DOI](https://doi.org/10.1007/s11276-022-03010-z) |
| **—** — Ultra-wide-band-based adaptive Monte Carlo localization for kidnap recovery of mobile robot (2023) | Learn global pose recovery using UWB and other robot sensors. | [DOI](https://doi.org/10.1177/17298806231163950) |
| **—** — An Introduction to the Kalman Filter — Welch and Bishop | Learn the mathematical foundations of Kalman and extended Kalman filtering. | [Full text / source](https://www.cs.cmu.edu/~motionplanning/papers/sbp_papers/kalman/welch_intro_kalman.pdf) |

## Practical resources (optional)

| Resource | Why we need it |
|---|---|
| [DICHASUS](https://dichasus.github.io/datasets/data/dichasus-cf0x/) · [PlutoSDR data](https://dichasus.inue.uni-stuttgart.de/datasets/data/dichasus-0d5x/) · [Code](https://github.com/IIP-Group/ChannelCharting_RealWorld) | Recorded RF measurements and robot trajectories for learning localization. |
| [PLUTO+ Localization](https://github.com/rpi-mcs-projects/Team_4_MCS_Pluto-_Localization) | Learn from a practical SDR angle-estimation project and its timing limitations. |
| [RWTH SDR Localization](https://github.com/rwth-ti/gr-localization) · [Indoor demo](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/schmitz.pdf) | Explore distributed SDR receivers and a fusion center. |
| [TyrLoc code](https://github.com/ZhihaoGu11/TyrLoc) · [gr-aoa](https://github.com/MarcinWachowiak/gr-aoa) | Explore angle estimation and calibration. |
| [OpenCSI code](https://github.com/arthurgassner/thymio-radio-map) · [Data](https://doi.org/10.6084/m9.figshare.19596379) | Explore collecting and analyzing RF fingerprints. |
| [UTIL](https://learnsyslab.github.io/util-uwb-dataset/) · [Code](https://github.com/learnsyslab/util-uwb-dataset) · [AGILOX ONE](https://www.aau.at/en/smart-systems-technologies/control-of-networked-systems/datasets/uwb-localization-for-an-industrial-amr/) | Explore trajectory datasets and evaluation. |
| [DARWIN](https://genesys-lab.org/papers/DARWIN.pdf) | Learn from a mobile RF measurement testbed. |
| [PySDR](https://pysdr.org/) · [GNU Radio](https://wiki.gnuradio.org/) · [ADALM-PLUTO](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/ADALM-PLUTO.html) | Learn SDR, signal processing and radio hardware. |

## Additional implemented systems (optional design case studies)

Use these after the core papers when comparing designs. These additions are not mandatory reading. Each addresses a distinct engineering question; a measurement or simulation result does not establish live robot tracking.

| Source | Why we need it / scope |
|---|---|
| **A1 — Instantaneous Wireless Robotic Node Localization Using Collaborative Direction of Arrival** — Latif & Parasuraman (IEEE IoT Journal, 2024; preprint 2023). [Paper](https://arxiv.org/abs/2307.01956) · [Code and datasets](https://github.com/herolab-uga/cdoa-localization) | A moving TurtleBot3 with a wireless access point and four fixed wireless nodes: compare RSSI-gradient geometry, particle filtering and expectation maximization against multiple baselines. Real robot trials use overhead AprilTag ground truth. Study Sections IV, VI-D and VII-C and Appendix A. Uses conventional wireless nodes, not SDR; CDOA is derived from RSSI, not antenna-array phase. Computation in their architecture is on the robot. |
| **A2 — Pseudolite-Based Indoor Positioning with SDRs** — Daniel Skopec (CTU thesis, 2026). [Institutional full-text record](https://hdl.handle.net/10467/180090) | ADALM-PLUTO positioning testbed: compare Gold and Zadoff–Chu sequences, timing and frequency estimation, direct position estimation and the effects of residual clock errors and weak signals. Fixed-transmitter architecture differs from ours; results are conditional on geometry and synchronization. University thesis, not a peer-reviewed journal article. Repository abstract reviewed; detailed full-text analysis remains pending. |
| **A3 — Indoor radio wave measurement system with integrated simultaneous localization and mapping** — Bulaong & Hirano (IEICE Communications Express, 2026). [Paper / DOI](https://doi.org/10.23919/comex.2025XBL0175) · [PDF](https://www.jstage.jst.go.jp/article/comex/15/5/15_2025XBL0175/_pdf) | PlutoSDR extracts CSI and SNR from OFDM preambles in two indoor environments, synchronized to LiDAR-SLAM pose for RF heatmaps. Learn how to collect labeled measurements and compare propagation conditions; SLAM supplies the position, not an RF localization algorithm. |
| **A4 — OFDM-Sense** (URI ELECOMP 2025/26 capstone). [Code and documentation](https://github.com/Guoyi-Xu/OFDM-Sense) | USRP X310 OFDM transceiver and TDoA processing project. Inspect packet synchronization, CFO correction, pilot-based channel estimation and measurement logging. Student project; repository describes the implementation but its performance and associated conference publication have not been independently verified. |

For each design, compare the signal path, hardware, measurement model, estimator, test conditions, observed problems and proposed remedies with C1, C2, R2, R3 and the RWTH/PLUTO+ projects above. Record limitations before proposing improvements. A1–A4 are linked rather than copied because redistribution rights have not been established.

## Earlier work

The [archived detailed version](https://github.com/ayaabdullah14/Indoor-RF-Robot-Tracking-Research/tree/archive-detailed-research-plan) preserves the earlier research notes, highlighted PDFs, academic writing, reading guides, analyses and proposed designs. Consult it only when needed. The [source and PDF provenance record](https://github.com/ayaabdullah14/Indoor-RF-Robot-Tracking-Research/blob/archive-detailed-research-plan/02_Research_Papers/PDFs/README.md) and [research inventory](https://github.com/ayaabdullah14/Indoor-RF-Robot-Tracking-Research/blob/archive-detailed-research-plan/09_Reference_Library/Research_Inventory.csv) retain source details. Existing original PDFs are retained here; external full-text links are used where a repository copy was not available or redistribution rights were not established. The ISO standard is restricted. No experiments are claimed as completed.
