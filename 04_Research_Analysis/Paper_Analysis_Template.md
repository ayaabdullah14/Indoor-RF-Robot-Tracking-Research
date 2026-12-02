# Paper analysis template

Use this for the seven Level 2 experiments. For Level 1, use the [short foundational prompts](../01_Learning_and_Fundamentals/Foundational_Reading.md#how-to-write-the-notes) and the notes file in your member workspace.

- **Paper ID and citation** —
- **Official link, DOI and version read** —
- **Analyst, date and review status** —
- **Code or dataset inspected** —
- **Reproduction status** — Desk review / code inspected / replayed / physically reproduced / project validated. Select only the stages supported by a record.

## Research problem and objectives

Describe the operating environment, task, intended output and research question. Specify whether the target is stationary, moving in sampled steps, or tracked continuously.

## System architecture and hardware

Draw the signal-to-output path. Record transmitter/receiver roles, number and placement of anchors and antennas, synchronization reference, compute, power, network and visualization. Identify exact SDR models, firmware, software versions, and accessory requirements where stated.

## RF waveform and measurement extraction

Record center frequency, occupied bandwidth, modulation, preamble or training sequence, transmit power, sample and symbol rates, buffer assumptions, and gain mode. Trace IQ to detected frames, calibrated RSS, CSI, ToA, TDoA, range, or AoA. Record units, timestamp origin, and measurement uncertainty.

## Mathematical model and algorithm

Write the measurement equation, state vector, coordinate frame, nuisance variables and assumptions. Explain geometry and observability. Identify optimization objective, filter or smoother, initialization, update, rejection, fusion and recovery. Record which outputs depend on auxiliary sensors.

## Experiment and evidence

Describe the site, hardware configuration, trajectories, motion speed, LOS/NLOS, reference truth, training/test split, repeat count, comparison baseline, metric definition and computation. Give separate entries for physical observations, simulations and replay.

| Evidence ID | Published claim or value | Evidence type | Exact section, page, equation, figure or table | Conditions and units |
|---|---|---|---|---|
|  |  |  |  |  |

## Engineering problems and attempted solutions

| Problem observed | Root cause and strength of evidence | Attempted solution, including failure | Measured effect in the same setup | Remaining limitation |
|---|---|---|---|---|
|  |  |  |  |  |

## Project interpretation and proposed validation

Write your engineering inference separately from the authors' evidence. List what can be adapted to current hardware, what needs additional resources, instruments, or software, and what is unsuitable. Propose one baseline, one change, one controlled experiment, and a criterion for success or failure. Describe improvement hypotheses without assuming novelty.

## Evidence handoff

Link analyzed data or figures, note access/licensing constraints, and identify the decision this paper informs. Record the teammate review or discussion date in your individual analysis and link the finding in [Shared Findings](../08_Team_Workspace/Shared_Findings.md).
