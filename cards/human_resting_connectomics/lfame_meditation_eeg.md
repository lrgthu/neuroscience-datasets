# L-FAME — Longitudinal Focused Attention Meditation 64-Ch EEG Benchmark (`L-FAME`)

## 1. Overview & Randomized 3-Arm Longitudinal Design
- **Core Contribution**: Presented at **NeurIPS 2026** (`Li et al., 2026`, Michigan State University & NYU, `arXiv:2605.22893`), **L-FAME** provides a **`64`-channel BIDS EEG dataset** from **`N = 74` healthy adults** (`ages 18–32`) randomly assigned to three Focused Attention meditation paradigms—**Breath Focus (`BF`)**, **SA-TA-NA-MA (`SA`)**, and **Hare Krishna (`HK`)**—with **`N = 44` participants completing a 6-week training intervention** and returning for post-intervention EEG and psychological assessments.

## 2. Benchmark Tasks & Methodological Guards
- **Valuable 6-Week Non-Stationarity Testbed**: Ideal for benchmarking longitudinal cross-session EEG domain adaptation (`Pre -> Post 6 weeks`) on endogenous cognitive states without external sensory stimulus confounds.
- **Key Pitfalls**:
  1. **Ban Random Window Splits**: Never split 2–4 s epochs from the same continuous session across train and test; evaluate strictly leave-subjects-out or across the 6-week session gap.
  2. **Myogenic (`>30 Hz`) Control for Mantra Groups**: Verify that 3-way technique classifiers rely on cortical `4–30 Hz` oscillations rather than residual cranial/jaw micro-EMG differences between mantra and breath-focus conditions.

## 3. Programmatic Download & Citation
```bash
uvx --from huggingface_hub hf download L-FAME-Dataset-Benchmark/L-FAME --repo-type dataset
```
- **`li2026lfame`**: Li, A., Syed, A. B. R., Alzweri, H., Liu, T., Cohen, B. H., & Ravishankar, S. (2026). *L-FAME: Longitudinal Focused Attention Meditation EEG Dataset and Benchmark* (`arXiv:2605.22893`).
