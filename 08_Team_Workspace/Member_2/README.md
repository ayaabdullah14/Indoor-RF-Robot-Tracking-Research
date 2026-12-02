# Member 2 — Localization and Tracking

[Team Workspace](../README.md) · [Start Here](../../00_Start_Here/README.md) · [Group 2 reading guide](../../02_Research_Papers/Group_2_Localization_and_Tracking.md)

Turn RF readings into measurement equations. Explain position ambiguity, prediction and correction, the role of odometry, and the difference between direction of travel and body heading.

## Level 1 — Three shared foundations

Use P01 to explain what one RF reading constrains and how a motion sensor changes the estimate.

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
| [T1 · RF robot trajectory filtering](../../02_Research_Papers/Group_2_Localization_and_Tracking.md#t1) | Specialized | [Edit T1 analysis](Analyses/T1.md) |
| [T2 · Zigbee and odometry fusion](../../02_Research_Papers/Group_2_Localization_and_Tracking.md#t2) | Specialized | [Edit T2 analysis](Analyses/T2.md) |
| [T3 · Single-anchor UWB and optimization](../../02_Research_Papers/Group_2_Localization_and_Tracking.md#t3) | Specialized | [Edit T3 analysis](Analyses/T3.md) |
| [T4 · RFID localization and smoothing](../../02_Research_Papers/Group_2_Localization_and_Tracking.md#t4) | Specialized | [Edit T4 analysis](Analyses/T4.md) |

## Weekly schedule

| Day | Reading and work | Checkpoint |
|---|---|---|
| 1 | P01, P02, then C1 | Sketch the measurement geometry and receiver chain. Note how C1 builds the radio map. |
| 2 | P09 and C3 | Explain what changes between fixed-point and moving trials and define one metric. |
| 3 | C2 and T1 | Check C2’s calibration assumptions. Compare raw and filtered measurements. |
| 4 | T2 | Work an irregular-time filter update. |
| 5 | T3 | Sketch single-anchor constraints and ambiguity. |
| 6 | T4, worked example, and peer review | Compare causal estimates with smoothing. Use a common trace if one is ready. |
| 7 | Team design discussion | Share one result, one limitation, and one proposed test. |

See the [shared weekly plan](../Reading_Plan.md#time-budget) for reading times and when to extend the schedule.

## What to analyze

Use the detailed template for the seven Level 2 papers. The Level 1 notes are brief responses to the stated prompts.

Write a measurement and motion equation with units. Plan a raw RF versus tracker comparison using the same trace. Describe what happens when RF falls silent or the robot stops. Include exact evidence locations and test conditions. Use the [full analysis template](../../04_Research_Analysis/Paper_Analysis_Template.md) for more detail.

## Progress checklist

- [ ] Complete the three brief foundational notes.
- [ ] Finish the three shared analyses and compare the experiments.
- [ ] Finish the four specialist analyses and work one equation or algorithm example.
- [ ] Review evidence with a teammate and save your contribution in [Shared Findings](../Shared_Findings.md).

**Team contribution** — A measurement and motion model, a raw-versus-tracked comparison plan, and a rule for marking direction of travel unavailable. Bring it to the Day 7 meeting with links to the analyses that support it.
