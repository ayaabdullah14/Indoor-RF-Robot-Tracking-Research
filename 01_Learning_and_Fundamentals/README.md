# Learning and Fundamentals

[Start Here](../00_Start_Here/README.md) · [Assigned papers](../02_Research_Papers/README.md) · [Weekly plan](../08_Team_Workspace/Reading_Plan.md)

Use the learning sequence alongside your [three foundational excerpts](Foundational_Reading.md) and seven assigned experiments. SDR means software-defined radio. I/Q samples record two components of a signal so software can measure its strength and phase. Work one example that connects a measurement to an estimate or a design limit.

## Essential concepts

| Stage | Required reading | Learning objective and output |
|---|---|---|
| 1. Indoor localization and RF fundamentals | [P01 §1 and Fig. 3](Foundational_Reading.md#p01) | Explain how attenuation and reflections affect radio measurements, and sketch where a robot could be given one range. |
| 2. Technologies and measurement methods | [P02 §I definitions, §§II-A–C and II-G selections, and Table III](Foundational_Reading.md#p02) | Describe the monitor-side architecture and compare two measurement choices in terms of hardware, clocks, calibration, and reference measurements. Save the comparison in your P02 note. |
| 3. Mathematical models and algorithms | [P01 Eq. (4) and §3.2](Foundational_Reading.md#p01), then the [project measurement and motion models](Scientific_and_Mathematical_Models.md#state-and-rf-measurements) | Write a measurement equation with units. Use the [geometry example](Scientific_and_Mathematical_Models.md#optimization-geometry-and-observability) or [tracking update](Scientific_and_Mathematical_Models.md#tracking-fusion-and-smoothing) to explain what one more anchor or a motion sensor contributes. Include an assumption and a failure case. |
| 4. Actual experimental systems | Selected methods and setup sections for [C1, C3, and C2](../02_Research_Papers/Group_0_Common.md#reading-order) and [your specialist group](../02_Research_Papers/README.md#level-2--core-experimental-research) | Trace a real signal from the transmitter through capture and processing to the estimate. Sketch the equipment, geometry, and data flow. |
| 5. Engineering problems and solutions | [P09 §§5.1–5.2 selections](Foundational_Reading.md#p09), assigned experimental results, and the [problem matrix](../04_Research_Analysis/Systems_and_Comparative_Evidence.md#problems-root-causes-solutions-and-limitations) | Explain one measurement failure, what the authors tried, and the evidence for the result. Turn a limitation into a proposed test and save it in your P09 note or an experimental analysis. |
| 6. Comparing approaches | [P09 §2 and Table I](Foundational_Reading.md#p09) and the relevant [comparative analysis](../04_Research_Analysis/Systems_and_Comparative_Evidence.md#cross-paper-comparative-analysis) | Compare two systems with named metrics, units, ground truth, and conditions. Record what would have to be held fixed for a fair comparison. |
| 7. Preliminary design | [Engineering design decisions](../05_Our_System_Design/Design_and_Model.md#engineering-design-decisions) and the relevant rows of the [validation plan](../06_Experiments_and_Results/Validation_Plan.md#experimental-validation-and-evaluation) | Record a provisional system model, one simpler baseline, and a way to test an assumption, with a metric and criterion for changing the design. |

## Where the experiments use these concepts

- [C1](../02_Research_Papers/Group_0_Common.md#c1) and [C3](../02_Research_Papers/Group_0_Common.md#c3) show fingerprints and geometric estimates. [R4](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r4) adds synchronized time differences.
- [C2](../02_Research_Papers/Group_0_Common.md#c2) and [T3](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t3) show why the constraints and the motion history matter to the geometry.
- [T1](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t1), [T2](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t2), and [T4](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t4) connect position fixes to filtering, odometry, direction of travel, and smoothing.

## Go deeper when your papers need it

| Topic | Resource and when to use it |
|---|---|
| Indoor propagation and received power | [PySDR multipath fading](https://pysdr.org/content/multipath_fading) and the [received-power model](Scientific_and_Mathematical_Models.md#state-and-rf-measurements) for interpreting C1 or E1. |
| SDR and digital signal processing | [PySDR sampling and I/Q](https://pysdr.org/content/sampling) and the [project RF and SDR notes](RF_and_SDR.md#rf-signal-design-and-measurement-extraction) for sampling, packet preambles, and correlation in R1 and R2. |
| Clocks and hardware | [SDR hardware](RF_and_SDR.md#sdr-hardware-and-implementation) and [synchronization and calibration](RF_and_SDR.md#synchronization-and-calibration) for diagnosing time or phase errors in R2–R4. |
| Advanced estimators | Use the [supporting references](../09_Reference_Library/Supporting_Research.md#engineering-questions-and-focused-references) for channel charting, coherent arrays, or smoothing after reading the required excerpts of your experimental assignments. |

Continue to the [group reading guides](../02_Research_Papers/README.md) and save your notes and analyses in [your member workspace](../08_Team_Workspace/README.md).
