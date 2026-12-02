# One-week research plan

[Member workspaces](README.md) · [Progress](Progress.md) · [Learning roadmap](../01_Learning_and_Fundamentals/README.md)

Each member has **ten assigned publications**. Level 1 adds three excerpt readings and three brief learning notes. Level 2 keeps seven experimental analyses. Use [Level 3](../09_Reference_Library/Supporting_Research.md) for specific technical questions as they arise.

| Owner | Assignment | Week output |
|---|---|---|
| All members · Level 1 | [P01](../01_Learning_and_Fundamentals/Foundational_Reading.md#p01), [P02](../01_Learning_and_Fundamentals/Foundational_Reading.md#p02), [P09](../01_Learning_and_Fundamentals/Foundational_Reading.md#p09) | Three notes on robot geometry and fusion, architecture and RF trade-offs, and evaluation under change. |
| All members · Level 2 | [C1](../02_Research_Papers/Group_0_Common.md#c1), [C3](../02_Research_Papers/Group_0_Common.md#c3), [C2](../02_Research_Papers/Group_0_Common.md#c2) | Compare the source of location information, receiver count, ground truth, and evidence of motion. |
| [Member 1](Member_1/README.md) · Level 2 | [R1–R4](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#reading-order) | Draw the transmit-to-receive chain and propose checks for packet loss, carrier frequency offset, and timing. |
| [Member 2](Member_2/README.md) · Level 2 | [T1–T4](../02_Research_Papers/Group_2_Localization_and_Tracking.md#reading-order) | Define measurement and motion models, a raw-versus-filtered comparison, and a direction-of-travel policy. |
| [Member 3](Member_3/README.md) · Level 2 | [E1–E4](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#reading-order) | Define held-out sessions, obstruction and motion tests, ground truth, latency, and recovery measures. |

## Time budget

- **Foundations: 90–120 minutes per person**, including the three notes. See the [excerpt guide](../01_Learning_and_Fundamentals/Foundational_Reading.md) for time by paper.
- **Experiments: 55–80 minutes per paper**, with 40–55 minutes for reading and 15–25 minutes for a first analysis. That is 6 hours 25 minutes to 9 hours 20 minutes for seven papers. Allow more time where equations or figures are difficult.
- **Worked example, peer review, and design discussion: 2½–3 hours.** Total is about **10½–14½ hours per person**. Optional references, replay setup, and new hardware setup are outside that estimate.

## Schedule

| Day | Required work | Checkpoint |
|---|---|---|
| 1 | P01, P02, then C1 | Sketch a measurement constraint and the receiver chain. Identify what C1 needs to build its radio map. |
| 2 | P09 and C3 | Compare fixed-point and moving trials. Define an outcome with units and its measurement conditions. |
| 3 | C2 and R1, T1, or E1 | Identify C2’s receiver and calibration assumptions. Record the measurement or baseline in your first specialist paper. |
| 4 | R2, T2, or E2 | Trace a timing correction, work through a filter update, or sketch a route with stops and changes in speed. |
| 5 | R3, T3, or E3 | Explain a phase or angle assumption, sketch single-anchor geometry, or define a fair test manifest and timestamps. |
| 6 | R4, T4, or E4, then a shared worked example and peer review | Compare a baseline with one change on a common trace if one is ready. If replay is ready, introduce a documented delay or dropout and record availability or recovery. A hand-worked example is sufficient for the learning exercise. Record missing experimental evidence. |
| 7 | Team design discussion | Check claims against exact source locations and write a short thematic synthesis. Record the preliminary model, the assumptions that could change it, and two validation tests. |

If you have less than about **11 focused hours**, or an analysis takes longer than planned, keep the excerpts and foundational notes. Use a second week for unfinished specialist analyses and the design discussion if needed. Defer optional replay setup or lab work when it would displace reading and analysis. Keep incomplete work pending.
