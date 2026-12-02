# RF design, measurement extraction, and SDR implementation

[Engineering knowledge base](README.md) · [Models](Scientific_and_Mathematical_Models.md) · [Systems and evidence](../04_Research_Analysis/Systems_and_Comparative_Evidence.md)

## RF signal design and measurement extraction

| Experiment | Reported RF configuration | Extraction and implications |
|---|---|---|
| [C1 GROF](../02_Research_Papers/Group_0_Common.md#c1), §4.1 | QPSK with 1 MHz modulated bandwidth near 2.01 GHz. The authors selected a test signal outside the standard Wi-Fi/LTE configurations they discuss. | Four receivers produce an RSS vector. The study reports fingerprint position results. |
| [R1 Kwon](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r1), §§II–III | 802.15.4 at 250 kb/s, channel 26 near 2.48 GHz, 2 MHz in the test. | GNU Radio and TelosB interoperability and PRR. Check host buffer boundaries and record sequence gaps. |
| [R2 Xie](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r2), §3 | Wi-Fi 802.11b probe request at 2.4 GHz with PLCP preamble, DSSS and DBPSK. Their hardware reports 88 MS/s ADC sampling. | CFO correction, same-frame matching and compensated correlation before TDoA. Sample rate, occupied bandwidth, and timing accuracy are separate. |
| [R3 TyrLoc](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r3), Eq. (9) and Fig. 8 | Native Wi-Fi, BLE, and LoRa training signals with RF antenna switching. The BLE replay example uses 8 MS/s. | Identify each antenna, estimate CFO using a pivot, form a virtual coherent array and estimate AoA. |
| [R4 Neunteufel](../02_Research_Papers/Group_1_SDR_and_Signal_Processing.md#r4), §§2–3 | Temporally structured wideband measurement from narrowband CC2510 tags in an 80 MHz, 2.4 GHz campaign. | Preprocess pulses at the receivers to reduce transport volume, then estimate time and angle on synchronized channels. |
| [Friedt and Goavec-Merou](https://pubs.gnuradio.org/index.php/grcon/article/download/142/120/381#page=3), Figs. 3–4 | Bench PRN at 2.5 Mchip/s, BPSK on a 70 MHz carrier, 5 MS/s, 10 MHz and 1 PPS reference. | Cross correlation with sub-sample peak fitting. The reference-backed bench precision is not over-the-air position accuracy. The carrier is outside the guaranteed stock Pluto RF range. |

A useful receiver model is `r[n] = exp(j(2π Δf n/Fs + φ0)) Σ_l α_l s(n/Fs − τ_l) + w[n]`. The paths have gains `α_l` and delays `τ_l`; `Δf` is CFO. Align packets with `C[k] = Σ_n r[k+n] conj(s[n])`. Guard on normalized peak quality and measure false detection in idle captures. Identical blocks separated by `D` samples allow an estimate `Δf ≈ Fs arg(Σ r[n+D] conj(r[n]))/(2πD)` within `|Δf| < Fs/(2D)` if there is no independent ambiguity resolution. Relative received power uses `(1/N) Σ |r[n]|²`. Establish the receiver gain and an input reference before using dBm. Log clip rate, noise floor, and peak-to-sidelobe behavior. [GNU Radio Correlation Estimator](https://wiki.gnuradio.org/index.php/Correlation_Estimator) · [PySDR synchronization](https://pysdr.org/content/sync)

For each test record carrier, measured occupied bandwidth, modulation, symbol rate and pulse shaping, preamble, `Fs`, samples per symbol, TX gain, RX gain mode, packet repetition and antenna orientation. Choose a locally available band and compatible antennas. A known BPSK/QPSK preamble and a supported standard packet are alternative bench choices. Add robot and packet IDs and sequence numbers to identify dropouts. Compare PRR, CFO residual, detection cost, throughput and time per usable measurement. Let the target observable and available equipment drive the final choice.

## SDR hardware and implementation

Standard ADALM-PLUTO offers one TX and one RX, a guaranteed 325–3800 MHz RF range and up to 20 MHz instantaneous bandwidth. Verify sustainable Windows/USB IQ throughput on the actual laptops. An uncompressed stream with two 16-bit components at 2 MS/s needs about 8 MB/s per RX before transport overhead. Log host overruns independently of detected sequence gaps. Record lab software and firmware versions, use replay on short captures, and place feature extraction at a receiver if raw-stream transport becomes a bottleneck. [Hardware specifications](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/ADALM-PLUTO.html) · [GNU Radio gr-iio](https://developer.analog.com/docs/system-level/software/gnuradio/) · [Windows support](https://developer.analog.com/docs/system-level/solutions/platforms/pluto/get-started/drivers.html)

At 2 MS/s, `Ts = 1/Fs = 0.5 µs`, corresponding to about 150 m of propagation per sample. Interpolation can estimate a fractional delay in favorable conditions; path separation is approximately on a `1/B` scale and depends on waveform and SNR. Clock bias, hardware delay and the direct path remain independent error sources. A 70 MHz bench example, an 80 MHz USRP campaign, an AD9361 two-channel receiver, PLUTO+ and a stock Pluto are distinct setups. Use a known reference over multiple delays and after restart before recommending time-based ranging.

## Synchronization and calibration

| Impairment | Measurement or correction | Validation |
|---|---|---|
| Carrier-frequency offset (CFO) | Repeated preamble, reference or receiver-specific estimation | Examine residual CFO and correlated amplitude before and after correction in cold/warm runs. |
| Sample frequency offset (SFO) | Shared frequency reference when available or compare rate drift against a known stream | Log drift over elapsed time and across restarts. |
| Sample-time offset (STO) and RF chain delay | Shared sample epoch, a reference emitter, or measured per-channel correction | Compare known delay changes before and after correction. NTP and application timestamps serve a different timing purpose. |
| Phase and gain | Fixed reference, cable/array geometry and receiver setting log | Repeat after retune, gain changes and restarts. For AoA, check antenna order and phase wrap. |
| Propagation and truth reference | LOS/NLOS labels, calibrated map, independent track | Separate radio bias from coordinate and timestamp misalignment. |

Use suitable attenuation and confirm the hardware receive input limit before connecting an RF cable. Keep a dedicated calibration run, with a calibration ID in each downstream observation. Evidence includes one-way ToF failure in the [PLUTO+ course prototype](../03_Existing_Systems_and_Projects/Practical_Resources.md#pluto-localization), drift in [DICHASUS cf0x](https://dichasus.github.io/datasets/data/dichasus-cf0x/), and gain/frequency-dependent AoA calibration in [Wachowiak and Kryszkiewicz](https://doi.org/10.1007/s11276-022-03010-z).
