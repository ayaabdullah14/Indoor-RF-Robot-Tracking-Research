# Scientific foundations and mathematical models

[Engineering knowledge base](README.md) · [RF signal design](RF_and_SDR.md) · [System model and tests](../05_Our_System_Design/Design_and_Model.md)

## Scientific and technical foundations

Identify the output before choosing a measurement. A fixed receiver can detect a transmission, measure a feature, or support a position constraint. A geometric solution needs independent constraints or a verified map/motion restriction. A fingerprint matches measured features to an empirical radio map and needs a test of separability across sessions. A zone classifier should expose uncertainty or an unknown state. See [C1](../02_Research_Papers/Group_0_Common.md#c1), [C2](../02_Research_Papers/Group_0_Common.md#c2), and the [supporting propagation sources](../09_Reference_Library/Supporting_Research.md).

- **Point position** describes a location in a common map frame. **Trajectory** describes a time-ordered sequence with uncertainty and availability. Evaluate held-out points and actual trajectories separately.
- **Course over ground** is `atan2(v_y, v_x)` when the displacement is large relative to measurement uncertainty. At low speed use an unavailable value. Estimate course on a documented time window and account for its lag.
- **Body heading** is yaw in the map frame. Reverse motion and turning in place show why body heading and course differ. An independent measurement or validated motion model must support heading. A single receiver's bearing describes the line from the receiver to the target. See [T4](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t4).

## Mathematical models and algorithms

### State and RF measurements

For motion in a plane use a provisional state `x = [p_x, p_y, v_x, v_y]^T`. Expand it with yaw or sensor bias only where observations and motion make that state identifiable. Write `z = h(x) + b + ε` for each sensor. Here `b` is a systematic offset estimated through calibration or modeling, and `ε` is random error. Record coordinate system, units, capture time, and clock domain.

| Observable | Model and prerequisites | Reading and independent exercise |
|---|---|---|
| RSS/RSSI | `P(d) = P0 − 10 n log10(d/d0) + b + ε`. Fit `P0` and `n` under known gain, geometry, and orientation. Calibrate relative IQ power to report dBm. | [C1 §4.2](../02_Research_Papers/Group_0_Common.md#c1) and [T2](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t2). With `n = 2`, a 6 dB drop is almost a doubling of inferred range; use an in-place rotation to see whether the antenna can create the same drop. |
| Fingerprint | `f = [P1, …, PM]` across anchors and/or frequencies. Use nearest neighbor or a centroid with a documented distance function and rejection threshold. | [C1 §§3–4](../02_Research_Papers/Group_0_Common.md#c1) and [OpenCSI §§V-B–C](https://arxiv.org/html/2104.07963). Compare feature overlap for two positions across days and keep a geographic block outside training. |
| ToA or TWR | For one-way ToA, the propagation term is `d/c`; the unknown transmit epoch and clocks must be known or resolved. Approximate TWR `d ≈ c (T_round − T_reply)/2` needs compatible time units, calibrated turnaround, and treatment of oscillator offset. | [C3 §4.2](../02_Research_Papers/Group_0_Common.md#c3), [T3](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t3). Test more than one known delay before translating repeated precision into a range accuracy claim. |
| TDoA | `c(z_i − z_0) = ‖p − a_i‖ − ‖p − a_0‖ + c(δ_i − δ_0) + ε_i`, with `z, δ` in seconds and `ε_i` in metres. The common transmit epoch cancels; relative receiver offsets remain. One differential measurement is one hyperbolic constraint. | [R2 §§2–3](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r2), [R4 §4.2](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r4), [E4](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e4). A 10 ns timing error is about 3 m of range-difference error before geometry. |
| AoA | For a calibrated array, `Δφ ≈ (2πd/λ) sin θ + φ_cal (mod 2π)` under a stated antenna order and angle convention. A single angle is a bearing constraint. | [R3 Eq. (9), Fig. 8](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r3). Check ambiguity with two angles and compare a single bearing with two nonparallel bearings. |

### Optimization, geometry, and observability

Use a grid search, nearest-neighbor baseline, or least squares appropriate to the observable. A weighted position estimate minimizes `(z − h(p))^T R^-1 (z − h(p))`, where `R` models measurement uncertainty. A shared TDoA reference can correlate errors. Document diagonal approximations to `R`, compare a robust loss such as Huber against a plain baseline, and use a held-out dataset for evaluation. Check the Jacobian `J = ∂h/∂p` at several map points. A full-rank local Jacobian supports local observability. Poor conditioning and multiple solutions can persist. An uncertain hardware offset introduces another parameter.

For anchors `(0,0)` and `(6,0)`, the two ideal ranges `5 m` yield `(3,4)` and `(3,−4)`. Add an independent measurement, feasible-area constraint, or justified motion history to disambiguate. Multiple independent TDoA constraints, multiple bearings, or bearing plus range are different ways to add geometry. [R2 §3.2](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r2) uses iterative position fitting, and [T3](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t3) uses range and odometry factors over motion for initialization and trust-region optimization. Compare initial position and tracking errors separately.

### Tracking, fusion, and smoothing

Use actual capture intervals `Δt`. For constant velocity with independent interval acceleration noise, one candidate is:

```text
F = [[I, Δt I], [0, I]]
G = [[(Δt²/2) I], [Δt I]],    Q = G Σ_a Gᵀ
x⁻ = F x,    P⁻ = F P Fᵀ + Q
ν = z − h(x⁻),    S = H P⁻ Hᵀ + R
K = P⁻ Hᵀ S⁻¹,    x⁺ = x⁻ + K ν
```

For direct position `H = [I, 0]`; use a tested covariance update, for example Joseph form. For nonlinear ranges or bearings evaluate the measurement Jacobian around the predicted state in an EKF. Choose `Q`, `R` and any innovation threshold `νᵀ S⁻¹ ν` from development evidence and measure false rejection. Distinguish absent, rejected, late, and accepted observations. Prediction-only updates increase uncertainty.

- Compare last-valid and constant-velocity estimates on one trace before a higher-complexity filter. Use a turn, stop, varying speed, missing observation, and late observation. See [T1](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t1).
- Compare RF-only, wheel/IMU-only, and fusion on the same route. Wheel slips and yaw drift change which observation deserves weight. See [T2](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t2) and [T3](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t3).
- Monte Carlo localization maintains multiple hypotheses using a map and likelihood; monitor particle count and compute. Fixed-lag smoothing estimates an earlier state using later measurements and adds a lag to delivery. Keep the trajectory timestamp and delivery timestamp. See [E2](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e2) and [T4](../02_Research_Papers/Group_2_Localization_and_Tracking.md#t4).

[Welch and Bishop, Kalman filter and EKF equations](https://www.cs.cmu.edu/~motionplanning/papers/sbp_papers/kalman/welch_intro_kalman.pdf)
