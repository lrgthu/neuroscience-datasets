# Active Visual Semantics (`AVS` · `s3://kietzmannlab-avs` · Free-Viewing NSD MEG + Gaze)

## 1. Overview & Experimental Paradigm
- **Core Contribution**: Jointly developed by the Kietzmann and Hebart labs (`Sulewski et al., Nature Neuroscience, 2026`, `10.1038/s41593-026-02285-1`; `arXiv:2609.01055`), **Active Visual Semantics (`AVS`)** replaces artificial passive central-fixation RSVP with **ecologically natural, self-directed active visual exploration**.
- **Scale & NSD Bridge**: `N = 5` participants (`sub-01..sub-05`) wearing **individualized 3D-printed head casts** explored **`4,080` natural scenes subsampled directly from the Natural Scenes Dataset (`NSD`)** for `4.0 s` per scene across `10` MEG sessions each, yielding **`>200,000` fixation- and saccade-locked MEG epochs** (`~663 GiB`, `18,415` objects on AWS Open Data, `CC-BY-4.0`). On `25%` of trials, participants produced spoken semantic captions, with human annotations linking each fixation target to subsequent caption mention and memory encoding.

## 2. Recording Specifications & Source-Space Derivatives
- **MNE-Python Ready Bundle**: Includes fixation- and saccade-locked MEG epochs, continuous raw/cleaned eye-tracking & pupil dynamics, per-fixation object category annotations, defaced `T1w` structural MRI, and complete `FreeSurfer` cortical surfaces, BEM models, and MNE forward solutions (`SUBJECTS_DIR`), alongside the `pyAVS` (`KietzmannLab/pyavs`) toolkit.

## 3. Canonical Splits & Modeling Pitfalls
1. **Scene-Level Split Discipline**: Never split individual fixations from the same `4 s` scene presentation across train and test; group strictly by NSD `nsdId` and honor `NSD` `shared1000` holdouts when bridging to 7T fMRI.
2. **Saccade Overlap & Oculomotor Confounds**: Rapid natural saccades (`~3–4 Hz`) create overlapping peri-saccadic ERFs and corneoretinal dipole artifacts—regress out saccade vector/amplitude and use linear deconvolution (`rERP` / `Unfold`) to isolate pre- vs. post-saccadic semantic representations.

## 4. Programmatic Download
```bash
aws s3 ls --no-sign-request --region us-west-2 s3://kietzmannlab-avs/
```

## 5. Key Citations
- **`sulewski2026fixation`**: Sulewski, P., Amme, C., Hebart, M. N., König, P., & Kietzmann, T. C. (2026). *Fixation duration on natural scenes is explained by memory encoding not processing demand*. Nature Neuroscience (`10.1038/s41593-026-02285-1`).
- **`sulewski2026avs`**: Sulewski, P., Amme, C., König, P., Hebart, M. N., & Kietzmann, T. C. (2026). *Active Visual Semantics: A large-scale MEG and eye-tracking dataset for understanding visual intelligence in action* (`arXiv:2609.01055`).
