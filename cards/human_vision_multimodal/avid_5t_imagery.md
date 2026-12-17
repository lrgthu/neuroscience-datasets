# AVID — 5.0T fMRI Auditory-Induced Visual Mental Imagery Dataset (`10.57760/sciencedb.33666`)

## 1. Overview & Experimental Design
- **Core Contribution**: Presented at **NeurIPS 2026 (Evaluations & Datasets Track)** (`Shen, Li, Zhang & Li, 2026`, ShanghaiTech & South China Normal University, `arXiv:2611.02593`), **AVID** is the first dedicated **training-scale `5.0 Tesla` (`5T`) fMRI** dataset for **visual mental imagery (`VMI`)** without prior visual memorization or on-screen visual cues (`NSD-Imagery`).
- **Eyes-Closed Spoken-Cue Paradigm (`66.7 h`, `20,000` Trials)**: `N = 9` participants kept their eyes closed inside a `5T` scanner while listening to synthesized spoken Mandarin descriptions and mentally visualizing the described scene:
  1. **Complex Split (`N = 9`, `800` COCO-CN Scene Descriptions, `14,400` Trials, `48.0 h`, `2` Repeats)**: Tests naturalistic multi-object scene mental imagery.
  2. **Simple Split (`N = 7`, `400` Controlled Attribute Prompts, `5,600` Trials, `18.7 h`, `2` Repeats)**: Orthogonalizes object identity (`1.05%` analytical chance), color (`25.76%` chance), count, alphanumeric content, and spatial position (`20.00%` chance).

## 2. Critical Modeling Pitfalls & Leakage Guards
1. **Disentangle Auditory Speech Comprehension from Visual Cortex Imagery**: Whole-brain models easily decode the spoken Mandarin description from superior temporal / inferior frontal language areas! To test genuine top-down visual mental imagery, restrict voxel inputs strictly to retinotopic / ventral visual ROIs (`V1–hV4`, `LOC/FFA/PPA`) and compare against language-ROI controls.
2. **Decouple Source-Image Pixel Metrics from Description Alignment**: Because spoken captions underdetermine exact pixel coordinates, pixel-level `PixCorr` hovers near `0.00–0.056` even for valid reconstructions—always pair `CLIP-T` / `SigLIP` / `TIFA` semantic alignment with Simple-split attribute accuracy against exact analytical chance floors.

## 3. Programmatic Access & Citations
- **Data (`CC-BY-4.0`)**: `https://doi.org/10.57760/sciencedb.33666` (Croissant metadata + BIDS & `GLMsingle` betas)
- **Benchmark Code**: `https://github.com/lishurui0612/AVID-benchmark`
- **`shen2026avid`**: Shen, S., Li, S., Zhang, X., & Li, Y. (2026). *AVID: A 5T fMRI Dataset for Benchmarking Auditory-induced Visual Mental Imagery Decoding*. NeurIPS 2026 Evaluations & Datasets Track (`arXiv:2611.02593`).
