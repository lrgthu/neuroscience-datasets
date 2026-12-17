# Omni-iEEG — 302-Patient Multi-Center Clinical ECoG/sEEG & 36K HFO Benchmark (`Omni-iEEG/Omni-iEEG`)

## 1. Overview & Clinical Grounding
- **Core Contribution**: Published at **ICLR 2026** (`Duan, Zhang, ..., Asano, Nariai & Roychowdhury, 2026`, UCLA / Wayne State, `arXiv:2602.16072`, `OpenReview:rv9lQpY5cG`), **Omni-iEEG** unifies heterogeneous pre-surgical intracranial recordings (`ECoG` + `sEEG`) from **`N = 302` drug-resistant focal epilepsy patients (`178 hours`)** across 4 CC0 OpenNeuro-derived multi-center cohorts (`OpeniEEG`, `Zurich`, `HUP`, `SourceSink`, spanning `8` epilepsy centers).
- **Expert Annotations & Surgical Outcomes**: Provides **`36,177` board-certified epileptologist-validated candidate HFO annotations** (`9,288` artifacts, `26,889` real HFOs, `19,180` pathological spike-coupled `spkHFO`s across `49` patients), anatomical channel mappings, seizure onset zones (`SOZ`), surgical resection masks (`215` resective surgeries), and longitudinal post-surgical seizure-freedom outcomes (`155` seizure-free).

## 2. Critical Modeling Pitfalls
1. **Outcome-Anchored EZ Evaluation**: Clinician-marked `SOZ` channels in non-seizure-free surgical patients (`N = 60`) represent incomplete localization—anchor epileptogenic-zone channel classifiers on **`Seizure-Free` (`N = 155`)** post-operative outcomes!
2. **Patient-Disjoint & Center-Stratified Evaluation**: Always honor `derivatives/datasplit/final_split.csv` (`152` train / `103` test selected patients) and report per-center metrics alongside pooled scores to detect center/amplifier shortcut learning.

## 3. Programmatic Download & Citation
```bash
uvx --from huggingface_hub hf download Omni-iEEG/Omni-iEEG \
  derivatives/datasplit/final_split.csv \
  derivatives/datasplit/anatomical_mapping.csv --repo-type dataset
```
- **`duan2026omniieeg`**: Duan, C., Zhang, Y., Kanai, S., ..., Nariai, H., & Roychowdhury, V. (2026). *Omni-iEEG: A Large-Scale, Comprehensive iEEG Dataset and Benchmark for Epilepsy Research*. ICLR 2026 (`arXiv:2602.16072`).
