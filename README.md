# Indoor RF Robot Tracking System

This repository is the scientific and engineering knowledge base for a three-student computer engineering graduation project. The proposed system receives RF transmissions from a mobile robot at fixed receivers, estimates its position, direction of motion, and trajectory, and displays timestamped results on an indoor map.

**Current phase** · Research and preliminary design. The final RF technology, receiver topology, waveform, localization model, tracking algorithm, and web stack are open decisions. Two standard ADALM-PLUTO units, two Windows laptops, and GNU Radio are available for initial investigation.

## Start here

| Need | Go to |
|---|---|
| Navigate papers, evidence, project resources, and historic work | [Research index](Research_Index.md) |
| Look up canonical IDs, DOI, access terms, and source paths | [Research inventory](Research_Inventory.csv) |
| Read, analyze, and share the 15 required papers | [One-week schedule](planning/reading-plan.md) · [Team progress](planning/progress.md) |
| Understand what experiments actually demonstrated | [Systems, comparative evidence, and limitations](engineering/systems-and-evidence.md) |
| Work through the equations and radio design | [Scientific foundations and models](engineering/foundations-and-models.md) · [RF and SDR engineering](engineering/rf-and-sdr.md) |
| Move from evidence to a testable design | [Engineering design and validation](engineering/design-and-validation.md) |
| Find code, datasets, and supporting references | [Practical resources](research/practical-resources.md) · [Supporting library](research/supporting.md) |
| Record a claim or assess a paper | [Paper analysis template](templates/paper-analysis.md) |
| Check source rights and repository verification | [PDF provenance](research/papers/README.md) · [Repository update verification](Repository_Update_Verification.md) |

## Core research

| Group | Papers | Responsibility |
|---|---|---|
| [Group 0 — Common Research](research/core/common.md) | C1–C3 | All members |
| [Group 1 — SDR, Signal Processing and Calibration](research/core/sdr-signal-processing-calibration.md) | R1–R4 | Member 1 |
| [Group 2 — Localization, Tracking and Sensor Fusion](research/core/localization-tracking-sensor-fusion.md) | T1–T4 | Member 2 |
| [Group 3 — Experimental Systems, Challenges and Evaluation](research/core/experimental-systems-evaluation.md) | E1–E4 | Member 3 |

The plan uses original studies to distinguish robot motion from point localization, timing precision from position accuracy, and estimated course from physical robot heading. Published measurements, simulations, engineering hypotheses, and proposed tests retain their own evidence labels.

## Research deliverables and development roadmap

1. **Review and comparison.** Complete the reading tracker, a critical literature review, the cross-paper comparison, and the problem–root cause–solution–limitation matrix. Record source locations for material claims.
2. **Measurement and observability.** Document the available hardware and collect a trace or replay a published one. Verify detection and measurement repeatability before treating an observation as range, bearing, or position.
3. **Preliminary system model.** Compare hardware-feasible baselines on a shared, held-out route. Record each proposed decision, its assumptions, and the condition that would change it.
4. **Tracking and map integration.** Use recorded measurements to test valid, predicted, and lost states. Advance to a live link after checking timestamps, acquisition-to-display latency, and recovery.
5. **Experimental validation.** Test independently referenced positions and trajectories, changes in speed and direction, signal obstruction, and network interruptions. Use measured results to refine the system.

## Earlier research and academic writing

The introduction evidence package remains available in its original paths. Start with the [earlier passage guide](Essential_Reading_Plan.md), the [writing blueprint](Introduction_Writing_Blueprint.docx), or the [evidence matrix](Evidence_Matrix.xlsx). The [research index](Research_Index.md#historic-evidence-and-writing) maps their supporting materials. A PDF reader may open a page link at the cover. Use the page number and evidence ID shown in the guide to find the highlight.

This GitHub repository is public. Source PDFs retain their individual copyright and licensing terms. Use the source and license in [PDF provenance](research/papers/README.md) before redistributing a copy.
