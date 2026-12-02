# Group 1 — SDR and Signal Processing

[All groups](README.md) · [Team Workspace](../08_Team_Workspace/README.md)

Learn how a waveform becomes a localization measurement and what the receiver, clocks and calibration contribute.

## Reading order

1. [R1 · ADALM-PLUTO packet measurements](#r1)
2. [R2 · Wi-Fi delay and multipath mitigation](#r2)
3. [R3 · TyrLoc and switched-array angle estimation](#r3)
4. [R4 · Narrowband tag and TDoA in a store](#r4)

**Group output** — Share a transmit-to-receive diagram and a bench-test proposal that measures packet loss, frequency error, timing and host overruns.

Save your analysis in your member workspace. The evidence below summarizes results from the cited publications.

## R1

**A Measurement Study of Adalm-PLUTO Software Defined Radio with IEEE 802.15.4**

- **Source** — [DOI 10.1109/ICTC55196.2022.9952931](https://doi.org/10.1109/ICTC55196.2022.9952931) · [Full-text PDF](https://nsl.cau.ac.kr/papers/ictc/ictc2022-yonghan-adalm-pluto.pdf)
- **Essential reading** — §§II–III, Figs. 2–4 and footnote on buffering.
- **Project relevance and learning outcome** — Specify a packet sequence, an overflow log, and a way to distinguish RF loss from host buffer losses before using packets as location measurements.
- **Reading question** — How could packet sequence numbers and host-overrun logs distinguish propagation loss from loss at a GNU Radio buffer boundary?
- **Code and data** — [Related GNU Radio 802.15.4 implementation cited by the authors](https://github.com/bastibl/gr-ieee802-15-4); no author dataset verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Yonghan Kwon; Mingyu Park; Jeongyeup Paek
- **Publication** — 2022, 2022 13th International Conference on Information and Communication Technology Convergence (ICTC), IEEE
- **Access** — Author-hosted full text; redistribution permission not verified
- **Evidence type** — Physical SDR PHY benchmark, no localization
- **Research objective** — Measure standard ADALM-PLUTO 802.15.4 interoperability and packet reception against TelosB.
- **Published evidence and limitations** — GNU Radio and a short bench RF link tested packet reception with no acknowledgments or retransmissions. In the reported configurations reception was about 95% with Pluto receiving and about 99% when it transmitted. The authors discuss loss at receiver buffer boundaries. These are packet reception results.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## R2

**A Wi-Fi-Based Wireless Indoor Position Sensing System with Multipath Interference Mitigation**

- **Source** — [DOI 10.3390/s19183983](https://doi.org/10.3390/s19183983) · [Full-text PDF](https://mdpi-res.com/d_attachment/sensors/sensors-19-03983/article_deploy/sensors-19-03983.pdf) · [Repository PDF](PDFs/R2_Xie_2019.pdf)
- **Essential reading** — §2 and Fig. 6; §3 and Figs. 7–10; Fig. 11 for simulation; §4 and Figs. 13, 15 for measured tests.
- **Project relevance and learning outcome** — Reconstruct the acquisition and calibration chain. Explain why a USB arrival timestamp cannot replace a timestamp on a synchronized sample stream.
- **Reading question** — How do the receivers match a frame and remove timing offsets, and how does the paper separate simulation from physical results?
- **Code and data** — Author code and raw I/Q were not verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Tuo Xie; Hanjun Jiang; Xijin Zhao; Chun Zhang
- **Publication** — 2019, Sensors 19(18), 3983
- **Access** — CC BY 4.0
- **Evidence type** — Physical indoor SDR position tests at fixed points; separate simulation
- **Research objective** — Mitigate short-delay multipath bias in Wi-Fi TDoA using a coarse RSS estimate.
- **Published evidence and limitations** — An NI USRP-2920 transmits 802.11b probe requests. Cable-synchronized USRP-2952R channels perform CFO correction and form same-frame comparisons. RSS and conventional correlation disagree around test positions 6 and 7. The compensated method improves those residuals. Fig. 15 reports 90% of 2D position errors below 0.30 m in their synchronized prototype.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## R3

**TyrLoc: A Low-cost Multi-technology MIMO Localization System with A Single RF Chain**

- **Source** — [DOI 10.1145/3458864.3467677](https://doi.org/10.1145/3458864.3467677) · [Full-text PDF](https://medianet.azurewebsites.net/wp-content/uploads/2023/02/tyrloc2021.pdf#page=1) · [Coauthor publication list](https://ydxu2025.github.io/publications/)
- **Essential reading** — Eq. (9), Fig. 8, §§6–7, Figs. 11–16.
- **Project relevance and learning outcome** — Separate CFO, RF switching, phase calibration, and the AoA estimator. State what a standard one-RX Pluto needs to implement an array measurement.
- **Reading question** — How does the pivot help estimate frequency offset, and what would a stock Pluto need to reproduce the switched-array measurement?
- **Code and data** — [MATLAB source](https://github.com/ZhihaoGu11/TyrLoc) · [Raw-data notes](https://github.com/ZhihaoGu11/TyrLoc/blob/main/data/Data_Info.txt)

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Zhihao Gu; Taiwei He; Junwei Yin; Yuedong Xu; Jun Wu
- **Publication** — 2021, Proceedings of the 19th Annual International Conference on Mobile Systems, Applications, and Services (ACM MobiSys)
- **Access** — Author-hosted full text; no redistribution grant verified
- **Evidence type** — Physical indoor SDR angle and position tests including motion
- **Research objective** — Estimate AoA for Wi-Fi, BLE, and LoRa with a switched antenna array on one RF chain.
- **Published evidence and limitations** — A pivot antenna and two-stage CFO estimation build a virtual synchronized array. With eight antennas, the measured LOS median position errors were 0.63 m for Wi-Fi, 0.39 m for BLE, and 0.32 m for LoRa. Performance varies with switching and target motion. The archived replay data documented in the code are LOS angular captures at 4 m.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## R4

**Indoor Positioning of Low-Cost Narrowband IoT Nodes: Evaluation of a TDoA Approach in a Retail Environment**

- **Source** — [DOI 10.3390/s22072663](https://doi.org/10.3390/s22072663) · [Full-text PDF](https://mdpi-res.com/d_attachment/sensors/sensors-22-02663/article_deploy/sensors-22-02663.pdf) · [Repository PDF](PDFs/R4_Neunteufel_2022.pdf)
- **Essential reading** — §§2–3, Figs. 2–4; §4.1–4.2, Figs. 7–9.
- **Project relevance and learning outcome** — Explain the geometry ablation, raw-data cost, and why 80 MHz multi-channel measurements cannot be cloned onto two standard Pluto units.
- **Reading question** — What changed when receivers were removed, and which bandwidth or clock assumptions would affect a smaller test?
- **Code and data** — No downloadable campaign package or author code was verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Daniel Neunteufel; Stefan Grebien; Holger Arthaber
- **Publication** — 2022, Sensors 22(7), 2663
- **Access** — CC BY 4.0
- **Evidence type** — Physical SDR campaign on stationary retail tags
- **Research objective** — Measure the effect of receiver placement and wideband time and angle measurements on retail tag positioning.
- **Published evidence and limitations** — 1,265 CC2510 tags were placed on shelves in an approximately 800 m² retail space; the campaign used an 80 MHz band and 12 receiver channels at eight anchor locations. Fig. 7 reports about half of the tag positions below 2 m horizontal error and about 70% correct aisle detection under the full TDoA/AoA arrangement.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>
