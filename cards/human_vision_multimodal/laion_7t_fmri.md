# LAION-fMRI — Deeply Sampled 7T Multi-Echo Visual Diversity Dataset (`s3://laion-fmri`)

## 1. Overview & Motivation (Breaking Out of MS-COCO's 80-Category Ceiling)
- **Core Contribution**: Curated by Martin Hebart's ViCCo-Group (`Zerbe et al., 2026`; `https://laion-fmri.hebartlab.com/`), **LAION-fMRI** overcomes the narrow 80-category object bias of MS-COCO (`NSD`) by sampling **`25,052` diverse web-scale natural images** across **`150` main image-viewing `7T` multi-echo BOLD sessions** (`30` main + `3` supplemental = `33` sessions/participant, **`165` `7T` sessions total**) in `N = 5` deeply phenotyped participants (`sub-01, sub-03, sub-05, sub-06, sub-07`), paired with `6` sessions/subject of precision retinotopy (`pRF`), functional category localizers (`fLoc`), and diffusion MRI (`7` mapping participants total, adding `sub-04` and `sub-08`).

## 2. Recording Specifications, Derivatives & `re:vision` Splits
- **Acquisition & `CC0` Derivatives**: Whole-brain `1.8 mm` isotropic `7T` multi-echo BOLD with FreeSurfer cortical surfaces, single-trial **`GLMsingle`** beta estimates, retinotopic & functional ROI masks, image captions, object segmentations, and pretrained vision embeddings hosted anonymously on AWS Open Data (`s3://laion-fmri`, `us-west-2`, `CC0-1.0`).
- **Three-Tier `re:vision` Generalization Protocol (`laion_fmri.splits`)**:
  1. **`tau` (Distance-Penalized Within-Distribution 80/20)**: Maximizes feature-space coverage while penalizing near-duplicate train/test pairs.
  2. **`cluster_k5_0..4` (5-Fold Feature-Cluster OOD)**: Holds out entire semantic/visual clusters jointly in CLIP, DreamSim, and DINOv2 spaces.
  3. **`ood` (`371` Dedicated OOD Stimuli)**: Evaluates targeted out-of-distribution regime shifts (`ood_types=`).

## 3. Critical Modeling Pitfalls
1. **Non-Contiguous Subject IDs**: Main-experiment subjects are `sub-01, sub-03, sub-05, sub-06, sub-07`; `sub-04` and `sub-08` are precision-mapping-only subjects without main LAION beta sessions.
2. **Web-Scale Perceptual Near-Duplicates**: In the 6,204-image/subject subset (`881` 12-repeat test images), `2` test images have `>= 0.99` feature cosine similarity to a training image—always check 1-NN perceptual similarity and select voxels strictly using split-half reliability on training trials.
3. **Stimulus Pixel DUA**: Neural data and derived annotations/embeddings are anonymous `CC0-1.0`, while raw pixel `HDF5` files require accepting the short research-only LAION-fMRI DUA via `laion_fmri`.

## 4. Programmatic Download
```bash
aws s3 ls --no-sign-request --region us-west-2 s3://laion-fmri/
python -m pip install "laion-fmri @ git+https://github.com/ViCCo-Group/LAION-fMRI.git@main"
```

## 5. Key Citations
- **`zerbe2026laionfmri`**: Zerbe, J., Roth, J., Mell, M. M., Herholz, P., Knapen, T., & Hebart, M. N. (2026). *LAION-fMRI: A densely sampled 7T-fMRI dataset providing broad coverage of natural image diversity*. VSS 2026 / AWS Open Data (`https://laion-fmri.hebartlab.com/`).
- **`li2026neuroplato`**: Li, D., Ye, F., Wang, L., & Jia, X. (2026). *A foundation model of visual brain activity across modalities and species* (`arXiv:2612.24909`).
