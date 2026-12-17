# Caption Scene Dataset (`CSD` · `10.57760/sciencedb.27580` · Vision-Language 3T fMRI)

## 1. Overview & Experimental Paradigm
- **Core Contribution**: Published in *Scientific Data* (`Li, Jin, Gu, Zhang & Li, 2026`, `10.1038/s41597-026-07248-6`), the **Caption Scene Dataset (`CSD`)** bridges isolated visual-encoding (`NSD`) and linguistic-encoding (`UT-Speech`) benchmarks by recording whole-brain `3T` fMRI from **`N = 8` healthy participants** evaluating **`4,400` paired Chinese captions and MS-COCO naturalistic scenes** during an active semantic consistency judgment task.

## 2. Modeling Applications & Leakage Guards
- **Vision-Language Convergence & Multimodal Pretraining**: Enables direct within-subject comparison of unimodal visual encoders, unimodal LLM encoders, and vision-language models (`CLIP`, `SigLIP`, `Qwen-VL`) across visual, perisylvian language, and heteromodal association hubs (`AG`/`TPJ`/`ATL`).
- **Critical Pitfalls**:
  1. **Pair-Grouped Splits**: Always keep caption trials and image trials belonging to the same `(caption, image)` pair in the same CV fold to prevent semantic and HRF leakage.
  2. **COCO Cross-Dataset Decontamination**: Exclude COCO image IDs overlapping `NSD` `shared1000` or `BOLD5000` test splits when pooling CSD into cross-dataset visual foundation models (`NeuroPlato`).

## 3. Access & Citation
- **Portal (`CC-BY-4.0`)**: Science Data Bank (`https://doi.org/10.57760/sciencedb.27580`)
- **`li2026csd`**: Li, S., Jin, Z., Gu, S., Zhang, R.-Y., & Li, Y. (2026). *A large-scale fMRI dataset for vision-language semantic association*. Scientific Data, 13, 905 (`10.1038/s41597-026-07248-6`).
