# Validation plan

[Experiment workspace](README.md) · [Proposed system model](../05_Our_System_Design/Design_and_Model.md#proposed-system-model)

## Experimental validation and evaluation

Start with a short, recorded RF link or published trace and compare one baseline against one change. Keep a dated manifest of code, firmware, radios, antenna/power settings, clocks, route, speed, environment, and raw or derived data. For live motion, use a separate calibration session and a held-out session. A calibrated overhead camera or motion reference can provide independent truth; verify alignment and record its uncertainty. With periodic truth, report only at truth timestamps or explicitly justify interpolation.

| Experiment | Controlled comparison | Result and gate |
|---|---|---|
| V1. Detection and buffer | Record sequenced packets and a no-transmission capture. Sweep one variable at a time such as gain, `Fs`, or buffer, including cold and warm starts. | PRR, false detections, overflow, clipping, CFO and host processing. Attribute losses with evidence, and retain an unknown category. |
| V2. Separability and geometry | Test known points and route, LOS/NLOS and robot orientation. Leave out one spatial block and a complete session. Compare single/multiple features and one explicit baseline. | P50/P90 error and valid coverage, or zone confusion and rejection. Check rank/geometry before a geometric 2D claim. |
| V3. Time/angle calibration, conditional | Use attenuated cable delays or a reference signal/angle, then OTA validation. Repeat after retune, gain changes, or restart. | Bias, spread, drift and ambiguity. Advance only if the measurement fits the error budget and known geometry. |
| V4. Motion and fusion | Same trace and ground truth for raw, filtered and optional fused estimates, with turns, stops, reverse, in-place rotation, and two speeds. | Error distribution, lag, track gaps and valid coverage. Evaluate course only during measurable displacement and yaw against independent heading truth. |
| V5. Dropout and recovery | Replay an intentional gap and delay, then isolate a physical blocker from a network reconnect. Compare last valid, bounded prediction and reinitialization. | Measure gap end to first valid frame and to first valid position fix, within-time recovery and false relock. Record failed recovery trials and user-visible loss state. |
| V6. End-to-end display | Log capture, feature, estimate, publish and browser render with synchronized clocks or a common event and clock uncertainty. Compare replay with live. | P50/P95 latency, age, jitter, accepted update rate and time to reconnect. Determine if the display budget remains valid under load. |

Set targets from the smallest useful zone/route scale and maximum speed before held-out testing. Allocate error between estimator error and display staleness. A 0.30 m staleness allowance at 0.60 m/s permits 0.50 s from measurement to display before counting other error sources. Report per-run summaries and distributions, valid coverage, uncertainty and exclusion rules. Compare runs under common conditions and disclose where ground truth is intermittent or a state was prediction-only.

At the end of the first week, deliver verified literature claims, a comparison matrix, one measurement or replay log if available, and a decision about which hypothesis the next experiment tests. All V1–V6 experiments are planned until a run and result are linked.
