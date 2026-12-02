# Practical implementations, source code, and datasets

[Research index](../09_Reference_Library/Research_Index.md) · [Core papers](../09_Reference_Library/Research_Index.md#required-papers) · [Engineering evidence](../04_Research_Analysis/Systems_and_Comparative_Evidence.md)

These optional Level 3 resources describe published architectures and inspected documentation. Where source files were inspected, the entry names them. The team has not reported successful local execution, replay, or physical reproduction of any entry.

## DICHASUS and ChannelCharting_RealWorld

**Groups 1, 2, and 3** — Consult when comparing receiver synchronization, CSI features, or held-out trajectories.

- **Purpose and implementation** — Distributed CSI measurements tied to positions and timestamps. The cf0x experiment used a moving transmitter and four 8-element receive arrays in an industrial area with LOS/NLOS regions. The separate 0d5x capture describes a vacuum robot carrying a PlutoSDR and LiDAR-derived position labels.
- **Pipeline** — A reference transmitter and synchronization protocol support aligned CSI. The C2 PyTorch baseline preprocesses cf02–cf04 with `preprocess_dichasus.py`, calibrates using provided offsets, and combines power-order geometry, LOS boxes, and a triplet objective. The author README, data specification, and input file names were inspected.
- **Difficulty and project use** — cf0x reports variation in inter-array phase/time offsets. 0d5x lacks reliable reference-offset estimates for some use cases. Large files and 32 receive channels make this a replay and experiment-design precedent. Choose the dataset that matches the claim about hardware. [Research](https://dichasus.inue.uni-stuttgart.de/) · [cf0x](https://doi.org/10.18419/DARUS-2854) · [0d5x](https://dichasus.inue.uni-stuttgart.de/datasets/data/dichasus-0d5x/) · [Source](https://github.com/IIP-Group/ChannelCharting_RealWorld) · [C2](../02_Research_Papers/Group_0_Common.md#c2)

## PLUTO+ Localization

**Group 1** — Consult when testing coherent channels or diagnosing failed one-way timing.

- **Purpose and implementation** — Course prototype with a standard ADALM-PLUTO transmitting an OFDM waveform in GNU Radio and a separate PLUTO+ receiver with two enabled RF inputs. MATLAB estimates live bearing from a two-channel phase difference.
- **Pipeline** — `Calibration.m` estimates a phase offset. `AngleTracking.m` correlates a known OFDM symbol, extracts CSI, weights its relative phase, and scans a Bartlett spectrum. Both files and the final course report were inspected.
- **Difficulty and project use** — The report (§V.B) records unstable MUSIC results in its two-antenna setting and absolute one-way ToF failure due to TX/RX sampling-time offset. Bartlett and calibration supported a bearing demo. Reuse signal detection and the bench test idea; the bearing geometry requires coherent channels, and the original carrier should only be used where permitted. Raw dataset and independent demo validation were not verified. [Repository](https://github.com/rpi-mcs-projects/Team_4_MCS_Pluto-_Localization) · [Course report](https://github.com/rpi-mcs-projects/Team_4_MCS_Pluto-_Localization/blob/main/MCS%20-%20Pizzimenti-Final-Paper.pdf)

## RWTH SDR Localization Testbed

**Groups 1 and 3** — Consult when designing synchronized capture nodes and an indoor fusion service.

- **Purpose and implementation** — Distributed TDoA using USRP B210 receivers, reference timing and a calibration beacon. The IPSN demo was indoors; the later ICC paper reports outdoor tracking experiments.
- **Pipeline** — GNU Radio/UHD receiver nodes send IQ and control data over ZeroMQ to a fusion center. Inspected `apps/fusion_center.py` covers correlation interpolation, Chan or grid estimation, DOP, optional Kalman filtering, recording, and GUI feeds.
- **Difficulty and project use** — A reference source corrects timing drift. The released host stack relies on USRP and dated UI dependencies, so validate any isolated modules with the Windows GNU Radio release. NTP for node management does not establish sample-level RF synchronization. A complete package for reproducing every published dataset was not verified. [Laboratory](https://www.ti.rwth-aachen.de/research/localization/localization.php) · [Source](https://github.com/rwth-ti/gr-localization) · [Indoor experiment](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/schmitz.pdf)

## TyrLoc

**Group 1** — Consult when inspecting switched-array calibration or choosing a small replay sample.

- **Purpose and implementation** — Estimate AoA from Wi-Fi, BLE, or LoRa using one RF chain and a switched antenna array. The paper evaluates angle and position with several antenna counts and some motion.
- **Pipeline** — The MATLAB code extracts the switch antenna ID and selects protocol-specific training sequences. The pivot antenna supports CFO correction and a virtual coherent array. `BLEAoA_Main.m` and `data/Data_Info.txt` were inspected. The archived packet data are documented at 4 m in LOS over −80° to +80°.
- **Difficulty and project use** — Switching interval, CFO, calibration, and changes in the channel determine whether measured phases fit one array snapshot. Raw data are supplied externally and the documented unpacked footprint is approximately 34.2 GB. Reuse replay code subject to its terms and measure switching before claiming AoA on stock Pluto. [Code](https://github.com/ZhihaoGu11/TyrLoc) · [Data notes](https://github.com/ZhihaoGu11/TyrLoc/blob/main/data/Data_Info.txt) · [R3](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r3)

## gr-aoa

**Group 1** — Consult when planning gain- or retune-dependent phase calibration.

- **Purpose and implementation** — GNU Radio MUSIC and Root-MUSIC processing and phase calibration blocks developed for coherent USRP receive channels. The companion paper reports wired calibration and over-the-air two-antenna tests.
- **Difficulty and project use** — Phase depends on gain and carrier settings, and interference and multipath change the angular error. The paper reports an approximately 8° standard deviation without filtering in one interference case. Use its wired/over-the-air comparison and repeat calibration after retuning. Requires coherent channels, matched antenna geometry and GNU Radio/UHD; a public bundle of all measurements was not verified. [Source and build documentation](https://github.com/MarcinWachowiak/gr-aoa) · [Peer-reviewed experiment](https://doi.org/10.1007/s11276-022-03010-z)

## OpenCSI

**Groups 1, 2, and 3** — Consult when deciding how densely to collect a radio map and how to hold out positions or sessions.

- **Purpose and implementation** — Collect an LTE radio map using a Thymio II carrying a USRP B200mini and a modified Linux srsLTE receiver. The robot follows a line, stops, and logs CSI, RSSI and odometry labels. A CNN regresses position from recorded CSI.
- **Difficulty and project use** — Sparse reference points degraded performance enough for a constant baseline to win in the reported setup. The transmitter–receiver direction and stopped sampling differ from a live robot beacon. Use the spatial holdout method. The repository README and HDF5 archive record were inspected. [Paper](https://arxiv.org/html/2104.07963) · [Robot code](https://github.com/arthurgassner/thymio-radio-map) · [SDR code](https://github.com/arthurgassner/srsLTE) · [Dataset](https://doi.org/10.6084/m9.figshare.19596379)

## UTIL

**Groups 2 and 3** — Consult when comparing motion fusion, outlier handling, and independent ground truth on common traces.

- **Purpose and implementation** — A DWM1000-based UWB TDoA and IMU archive for real indoor quadrotor trajectories with Vicon truth and obstruction trials. The release describes surveyed antenna geometry, timestamps, diagnostics, and parsing tools for ROS bags/CSV.
- **Pipeline and project use** — Python/MATLAB scripts ingest logs; the paper compares ESKF with outlier rejection against batch estimation. Some obstructed sequences retain large errors. Reuse the reporting of availability under LOS/NLOS and choose a small pair of sequences for replay. Flight dynamics and UWB timestamping differ from stock SDR. The article, archive documentation and code README were inspected. [Data](https://learnsyslab.github.io/util-uwb-dataset/) · [Code](https://github.com/learnsyslab/util-uwb-dataset) · [E4](../02_Research_Papers/Group_3_Experiments_and_Evaluation.md#e4)

## AGILOX ONE industrial AMR

**Groups 2 and 3** — Consult when preparing an anchor survey or testing calibration with warehouse data.

- **Purpose and implementation** — The University of Klagenfurt release contains physical UWB measurements for an AGILOX ONE in a warehouse and adjacent outdoor area, with sensor configuration, anchor truth and calibration results. The associated study treats automatic anchor calibration and terrain-aware sensor fusion.
- **Difficulty and project use** — Industrial installation and anchor survey effort motivate the calibration workflow. Ground robot data can guide run manifests, coordinate transforms and comparing known versus estimated anchors. Select indoor runs when making indoor claims. The project page and paper were inspected; a standalone executable release for the complete deployment was not verified. [University dataset](https://www.aau.at/en/smart-systems-technologies/control-of-networked-systems/datasets/uwb-localization-for-an-industrial-amr/) · [Author manuscript](https://arxiv.org/html/2607.15807)

## DARWIN

**Groups 0, 1, and 3** — Consult when drawing the physical SDR data path and separating measurements from simulation.

- **Purpose and implementation** — Study robot navigation and network management in a digital twin. The physical RF testbed used two fixed USRP X310 access points, an X310 on a Turtlebot, GNU Radio, and MATLAB WLAN-generated frames.
- **Pipeline and project use** — §V/Fig. 6 describe collecting RF measurements along robot paths, then using ROS/Gazebo emulation and network-aware navigation. Adopt the distinction between physical RF collection and emulated system behavior. The paper provides deployment geometry and RF maps; it does not establish a live RF position estimator for this project. A runnable public package for this testbed was not verified. [DOI](https://doi.org/10.1109/TMC.2025.3602213) · [Paper](https://genesys-lab.org/papers/DARWIN.pdf#page=9)
