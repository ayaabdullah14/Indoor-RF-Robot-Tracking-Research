# Group 0 — Common Research

[All groups](README.md) · [Team Workspace](../08_Team_Workspace/README.md)

Learn what fixed receivers measure and how a robot experiment turns those measurements into a position or trajectory.

## Reading order

1. [C1 · GROF and USRP fingerprinting](#c1)
2. [C3 · BLE, Wi-Fi, and UWB robot tests](#c3)
3. [C2 · Distributed MIMO channel charting](#c2)

**Group output** — Compare receiver geometry, ground truth, calibration and evidence of motion. Share one system sketch and one evidence-backed limitation.

Save your analysis in your member workspace. The evidence below summarizes results from the cited publications.

## C1

**GROF: Indoor Localization Using a Multiple-Bandwidth General Regression Neural Network and Outlier Filter**

- **Source** — [DOI 10.3390/s18113723](https://doi.org/10.3390/s18113723) · [Full-text PDF](https://mdpi-res.com/d_attachment/sensors/sensors-18-03723/article_deploy/sensors-18-03723.pdf) · [Repository PDF](PDFs/C1_Chen_Wang_2018.pdf)
- **Essential reading** — §3 for the multi-bandwidth GRNN and KNN outlier filter; §§4.1–4.2, 4.4, Figs. 9–10 and Tables 3–6.
- **Project relevance and learning outcome** — Explain the fixed-receiver fingerprint vector, hold out a collection session, and define a simpler baseline with fewer receivers and calibration points.
- **Reading question** — How did the authors separate collection sessions, and what parts of their result can you compare fairly with a moving robot test?
- **Code and data** — Author code or a downloadable experimental dataset was not verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Zhang Chen; Jinlong Wang
- **Publication** — 2018, Sensors 18(11), 3723
- **Access** — CC BY 4.0
- **Evidence type** — Physical indoor robot and USRP; sampled reference-point localization
- **Research objective** — Improve RSS fingerprint regression and reject implausible matches in changing indoor conditions.
- **Published evidence and limitations** — A mobile transmitter antenna and four fixed NI USRP‑2920 monitoring points collected QPSK RSS over a 3 × 5 m grid spaced 0.2 m apart, with separate collection days. Table 3 labels 0.087 m and 0.103 m as RMSE for GROF and standard GRNN under LOS; the surrounding prose also calls these mean errors. Cite the table label explicitly. The test does not establish end-to-end live trajectory latency.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## C3

**An Experimental Evaluation of Indoor Localization in Autonomous Mobile Robots**

- **Source** — [DOI 10.3390/s25072209](https://doi.org/10.3390/s25072209) · [Full-text PDF](https://mdpi-res.com/d_attachment/sensors/sensors-25-02209/article_deploy/sensors-25-02209.pdf) · [Repository PDF](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P06_Khoshrangbaf_2025.pdf)
- **Essential reading** — §§4–6, Figs. 2–3, 4 and 9(b).
- **Project relevance and learning outcome** — Draw both data flows and design a common static-versus-moving comparison without attributing all differences to RF technology.
- **Reading question** — What else changes when the RF technology changes in the Kobuki tests, and what timing information would you need to evaluate the web display?
- **Code and data** — The article includes a Data Availability Statement. A downloadable author code or dataset bundle was not verified.

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Mina Khoshrangbaf; Vahid Khalilpour Akram; Moharram Challenger; Orhan Dagdeviren
- **Publication** — 2025, Sensors 25(7), 2209
- **Access** — Existing P06 copy; CC BY 4.0
- **Historic identifier** — P06, same publication and original PDF.
- **Evidence type** — Physical indoor ground robot; static and moving trials and web monitoring
- **Research objective** — Compare installed BLE, Wi-Fi, and PoZYX UWB localization systems on static targets and a moving Kobuki.
- **Published evidence and limitations** — BLE/Wi-Fi use nine ESP32 receivers, HTTP and weighted averaging on a Node.js server. UWB uses four anchors and TWR. §6 and Fig. 9(b) give moving mean Euclidean errors of 0.289 m, 3.401 m and 6.087 m for UWB, BLE and Wi-Fi, respectively. Other text gives 0.299 m for UWB. The deployments and solvers differ; the web pipeline supplies no capture-to-browser latency distribution.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>

## C2

**Channel Charting in Real-World Coordinates With Distributed MIMO**

- **Source** — [DOI 10.1109/TWC.2025.3559723](https://doi.org/10.1109/TWC.2025.3559723) · [Full-text PDF](https://arxiv.org/pdf/2406.13722)
- **Essential reading** — §§II and V-C, Fig. 7, Table IV; compare P1, P2, and B4 and check the data split.
- **Project relevance and learning outcome** — Distinguish local-neighborhood preservation from real-world coordinates. Identify which geometry and calibration assumptions a one-link prototype lacks.
- **Reading question** — Which labels or geometric assumptions differ between P2 and B4, and what does this tell you about obtaining real-world coordinates?
- **Code and data** — [Author code](https://github.com/IIP-Group/ChannelCharting_RealWorld) · [cf0x dataset](https://doi.org/10.18419/DARUS-2854) · [ETH publication record](https://www.research-collection.ethz.ch/entities/publication/01f28b07-41a3-4732-bf47-c4f312b98cef)

<details>
<summary>Publication and experimental evidence</summary>

- **Authors** — Sueda Taner; Victoria Palhares; Christoph Studer
- **Publication** — 2025, IEEE Transactions on Wireless Communications 24(9), 7286–7300
- **Access** — External full text; no new repository copy
- **Evidence type** — Recorded physical indoor robot trajectories and a separate simulation
- **Research objective** — Align a channel chart to real-world coordinates using AP geometry, power ordering, and limited prior knowledge.
- **Published evidence and limitations** — The measured cf0x case uses three robot passes, four arrays, 32 receive channels, and CSI in an obstructed industrial area. Table IV gives P2 mean error 1.33 m and P95 3.05 m. The fully supervised B4 baseline gives a 0.18 m mean on the same data. cf0x provides per-file time and phase offsets; an independent DICHASUS dataset, 0d5x, documents a PlutoSDR on a vacuum robot.
- **Team status** — Reading and individual analysis not reported. No project reproduction or validation recorded.

</details>
