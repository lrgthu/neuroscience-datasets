# Long-Term Motor Memory Chronic ALM 2-Photon Imaging (`kim_li_alm_memory`)

## 1. Overview & Experimental Paradigm
- **Core Contribution**: Published by `Kim, Daie & Li (Nature, 2024)` and openly archived on `DANDI:001188` (`61.6 GB`, unauthenticated S3 NWB access), this dataset tracks thousands of `L2/3` premotor neurons in mouse **anterior lateral motor cortex (`ALM`)** across **up to 3+ months** (`15–90+` days) during tactile delayed-response motor skill learning and long-term memory retention.

## 2. Recording Specifications & Preprocessing
- **Modality**: Multi-plane `6.0 Hz` 2-photon calcium imaging (`processing/ophys/Fluorescence/ROI Response Series`, `starting_time.attrs['rate'] = 6.0`) paired with trial-level event timing (`start_time`, `PoleInTime`, `CueTime`, `HitL`, `HitR`, `ErrL`, `ErrR`, `GoodTrials`, `PhotostimulationType`).

## 3. Canonical Splits, Noise Ceiling & Modeling Pitfalls
- **Standard Longitudinal Split**: Compare within-session interleaved block split-half reliability (`0h` baseline) against `+15d` and `+83d` chronic `FOV1` sessions using split-calibrated `O(r)` latent-manifold alignment (`Procrustes` / `CCA`).
- **Critical Modeling Pitfalls**:
  1. **Session-Specific ROI Counts (`N_a != N_b`)**: Different session NWBs segment different total ROI counts (`e.g., 1,100` vs. `688` vs. `2,291` in `sub-BAYLORJH035`); use latent subspace bases (`P_t in R^{N_t x r}`) or explicit ROI spatial footprint registration rather than raw column index matching.
  2. **Filter `GoodTrials` & `PhotostimulationType`**: Exclude `LickEarly` / non-response trials and stratify by `PhotostimulationType` before fitting stationary behavioral encoders.

## 4. Programmatic Download & Quickstart
```bash
uvx dandi download DANDI:001188
```

## 5. Verified Primary References
- **`kim2024combinatorial`**: Kim, J.-H., Daie, K., & Li, N. (2024). *A combinatorial neural code for long-term motor memory*. Nature (`10.1038/s41586-024-08193-3`).
