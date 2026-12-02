# One-week research plan

[Research index](../09_Reference_Library/Research_Index.md) · [Progress tracker](Progress.md) · [Engineering knowledge base](../01_Learning_and_Fundamentals/README.md)

Each member reads three shared and four specialized papers. Required sections and the expected learning outcome appear in each paper record. Budget approximately **6 hours 20 minutes to 8 hours 30 minutes per person for reading**, plus four to five hours for an equation exercise, recording or replay, and review. The [supporting library](../09_Reference_Library/Supporting_Research.md) and [practical resources](../03_Existing_Systems_and_Projects/Practical_Resources.md) are optional. Use them when a design decision needs more evidence.

| Owner | Required readings | Week output |
|---|---|---|
| All members | [C1](../02_Research_Papers/Group_0_Common.md#c1), [C2](../02_Research_Papers/Group_0_Common.md#c2), [C3](../02_Research_Papers/Group_0_Common.md#c3) | Compare the source of location information, number of receivers, truth method, and evidence of motion. |
| [Member 1](Member_1/README.md) | [R1](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r1), [R2](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r2), [R3](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r3), [R4](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r4) | Draw the TX/RX chain and propose a link check with packet loss, CFO, and sample-time instrumentation. |
| [Member 2](Member_2/README.md) | [T1](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t1), [T2](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t2), [T3](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t3), [T4](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t4) | Define measurement and motion models. Design a reportable raw-versus-filtered comparison and a valid course/heading policy. |
| [Member 3](Member_3/README.md) | [E1](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e1), [E2](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e2), [E3](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e3), [E4](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e4) | Define held-out sessions, obstruction and motion tests, ground truth, latency, and recovery measures. |

| Day | Reading and work | Checkpoint |
|---|---|---|
| 1 | Everyone reads C1 and C3 | Draw packet-to-map architecture. Record where each comparison changes more than one experimental variable. |
| 2 | Everyone reads C2; members read R1, T1, and E1 respectively | Derive RSS or position measurement models. Capture a short trace when hardware is available. Identify the effect of receiver count. |
| 3 | R2, T2, E2 | Work one time-offset example and one irregular-time filter update. Design a route with speed changes and missing RF observations. |
| 4 | R3, T3, E3 | Work one phase/angle example, sketch one-anchor observability, and assign timestamps along the display pipeline. |
| 5 | R4, T4, E4 | Define an anchor-removal or obstruction ablation and distinguish causal tracking from smoothing. |
| 6 | Shared replay and peer check | Compare a raw observation or simple baseline against one estimator using the same trace. Insert a documented delay or dropout. Log availability and recovery if an appropriate trace is available. |
| 7 | Design decision meeting | Review evidence cards, write a thematic literature synthesis, and choose two discriminating tests. Record the leading baseline and conditions for changing it before V1. |

For each paper, use the analysis file in your member workspace. Bring one exact evidence locator, one observed limitation, one statement of applicability, and one proposed test to the team discussion.
