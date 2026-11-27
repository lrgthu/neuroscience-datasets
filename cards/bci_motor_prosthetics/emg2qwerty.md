# emg2qwerty: Multi-Session Bilateral Wrist sEMG Touch-Typing Benchmark (`emg2qwerty`)

## 1. Overview & Experimental Paradigm
- **Core Contribution**: Released by Meta Reality Labs (`Sivakumar et al., NeurIPS Datasets & Benchmarks, 2024`), `emg2qwerty` provides `346 hours` of longitudinal, multi-session bilateral wrist surface electromyography (`sEMG`) across `108` participants (`1,135` session files, ~`10` sessions/user across distinct days) performing fast touch typing on a physical QWERTY keyboard.
- **Why It Matters for Longitudinal Plasticity & Calibration**: Because every session involves fresh physical donning/doffing of two `16-channel` wrist bands across days, `emg2qwerty` directly benchmarks zero-shot generic invariance versus rapid few-shot cross-session calibration.

## 2. Recording Specifications & Preprocessing
- **Acquisition**: Left and right `16-channel` circumferential wrist sEMG arrays (`32` total channels at `2,000 Hz`) stored in `HDF5` format (with official `scripts/convert_to_bids.py` exporter to `EEG-BIDS`), paired with prompted text strings and millisecond-resolved keylogger timestamps.

## 3. Canonical Splits, Noise Ceiling & Modeling Pitfalls
- **Generic vs. Personalized Splits**: Evaluates both user-independent models (`100` pretraining users $\to$ `8` held-out users) and user-personalized adaptation across chronologically held-out sessions.
- **Critical Modeling Pitfalls**:
  1. **Language-Model Confounding**: Report unassisted greedy `CTC` Character Error Rate (`CER`) separately from `6-gram KenLM` beam-search `CER` so linguistic priors do not mask neuromuscular representation failures.
  2. **Session-Level Holdout Discipline**: Split strictly by `session` (never random sub-windows within a session) to avoid leaking session-specific electrode impedance and placement geometry.

## 4. Programmatic Download & Quickstart
```bash
# Download full HDF5 archive from AWS Open Data (no credentials required)
curl -LO https://fb-ctrl-oss.s3.amazonaws.com/emg2qwerty/emg2qwerty-data-2021-08.tar.gz
tar -xzf emg2qwerty-data-2021-08.tar.gz
```

## 5. Verified Primary References
- **`sivakumar2024emg2qwerty`**: Sivakumar, V., Seely, J., Du, A., Bittner, S. R., Berenzweig, A., Bolarinwa, A., Gramfort, A., & Mandel, M. I. (2024). *emg2qwerty: A Large Dataset with Baselines for Touch Typing using Surface Electromyography*. NeurIPS (`10.52202/079017-2899`, `arXiv:2410.20081`).
