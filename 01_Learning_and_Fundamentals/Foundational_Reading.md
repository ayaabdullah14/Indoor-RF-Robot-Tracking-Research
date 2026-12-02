# Level 1 — Foundational Research

[Learning roadmap](README.md) · [Weekly plan](../08_Team_Workspace/Reading_Plan.md) · [Member workspaces](../08_Team_Workspace/README.md)

Everyone reads the excerpts below and writes three short notes. Allow **90–120 minutes total**, including notes. Page numbers start at the first page of each repository PDF. If a viewer opens at the cover, enter the indicated PDF page. These are reviews. Follow their references or the experimental guides for evidence behind a performance claim.

## P01

**Huang et al. (2023), _Indoor Positioning Systems of Mobile Robots: A Review_** · [Original PDF](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P01_Huang_2023.pdf) · [DOI](https://doi.org/10.3390/robotics12020047)

**25–35 minutes with notes.** Use this paper for robot measurement geometry and motion estimation.

| Read | What it adds |
|---|---|
| [§1 opening paragraphs, PDF p. 1](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P01_Huang_2023.pdf#page=1) | Connect attenuation, reflections, and blocked paths to the need for indoor positioning. |
| [§2.2.1, Fig. 3, PDF p. 11](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P01_Huang_2023.pdf#page=11) and [the one-way arrival-time paragraph and Eq. (4), PDF p. 12](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P01_Huang_2023.pdf#page=12) | Recognize range circles, range-difference curves, and bearing lines. Explain which timing assumptions turn elapsed time into distance. Use the [project measurement models](Scientific_and_Mathematical_Models.md#state-and-rf-measurements) for implementation. |
| [§3.2, IMU discussion and opening paragraph on fusion filters, PDF pp. 17–18](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P01_Huang_2023.pdf#page=17) | Explain why an inertial estimate can carry motion through missing RF updates and still drift. Recognize extended Kalman and particle filters as ways to combine observations over time. |

**Your note** — Sketch what one range constrains. Explain what one motion sensor adds during a gap and what can still go wrong. Leave radio-by-radio comparison for P02.

## P02

**Zafari et al. (2019), _A Survey of Indoor Localization Systems and Technologies_** · [Accepted manuscript PDF](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P02_Zafari_2019.pdf) · [DOI](https://doi.org/10.1109/COMST.2019.2911558)

**35–45 minutes with notes.** Use the repository manuscript pagination. This paper connects radio choices, hardware roles, and what each measurement costs to obtain.

| Read | What it adds |
|---|---|
| [§I device- and monitor-based definitions, PDF pp. 1–2](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P02_Zafari_2019.pdf#page=1) | Identify who transmits, who listens, and where position is estimated. Relate monitor-based localization to our robot and fixed receivers. |
| [§II-A Eq. (1) and opening paragraphs of §§II-B–C, PDF p. 4](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P02_Zafari_2019.pdf#page=4) | Distinguish power-to-range calibration, richer channel measurements (CSI), and matching observations to a previously collected radio map. Identify the calibration and training data each needs. |
| [§II-G and Eq. (7), PDF pp. 6–7](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P02_Zafari_2019.pdf#page=6) | Identify which time intervals each device measures locally, why reply processing time must be accounted for, and which clock assumptions remain. Explain how adding a reply changes the hardware roles. |
| [Table III, PDF p. 10](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P02_Zafari_2019.pdf#page=10), Wi-Fi, Bluetooth, and UWB rows | Compare infrastructure needs, power, and deployment trade-offs. Treat the tabulated numbers as survey context. Use C3 for an actual robot comparison. |

**Your note** — Sketch robot → fixed receivers → estimator. Compare two measurement methods by stating what hardware, clock reference or calibration each needs. Use the P01 sketch for geometry.

## P09

**Deshmukh et al. (2025), _Advancing Indoor Positioning Systems: Innovations, Challenges, and Applications in Mobile Robotics_** · [Original PDF](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P09_Deshmukh_2025.pdf) · [DOI](https://doi.org/10.1017/S0263574725101872)

**30–40 minutes with notes.** Use this paper for benchmarks and research opportunities under changing conditions.

| Read | What it adds |
|---|---|
| [§2 and Table I, PDF pp. 4–5 (printed pp. 2713–2714)](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P09_Deshmukh_2025.pdf#page=4) | Distinguish accuracy, repeatability, reliability, and latency. The table’s thresholds are examples. Define the error window and timing events needed for our robot and display. |
| [§5.1 opening two paragraphs and the paragraph on future data and computing needs, PDF pp. 27–28 (printed pp. 2736–2737)](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P09_Deshmukh_2025.pdf#page=27) | Trace how interference and delayed paths can bias ranges or change fingerprints. Identify one proposed mitigation and the data or computing it needs. |
| [§5.2, PDF p. 28 (printed p. 2737)](../09_Reference_Library/Introduction_Evidence/01_Research_Papers/P09_Deshmukh_2025.pdf#page=28) | Convert changes in people, furniture, or obstructions into a repeatable test. Treat the proposed responses as ideas to verify against primary experiments. |

**Your note** — Choose a baseline and one change in the room. Name an outcome with units and explain how you would compare the runs. If you choose latency, specify the start and end events. Leave the technology comparison to P02.

## How to write the notes

For each paper, use 3–5 lines or one sketch with a caption. Answer the reading question, record an exact source location, and name one assumption or check to carry into a core experiment. Save notes in your [member workspace](../08_Team_Workspace/README.md). Each Level 2 paper has its own [detailed analysis file](../04_Research_Analysis/README.md).
