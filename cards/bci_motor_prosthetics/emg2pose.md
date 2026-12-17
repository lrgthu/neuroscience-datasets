# emg2pose: Large-Scale Surface Electromyographic Hand Pose Benchmark (`emg2pose`)

## 1. Overview & Experimental Paradigm
- **Core Contribution**: Open-sourced by Meta Reality Labs (`Salter et al., NeurIPS Datasets & Benchmarks, 2024`), `emg2pose` is the largest public non-invasive neuromuscular interface dataset pairing high-density wrist surface electromyography (`sEMG`) with continuous 3D optical motion-capture ground truth of the human hand.
- **Scale & Diversity**: `193` human participants, `370` cumulative recording hours, and `25,253` single-hand `HDF5` stage files (~`1 min` each) spanning `29` structured gesture and unscripted freestyle movement stages across multiple sessions and both left/right wrists.

## 2. Recording Specifications & Data Format
- **Sensor Array & Pose Ground Truth**: `16-channel` circumferential wrist sEMG bracelet sampled synchronously at `2,000 Hz` alongside `20-DoF` articulated hand joint angles reconstructed via multi-camera optical motion capture (`UmeTrack`).
- **HDF5 Compound Schema**: Each `.hdf5` file exposes `emg2pose/timeseries` of shape `(T,)` with structured fields `('time', '<f8')`, `('joint_angles', '<f4', (20,))`, and `('emg', '<f4', (16,))`, indexed by `emg2pose_metadata.csv`.

## 3. Canonical Splits, Noise Ceiling & Modeling Pitfalls
- **Official Generalization Regimes**: `metadata.csv` specifies disjoint `train`, `val`, and `test` splits across three OOD axes: unseen `user`, unseen `stage`, and unseen `user_stage`.
- **Critical Modeling Pitfalls**:
  1. **Circumferential Bracelet Rotation Across Sessions**: Re-donning the wrist array introduces rigid circumferential shifts (`1 electrode ≈ 22.5°`) and contact-impedance scaling; quotient out cyclic channel shifts before testing longitudinal neuromuscular plasticity.
  2. **Temporal Autocorrelation & FreeStyle Covariate Drift**: Continuous `2 kHz` sEMG envelopes exhibit `~1–2 s` gesture-bout autocorrelation, and unscripted `FreeStyle` recordings traverse distinct pose/stiffness sub-manifolds over time—use stationary block bootstraps and interleaved prompted bouts for null calibration.

## 4. Programmatic Download & Quickstart
```bash
# Download 5 MiB metadata table + 600 MiB quickstart mini benchmark (no credentials required)
curl -LO https://fb-ctrl-oss.s3.amazonaws.com/emg2pose/emg2pose_metadata.csv
curl -LO https://fb-ctrl-oss.s3.amazonaws.com/emg2pose/emg2pose_dataset_mini.tar
tar -xf emg2pose_dataset_mini.tar
```

## 5. Verified Primary References
- **`salter2024emg2pose`**: Salter, S., Warren, R., Schlager, C., Spurr, A., Han, S., Bhasin, R., et al. (2024). *emg2pose: A Large and Diverse Benchmark for Surface Electromyographic Hand Pose Estimation*. NeurIPS (`10.52202/079017-1770`, `arXiv:2412.02725`).
- **Companion sEMG Foundation Benchmark (`raftery2026myobench`)**: Raftery, W., Mamidanna, P., Barmpas, K., Zafeiriou, S. P., & Farina, D. (2026). *MyoBench: Benchmarking Surface Electromyography Foundation Models* (`arXiv:2611.08199`, `https://github.com/willraf/myo-bench`) — standardizes cross-user & cross-task sEMG foundation-model transfer evaluation across `emg2pose`, `emg2qwerty`, and Ninapro cohorts.
