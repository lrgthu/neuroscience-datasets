# Cephalonauts One — 30-Hour/Subject Ultra-Deep Podcast Speech 3T fMRI (`karavela/cephalonauts_one`)

## 1. Overview & Scaling Significance
- **Core Contribution**: Accepted at **NeurIPS 2026 (Evaluations & Datasets Track)** (`Collas, Jalouzot, ..., Thirion & Thual, 2026`, Karavela & Inria, `arXiv:2610.03558`), **Cephalonauts One** pushes single-subject naturalistic language fMRI depth to **`30 hours per participant` (`90 hours` across `N = 3` healthy native French speakers)**—nearly `3×` deeper per subject than `UT-Speech` (`~11 h/subj`).
- **Session Structure**: Each session comprises **five `15-minute` podcast runs** (`3` distinct unrepeated podcasts per session: Runs 1–2, 3–4, and 5), `3` post-run comprehension questions, and an anatomical scan, distributed on Hugging Face (`karavela/cephalonauts_one`, Parquet/Croissant + NIfTI) with aligned audio, transcripts, and derived embeddings.

## 2. Benchmark Protocol & Pitfalls
- **Held-Out Session Audio-Segment Retrieval**: Standardizes speech decoding as cross-modal retrieval on held-out sessions, demonstrating smooth log-linear retrieval gains up to `30 h/subject`.
- **Critical Modeling Pitfalls**:
  1. **Zero Repeated Podcasts**: Because every session presents novel podcasts, conventional multi-repeat explainable-variance ceilings (`SPE` / `ncsnr`) cannot be computed directly; use session-held-out retrieval metrics and split-session reliability.
  2. **Acoustic/Speaker Shortcut Controls**: Multi-speaker podcasts carry strong voice-pitch and speech-envelope energy cues in early auditory cortex (`HG`/`PT`)—partial out low-level acoustic spectrogram/Mel features (`FIR` ridge) when attributing gains to high-level semantic LLM representations.

## 3. Access & Citation
- **Portal (`registered` click-through terms on HF)**: `https://huggingface.co/datasets/karavela/cephalonauts_one`
- **`collas2026cephalonauts`**: Collas, A., Jalouzot, L., Ilinca, G., ..., Thirion, B., & Thual, A. (2026). *Cephalonauts One: A deep fMRI dataset for decoding naturalistic speech in the human brain*. NeurIPS 2026 Evaluations & Datasets Track (`arXiv:2610.03558`).
