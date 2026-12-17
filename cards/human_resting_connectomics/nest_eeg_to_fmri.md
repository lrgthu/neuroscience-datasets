# NEST — 963-Subject Native-Anatomy EEG + sMRI → 4D fMRI Benchmark (`tcong13/NEST`)

## 1. Overview & Design Trade-Off vs. Simultaneous EEG-fMRI
- **Core Contribution**: `Cong et al. (2026)` (MIT & KU Leuven, `arXiv:2612.18127`, `https://jd730.github.io/projects/NEST`) introduce **NEST**, scaling EEG-to-4D-fMRI synthesis to **`N = 963` (*The Present*) and `N = 904` (*Despicable Me*)** participants from the CMI Healthy Brain Network (`hbn_multimodal`) by pairing **`129`-channel EGI EEG + individual `T1w` structural MRI → native-anatomy whole-brain 4D fMRI volumes**.

## 2. Critical Methodological Pitfall (Mandatory Zero-EEG / Shuffled-EEG Floor!)
- **Separate-Session Movie Locking vs. Spontaneous Neurovascular Coupling**:
  Because HBN recorded EEG and fMRI in **separate sessions time-locked to the same films**, `NEST` tests stimulus-locked cross-modal translation + individual anatomical conditioning, **not** spontaneous moment-to-moment resting fluctuations (`NeuroSync-Bench`). On unseen test subjects watching the *same* training film, a **`0-EEG` (`T1w` anatomy + movie timestamp / group-average BOLD)** oracle already captures shared stimulus-driven variance! Always evaluate cross-movie generalization (*Despicable Me* $\rightarrow$ *The Present*) and subtract **`sMRI`-only (`zero-EEG`)** and **permuted-subject EEG** baselines before claiming genuine EEG-driven fMRI synthesis.

## 3. Programmatic Download & Citation
```bash
uvx --from huggingface_hub hf download tcong13/NEST --repo-type dataset
```
- **`cong2026nest`**: Cong, T., Yu, X., Kontras, K., Dai, W., De Vos, M., Liang, P. P., Fiete, I., & Hwang, J. (2026). *NEST: A Large-Scale Benchmark for Predicting fMRI in Native Anatomy from EEG and Structural MRI* (`arXiv:2612.18127`).
