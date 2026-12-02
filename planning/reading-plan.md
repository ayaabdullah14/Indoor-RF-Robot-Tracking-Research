# One-week research plan

[Research index](../Research_Index.md) · [Progress tracker](progress.md) · [Engineering knowledge base](../engineering/README.md)

Each member reads three shared and four specialized papers. Required sections and the expected learning outcome appear in each paper record. Budget approximately **6 hours 20 minutes to 8 hours 30 minutes per person for reading**, plus four to five hours for an equation exercise, recording or replay, and review. The [supporting library](../research/supporting.md) and [practical resources](../research/practical-resources.md) are optional. Use them when a design decision needs more evidence.

| Owner | Required readings | Week output |
|---|---|---|
| All members | [C1](../research/core/common.md#c1), [C2](../research/core/common.md#c2), [C3](../research/core/common.md#c3) | Compare the source of location information, number of receivers, truth method, and evidence of motion. |
| Member 1 | [R1](../research/core/sdr-signal-processing-calibration.md#r1), [R2](../research/core/sdr-signal-processing-calibration.md#r2), [R3](../research/core/sdr-signal-processing-calibration.md#r3), [R4](../research/core/sdr-signal-processing-calibration.md#r4) | Draw the TX/RX chain and propose a link check with packet loss, CFO, and sample-time instrumentation. |
| Member 2 | [T1](../research/core/localization-tracking-sensor-fusion.md#t1), [T2](../research/core/localization-tracking-sensor-fusion.md#t2), [T3](../research/core/localization-tracking-sensor-fusion.md#t3), [T4](../research/core/localization-tracking-sensor-fusion.md#t4) | Define measurement and motion models. Design a reportable raw-versus-filtered comparison and a valid course/heading policy. |
| Member 3 | [E1](../research/core/experimental-systems-evaluation.md#e1), [E2](../research/core/experimental-systems-evaluation.md#e2), [E3](../research/core/experimental-systems-evaluation.md#e3), [E4](../research/core/experimental-systems-evaluation.md#e4) | Define held-out sessions, obstruction and motion tests, ground truth, latency, and recovery measures. |

| Day | Reading and work | Checkpoint |
|---|---|---|
| 1 | Everyone reads C1 and C3 | Draw packet-to-map architecture. Record where each comparison changes more than one experimental variable. |
| 2 | Everyone reads C2; members read R1, T1, and E1 respectively | Derive RSS or position measurement models. Capture a short trace when hardware is available. Identify the effect of receiver count. |
| 3 | R2, T2, E2 | Work one time-offset example and one irregular-time filter update. Design a route with speed changes and missing RF observations. |
| 4 | R3, T3, E3 | Work one phase/angle example, sketch one-anchor observability, and assign timestamps along the display pipeline. |
| 5 | R4, T4, E4 | Define an anchor-removal or obstruction ablation and distinguish causal tracking from smoothing. |
| 6 | Shared replay and peer check | Compare a raw observation or simple baseline against one estimator using the same trace. Insert a documented delay or dropout. Log availability and recovery if an appropriate trace is available. |
| 7 | Design decision meeting | Review evidence cards, write a thematic literature synthesis, and choose two discriminating tests. Record the leading baseline and conditions for changing it before V1. |

For each paper, complete an analysis from the [template](../templates/paper-analysis.md). Bring one exact evidence locator, one observed limitation, one statement of applicability, and one proposed test to the team discussion.
