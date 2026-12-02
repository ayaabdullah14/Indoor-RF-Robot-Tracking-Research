# Member 1 — SDR and Signal Processing

[Team Workspace](../README.md) · [Start Here](../../00_Start_Here/README.md) · [Group 1 reading guide](../../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md)

Trace a robot packet through SDR capture, detection and measurement. Separate carrier offset, sample timing, phase and host losses.

## Your seven required papers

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

| Day | Reading | Checkpoint |
|---|---|---|
| 1 | C1 and C3 | Draw a signal-to-map pipeline and note one variable that changes between experiments. |
| 2 | C2 and R1 | Identify where packet losses can occur. |
| 3 | R2 | Trace a Wi-Fi timing measurement. |
| 4 | R3 | Map frequency and phase calibration. |
| 5 | R4 | Compare geometry, bandwidth, and processing requirements. |
| 6 | Same-trace exercise and peer review | Compare a baseline and one change using a shared recording if available. Log any missing evidence. |
| 7 | Team design meeting | Share one result, one limitation, and one proposed test. |

## What to analyze

Draw the signal chain. Use R1 to propose logging for packet drops and R2–R4 to list the synchronization and calibration assumptions a bench trial should check. Include exact evidence locations and test conditions. Use the [full analysis template](../../04_Research_Analysis/Paper_Analysis_Template.md) for more detail.

## Progress checklist

- [ ] Finish the three shared analyses and compare the experiments.
- [ ] Finish the four specialist analyses and work one equation or algorithm example.
- [ ] Review evidence with a teammate and save your contribution in [Shared Findings](../Shared_Findings.md).

**Team contribution** — A signal-chain sketch and a bench-test proposal that records gain, sample rate, sequence gaps, overruns, frequency offset, and repeatability. Bring it to the Day 7 meeting with links to the analyses that support it.
