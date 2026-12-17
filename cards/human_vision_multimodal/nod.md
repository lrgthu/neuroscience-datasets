# Natural Object Dataset (`NOD` · Trimodal `ds004496` fMRI + `ds005810` MEG + `ds005811` EEG)

## 1. Overview & Experimental Paradigm
- **Core Contribution**: Resolves the classic trade-off between **deep few-subject datasets**, **shallow wide-cohort studies**, and **unimodal recordings** by pairing **3T fMRI, 306-ch MEG, and 64-ch EEG across the same participants** (`Gong et al., Scientific Data, 2023`; `Zhang et al., Scientific Data, 2025`, Beijing Normal University):
  - **NOD-fMRI (`OpenNeuro:ds004496`, `N = 30`)**: `sub-01` to `sub-09` deep sub-cohort (`4,000` unique ImageNet images + `120` MS-COCO images × `10` repeats + `pRF` + `fLoc`) + `sub-10` to `sub-30` broad sub-cohort (`1,000` shared ImageNet images/subj).
  - **NOD-MEG (`OpenNeuro:ds005810`, `N = 30`) & NOD-EEG (`OpenNeuro:ds005811`, `N = 19`)**: Millisecond-resolved naturalistic ImageNet object responses in the same cohort (`19` participants completed **all three modalities**: `fMRI + MEG + EEG`, enabling direct within-person single-trial cross-modal signal conversion!).

## 2. Recording Specifications & Preprocessing
- **Acquisition & Derivatives**: `3T` Siemens Prisma (`2.0 mm` isotropic, multiband `3`, `TR = 2.0 s`, `ciftify` `fsLR` cortical surface single-trial betas in `ds004496`), paired with `306`-channel MEG (`ds005810`) and `64`-channel EEG (`ds005811`) in BIDS format.

## 3. Canonical Splits, Noise Ceiling & Modeling Pitfalls
- **Standard Evaluation Split**: Train encoding models on the `4,000` ImageNet trials in `sub-01..09` and test zero-shot OOD scene generalization on the `120` (`10`-repeat) MS-COCO images; test cross-subject alignment across `sub-10..30` and within-subject trimodal conversion across the `19` `fMRI+MEG+EEG` subjects.
- **Critical Modeling Pitfalls**:
  1. **Cohort & Modality Stratification**: Separate `sub-01..09` (deep) from `sub-10..30` (broad), and restrict trimodal (`fMRI ↔ MEG ↔ EEG`) analyses to the `19` subjects present in all three accessions.
  2. **ImageNet-to-COCO Shift**: ImageNet stimuli are single-object centric (`16° × 16°`) while the `120` COCO test stimuli contain multi-object clutter with longer `2 s` presentation durations—normalize within-run z-scores before cross-paradigm prediction.

## 4. Programmatic Download & Quickstart
```bash
datalad install https://github.com/OpenNeuroDatasets/ds004496.git
datalad install https://github.com/OpenNeuroDatasets/ds005810.git
datalad install https://github.com/OpenNeuroDatasets/ds005811.git
```

## 5. Verified Primary References
- **`gong2023nod`**: Gong, Z., Zhou, M., Dai, Y., Wen, Y., Liu, Y., & Zhen, Z. (2023). *A large-scale fMRI dataset for the visual processing of naturalistic scenes*. Scientific Data (`10.1038/s41597-023-02471-x`).
- **`zhang2025nodmegeeg`**: Zhang, G., Zhou, M., Zhen, S., Tang, S., Li, Z., & Zhen, Z. (2025). *A large-scale MEG and EEG dataset for object recognition in naturalistic scenes*. Scientific Data, 12, 857 (`10.1038/s41597-025-05174-7`).
