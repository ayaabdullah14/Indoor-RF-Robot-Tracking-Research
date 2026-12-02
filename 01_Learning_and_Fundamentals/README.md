# Learning and Fundamentals

[Start Here](../00_Start_Here/README.md) · [Assigned papers](../02_Research_Papers/README.md)

Use these six steps with your assigned reading. SDR means software-defined radio, a radio whose signal processing runs mainly in software. I/Q samples store two components of a radio signal so you can work with its strength and phase. Explain each concept in plain English, then work one example from the linked notes. Save the example and its assumptions in your paper analysis.

## Essential concepts

| Step | Learn and why it matters | Start with | See it applied |
|---|---|---|---|
| 1. RF and indoor propagation | Learn frequency, wavelength, bandwidth, and received power. Reflections and obstructions help explain why a nearby transmitter can give a weak reading. | [PySDR multipath fading](https://pysdr.org/content/multipath_fading) and the [received power model](Scientific_and_Mathematical_Models.md#state-and-rf-measurements). | [C1](../02_Research_Papers/Group_0_Common.md#c1), [E1](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e1) |
| 2. SDR and digital signal processing | Trace I/Q samples through a receiver. Learn sampling, packet preambles, and correlation so you can explain where a measurement comes from. | [PySDR sampling and I/Q](https://pysdr.org/content/sampling) and the [project RF and SDR notes](RF_and_SDR.md#rf-signal-design-and-measurement-extraction). | [R1](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r1), [R2](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r2) |
| 3. Localization measurements | Compare received power, fingerprints, travel time, time difference, and arrival angle. Check what needs a reference clock, multiple receivers, or calibration. | [State and RF measurements](Scientific_and_Mathematical_Models.md#state-and-rf-measurements) | [C1](../02_Research_Papers/Group_0_Common.md#c1), [C3](../02_Research_Papers/Group_0_Common.md#c3), [R4](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r4) |
| 4. Mathematical models and geometry | Write a state, measurement function, and source of error. Draw what one range or bearing constrains, then add an observation and check for ambiguity. | [Geometry and observability](Scientific_and_Mathematical_Models.md#optimization-geometry-and-observability) | [T3](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t3), [C2](../02_Research_Papers/Group_0_Common.md#c2) |
| 5. Localization algorithms | Compare nearest-fingerprint and geometric least-squares estimates. Learn how an outlier or a repeat visit can change the result. | [State and measurements](Scientific_and_Mathematical_Models.md#state-and-rf-measurements) and the [geometry example](Scientific_and_Mathematical_Models.md#optimization-geometry-and-observability). | [C1](../02_Research_Papers/Group_0_Common.md#c1), [C3](../02_Research_Papers/Group_0_Common.md#c3) |
| 6. Tracking and sensor fusion | Predict motion, correct the estimate when readings arrive, and account for gaps. Compare direction of travel with body heading and learn what wheel odometry contributes. | [Tracking, fusion, and smoothing](Scientific_and_Mathematical_Models.md#tracking-fusion-and-smoothing) | [T1](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t1), [T2](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t2), [T4](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t4) |

## Go deeper when your papers need it

Use the [optional references](../09_Reference_Library/Supporting_Research.md#engineering-questions-and-focused-references) for worked examples of I/Q capture and packet detection. Read [synchronization and calibration](RF_and_SDR.md#synchronization-and-calibration) to diagnose clock or phase errors. Implementation details of channel charting, coherent antenna arrays, and batch smoothing are specialist topics. Everyone should still read the assigned parts of each required paper.

**Output** — Explain one measurement and work an example that connects it to an estimate or design limit. Save it in a paper analysis, then continue to the [group reading guides](../02_Research_Papers/README.md).
