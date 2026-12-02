# Member 3 — Experiments and Evaluation

[Team Workspace](../README.md) · [Start Here](../../00_Start_Here/README.md) · [Group 3 reading guide](../../02_Research_Papers/Group_3_Experiments_and_Evaluation.md)

Design repeatable static and moving trials. Choose independent ground truth and measure error, availability, delay, and recovery.

## Level 1 — Three shared foundations

Use P09 to define a metric, a ground-truth source, and a test condition that changes during a run.

- [P01 — Robot geometry and fusion](../../01_Learning_and_Fundamentals/Foundational_Reading.md#p01)
- [P02 — Architecture and RF measurement trade-offs](../../01_Learning_and_Fundamentals/Foundational_Reading.md#p02)
- [P09 — Metrics and changing conditions](../../01_Learning_and_Fundamentals/Foundational_Reading.md#p09)

Read the assigned excerpts and save three short answers in [your foundational notes](Foundational_Notes.md).

## Level 2 — Seven experimental papers

Open each paper guide for its PDF, assigned sections, and reading question. Save your work in the matching analysis file.

| Paper guide | Assignment | Your analysis |
|---|---|---|
| [C1 · GROF and USRP fingerprinting](../../02_Research_Papers/Group_0_Common.md#c1) | Shared | [Edit C1 analysis](Analyses/C1.md) |
| [C3 · BLE, Wi-Fi, and UWB robot tests](../../02_Research_Papers/Group_0_Common.md#c3) | Shared | [Edit C3 analysis](Analyses/C3.md) |
| [C2 · Distributed MIMO channel charting](../../02_Research_Papers/Group_0_Common.md#c2) | Shared | [Edit C2 analysis](Analyses/C2.md) |
| [E1 · Bluetooth tracking with obstructions](../../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e1) | Specialized | [Edit E1 analysis](Analyses/E1.md) |
| [E2 · Wi-Fi localization and robot navigation](../../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e2) | Specialized | [Edit E2 analysis](Analyses/E2.md) |
| [E3 · EVARILOS benchmarking platform](../../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e3) | Specialized | [Edit E3 analysis](Analyses/E3.md) |
| [E4 · UTIL UWB trajectory dataset](../../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e4) | Specialized | [Edit E4 analysis](Analyses/E4.md) |

## Weekly schedule

| Day | Reading and work | Checkpoint |
|---|---|---|
| 1 | P01, P02, then C1 | Sketch the measurement geometry and receiver chain. Note how C1 builds the radio map. |
| 2 | P09 and C3 | Explain what changes between fixed-point and moving trials and define one metric. |
| 3 | C2 and E1 | Check C2’s calibration assumptions. Check how receiver count affects evaluation. |
| 4 | E2 | Sketch a route with stops and speed changes. |
| 5 | E3 | Define the test manifest and pipeline timestamps. |
| 6 | E4, worked example, and peer review | Choose unobstructed and obstructed dataset traces. Use a common trace if one is ready. |
| 7 | Team design discussion | Share one result, one limitation, and one proposed test. |

See the [shared weekly plan](../Reading_Plan.md#time-budget) for reading times and when to extend the schedule.

## What to analyze

Use the detailed template for the seven Level 2 papers. The Level 1 notes are brief responses to the stated prompts.

Sketch routes with changes in speed, turns, and stops. Specify clear and obstructed signal paths, a held-out session, clock alignment, and what to log when the signal drops. Include exact evidence locations and test conditions. Use the [full analysis template](../../04_Research_Analysis/Paper_Analysis_Template.md) for more detail.

## Progress checklist

- [ ] Complete the three brief foundational notes.
- [ ] Finish the three shared analyses and compare the experiments.
- [ ] Finish the four specialist analyses and work one equation or algorithm example.
- [ ] Review evidence with a teammate and save your contribution in [Shared Findings](../Shared_Findings.md).

**Team contribution** — A test manifest with motion and obstruction conditions, ground truth, metrics and a plan for replay, dropout, and browser latency. Bring it to the Day 7 meeting with links to the analyses that support it.
