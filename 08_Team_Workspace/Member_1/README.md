# Member 1 — SDR and Signal Processing

[Team Workspace](../README.md) · [Start Here](../../00_Start_Here/README.md) · [Group 1 reading guide](../../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md)

Trace a robot packet through SDR capture, detection and measurement. Separate carrier offset, sample timing, phase and host losses.

## Level 1 — Three shared foundations

Use P02 to identify what the receiver can measure and what the clock and calibration must supply.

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
| [R1 · ADALM-PLUTO packet measurements](../../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r1) | Specialized | [Edit R1 analysis](Analyses/R1.md) |
| [R2 · Wi-Fi delay and multipath mitigation](../../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r2) | Specialized | [Edit R2 analysis](Analyses/R2.md) |
| [R3 · TyrLoc and switched-array angle estimation](../../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r3) | Specialized | [Edit R3 analysis](Analyses/R3.md) |
| [R4 · Narrowband tag and TDoA in a store](../../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r4) | Specialized | [Edit R4 analysis](Analyses/R4.md) |

## Weekly schedule

| Day | Reading and work | Checkpoint |
|---|---|---|
| 1 | P01, P02, then C1 | Sketch the measurement geometry and receiver chain. Note how C1 builds the radio map. |
| 2 | P09 and C3 | Explain what changes between fixed-point and moving trials and define one metric. |
| 3 | C2 and R1 | Check C2’s calibration assumptions. Trace packet capture and distinguish RF losses from host losses. |
| 4 | R2 | Trace a Wi-Fi timing measurement. |
| 5 | R3 | Map frequency and phase calibration. |
| 6 | R4, worked example, and peer review | Compare receiver geometry, bandwidth, and processing requirements. Use a common trace if one is ready. |
| 7 | Team design discussion | Share one result, one limitation, and one proposed test. |

See the [shared weekly plan](../Reading_Plan.md#time-budget) for reading times and when to extend the schedule.

## What to analyze

Use the detailed template for the seven Level 2 papers. The Level 1 notes are brief responses to the stated prompts.

Draw the signal chain. Use R1 to propose logging for packet drops and R2–R4 to list the synchronization and calibration assumptions a bench trial should check. Include exact evidence locations and test conditions. Use the [full analysis template](../../04_Research_Analysis/Paper_Analysis_Template.md) for more detail.

## Progress checklist

- [ ] Complete the three brief foundational notes.
- [ ] Finish the three shared analyses and compare the experiments.
- [ ] Finish the four specialist analyses and work one equation or algorithm example.
- [ ] Review evidence with a teammate and save your contribution in [Shared Findings](../Shared_Findings.md).

**Team contribution** — A signal-chain sketch and a bench-test proposal that records gain, sample rate, sequence gaps, overruns, frequency offset, and repeatability. Bring it to the Day 7 meeting with links to the analyses that support it.
