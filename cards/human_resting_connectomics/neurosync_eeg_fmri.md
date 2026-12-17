# NeuroSync-Bench — Leakage-Aware Simultaneous EEG-fMRI Benchmark (`arXiv:2612.10634`)

## 1. Overview & Included Simultaneous Cohorts
- **Core Contribution**: `Kim, Oh, Chung & Kim (2026)` (`arXiv:2612.10634`) unify **16 public OpenNeuro EEG-fMRI studies** through a source-aware `fMRIPrep` + scanner-EEG cleaning pipeline, selecting the **8 truly simultaneous EEG-fMRI studies (`163` subjects, `1,024` runs, `178.8 hours` across `5` atlases)**: `ds002158` (decision, `N=20`), `ds002336` (neurofeedback, `N=10`), `ds002725` (music, `N=21`), `ds002739` (decision, `N=24`), `ds003768` (rest/sleep, `N=33`, `57.0 h`), `ds006033` (inner speech, `N=3`), `ds006040` (attention/imagery/rest, `N=28`, `29.0 h`), and `ds007216` (attention/rest, `N=24`, `29.6 h`).

## 2. Why Prior Simultaneous EEG-fMRI Benchmarks Leaked
1. **Cross-Run Identity Shortcut**: Drawing contrastive negatives across runs/subjects lets encoders cheat via static scanner/impedance fingerprints; forcing **same-run negatives** with a `W + 20 s` non-overlap exclusion buffer drops naive in-batch contrastive models to `0.54–0.56` AUROC.
2. **Mandatory `0.585` Nuisance Floor**: Because in-scanner head motion and drowsiness co-modulate EEG and BOLD simultaneously, `3` scalar nuisance summaries already achieve `0.585` AUROC (`chance = 0.500`, scratch dual-encoder `0.62–0.63`, frozen `LaBraM` `0.65`)—true neurovascular coupling must exceed the nuisance baseline and peak at a `4–6 s` EEG-leads-fMRI hemodynamic lag!

## 3. Access & Citation
- **Constituent OpenNeuro Accessions**: `ds002158`, `ds002336`, `ds002725`, `ds002739`, `ds003768`, `ds006033`, `ds006040`, `ds007216`.
- **`kim2026neurosync`**: Kim, D., Oh, G., Chung, H., & Kim, B.-H. (2026). *NeuroSync-Bench: A Leakage-Aware Benchmark for Simultaneous EEG-fMRI Representation Learning* (`arXiv:2612.10634`).
