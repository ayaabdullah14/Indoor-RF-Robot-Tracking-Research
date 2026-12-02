# Design decisions and proposed system model

[Learning and fundamentals](../01_Learning_and_Fundamentals/README.md) · [Comparative evidence](../04_Research_Analysis/Systems_and_Comparative_Evidence.md) · [Reading plan](../08_Team_Workspace/Reading_Plan.md) · [Validation plan](../06_Experiments_and_Results/Validation_Plan.md)

## Engineering design decisions

1. Extract each claim with its paper ID, exact locator, units, topology, ground truth and conditions. Mark a root cause as an author interpretation when a controlled experiment did not isolate it.
2. Translate the claim into a design choice and a falsifiable assumption. An example is whether sample timing is stable enough to justify TDoA, including the cost of adding a receiver and a clock/reference path.
3. Specify a simple baseline, a development set and a held-out route or session. Select acceptance criteria before looking at the held-out result. If a gate changes, compare both error and availability.
4. Advance from link stability to observability, to replay against truth, then to live testing. Keep a lower-dimensional output available when measurements support only zone or constrained 1D.
5. Keep a decision record with owner, paper evidence, local `run_id`, metric and threshold, outcome, alternatives, and conditions for reconsideration. Mark decisions proposed, locally supported, or deferred.

| Starting decision | Evidence | Result that may change it |
|---|---|---|
| Log measurements and replay before choosing live transport | C3 web architecture, R4 preprocessing, and E3 repeatable benchmarks | A capture/processing/publish/render breakdown or data volumes that justify simpler or distributed processing. |
| Require independent measurements or a validated constrained map for reliable 2D | C1/C2 fingerprint evidence, R2 time geometry, T3 range plus motion | Held-out separability, geometry and uncertainty tests, and if needed timing/phase calibration. |
| Surface uncertainty, staleness, loss, and reacquisition in the display | T2 wheel slip, E2 moving failures, E4 NLOS, and Lin et al. reinitialization | Failure injection and physical dropout runs that separate missing RF, stale messages and wrong relock. |

## Proposed system model

The model is a testable architecture. The radio, waveform, number of anchors and estimation algorithm depend on the measurements obtained. Two stock Pluto units can establish one link if one is the robot transmitter and the other a fixed receiver. Verify onboard host and power, mount, antennas, laptop connectivity, and throughput before deploying the robot. A single range imposes a circle and one TDoA pair one hyperbolic constraint, subject to their measurement assumptions. A single bearing provides a direction from an anchor. Local 2D requires sufficient independent geometry or verified empirical/contextual constraints.

```mermaid
flowchart LR
    A[Robot RF beacon] --> B[Fixed receivers and detection]
    B --> C[Calibration and RF features]
    C --> D[Position or zone estimator]
    D --> E[Tracker and valid-state policy]
    E --> F[Server and live map]
    C --> G[Logs and replay]
    E --> G
    H[Independent ground truth] --> I[Evaluation]
    G --> I
    J[Optional motion sensors] --> E
```

The measurement record carries `run_id`, `robot_id`, `boot_id`, `seq`, `anchor_id`, `sample_index` or `capture_time`, `clock_domain`, `server_arrival_time`, `gain`, `measurement_type`, `unit`, `quality`, and `calibration_id`. The estimate carries `last_measurement_time`, `estimate_epoch`, `publish_time`, coordinate frame, confidence, and state. The map transforms metric coordinates using surveyed landmarks. Optional raw I/Q snapshots support debugging; use derived measurements for routine transport when it reduces load without removing needed evidence.

For an initial display, SSE can stream latest-state updates from server to browser; WebSocket is an option if bidirectional messages become necessary. Track network disconnect separately from RF silence. On reconnect show the latest valid state and its age. Log duplicates and out-of-order messages and avoid applying a measurement to a newer live state without an explicit out-of-sequence policy. [SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html) · [WebSocket](https://www.rfc-editor.org/rfc/rfc6455)

| Tracker state | Proposed behavior |
|---|---|
| `initializing` | Wait for recent, informative observations with adequate geometry or a separable zone. |
| `tracked` | Publish an accepted measurement-based estimate and its age and confidence. |
| `coasting` | Publish explicitly predicted motion while uncertainty and measurement age remain within development thresholds. |
| `lost` | Once thresholds are exceeded, display loss and retain the last accepted fix as historical context. |
| `reacquiring` | Confirm consistency of new measurements or reinitialize. Measure incorrect relock as a separate failure. |

Compute course only when estimated displacement exceeds uncertainty and publish an unavailable value at a stop. Reverse motion and in-place rotation should be in the test set. Physical heading requires an independent observable or a justified and validation-tested motion constraint. Evaluate yaw against a heading reference, such as calibrated markers in overhead video. [T4](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t4) · [Models](../01_Learning_and_Fundamentals/Scientific_and_Mathematical_Models.md#scientific-and-technical-foundations)

### Candidate configurations

| Option | Evidence support and dependencies | Test before making it V1 |
|---|---|---|
| A. One RF link with a constrained route or zone | TX plus one stock RX. Known route or empirically separable radio signatures. | Test overlap and repeatability on another day or orientation. Publish 1D/zone only where errors and coverage meet the use case. |
| B. Multichannel fingerprints | Frequency diversity using stock radios if switching is stable. Multi-anchor RSS requires additional transmit/receive resources and calibration. | Compare one and multiple features on the same trajectory, including retune time and out-of-map cases. Require held-out position/zone separability. |
| C. Geometric time or angle | ToA/TWR require RF timestamping and calibrated turnaround where applicable; TDoA requires independent synchronized receiver observations; AoA needs phase-coherent or calibrated switched channels and geometry. | Establish bench residuals, then confirm over-the-air accuracy, bias and observability. A one-link prototype can test a measurement before any 2D claim. |
| D. RF plus motion | An optional extension if odometry/IMU, time alignment and calibration are available. | Compare RF-only, motion-only and fusion. Include wheel slip or turning, outage, and heading/course separation. |

Compare A and B first when the stock pair is the only RF hardware. Treat C as a measurement experiment unless calibration and observable geometry have been demonstrated. Select D only after motion inputs have been measured and assessed. The final technology remains open.

The [validation plan](../06_Experiments_and_Results/Validation_Plan.md) defines the six planned experiments.

## Research gaps and improvement opportunities

| Hypothesis | Independent variable | Evidence that would justify a project claim |
|---|---|---|
| A small feature vector across frequencies separates indoor zones with one stock RX. | Frequency count on unchanged hardware, positions and motion. Record tuning delay and unknown outputs. | Matched held-out balanced accuracy, coverage and latency under stated room conditions. |
| Correlation or innovation quality reduces false position relock after blocked RF. | Add a documented gate to an otherwise identical estimator; test isolated loss and delay. | Lower false-relock frequency and P90 error with a measured recovery and coverage cost. |
| Better receiver placement or calibration coverage delivers more than a more complex estimator. | Fix estimator and change placement, then fix placement and change estimator. | Matched error/coverage estimates, setup time and hardware count on the same route. |
| Local feature extraction improves browser update age at an acceptable loss of diagnosability. | Compare raw I/Q transport and receiver-side features at the same acquisition and network load. | Timestamped stage distribution and measurement availability, including retained raw evidence. |

These are testable opportunities, with no presumption of novelty. Once the project selects a branch, review the nearest prior work again and state exactly which conditions a local improvement covers. A controlled replication and a reproducible comparison can be useful evidence even if the estimator uses standard components.
