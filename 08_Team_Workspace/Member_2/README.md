# Member 2 — Localization and Tracking

[Team Workspace](../README.md) · [Start Here](../../00_Start_Here/README.md) · [Group 2 reading guide](../../02_Research_Papers/Group_2_Localization_and_Tracking.md)

Turn RF readings into measurement equations. Explain position ambiguity, prediction and correction, the role of odometry, and the difference between direction of travel and body heading.

## Your seven required papers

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

| Day | Reading | Checkpoint |
|---|---|---|
| 1 | C1 and C3 | Draw a signal-to-map pipeline and note one variable that changes between experiments. |
| 2 | C2 and T1 | Compare raw and filtered measurements. |
| 3 | T2 | Work an irregular-time filter update. |
| 4 | T3 | Sketch single-anchor motion constraints. |
| 5 | T4 | Compare online estimates with smoothing. |
| 6 | Same-trace exercise and peer review | Compare a baseline and one change using a shared recording if available. Log any missing evidence. |
| 7 | Team design meeting | Share one result, one limitation, and one proposed test. |

## What to analyze

Write a measurement and motion equation with units. Plan a raw RF versus tracker comparison using the same trace. Describe what happens when RF falls silent or the robot stops. Include exact evidence locations and test conditions. Use the [full analysis template](../../04_Research_Analysis/Paper_Analysis_Template.md) for more detail.

## Progress checklist

- [ ] Finish the three shared analyses and compare the experiments.
- [ ] Finish the four specialist analyses and work one equation or algorithm example.
- [ ] Review evidence with a teammate and save your contribution in [Shared Findings](../Shared_Findings.md).

**Team contribution** — A measurement and motion model, a raw-versus-tracked comparison plan, and a rule for marking direction of travel unavailable. Bring it to the Day 7 meeting with links to the analyses that support it.
