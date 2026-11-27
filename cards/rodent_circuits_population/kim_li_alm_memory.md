# Long-Term Motor Memory Chronic ALM 2-Photon Imaging (`kim_li_alm_memory`)

## 1. Overview & Experimental Paradigm
- **Core Contribution**: Published by `Kim, Daie & Li (Nature, 2024)` and openly archived on `DANDI:001188` (`61.6 GB`, unauthenticated S3 NWB access), this dataset tracks thousands of `L2/3` premotor neurons in mouse **anterior lateral motor cortex (`ALM`)** across **up to 3+ months** (`15–90+` days) during tactile delayed-response motor skill learning and long-term memory retention.

## 2. Recording Specifications & Preprocessing
- **Modality**: Multi-plane `6.0 Hz` 2-photon calcium imaging (`processing/ophys/Fluorescence/ROI Response Series`, `starting_time.attrs['rate'] = 6.0`) paired with trial-level event timing (`start_time`, `PoleInTime`, `CueTime`, `HitL`, `HitR`, `ErrL`, `ErrR`, `GoodTrials`, `PhotostimulationType`).

## 3. Canonical Splits, Noise Ceiling & Modeling Pitfalls
- **Standard Longitudinal Split**: Compare within-session interleaved block split-half reliability (`0h` baseline) against `+15d` and `+83d` chronic `FOV1` sessions using split-calibrated `O(r)` latent-manifold alignment (`Procrustes` / `CCA`).
- **Critical Modeling Pitfalls**:
  1. **Concatenated Intra-Trial Fluorescence Frames (`frames per trial` vs. Wall-Clock `start_time`)**: Because multi-plane 2P acquisition (`5` planes at `6.0 Hz` volumetric rate) paused during inter-trial intervals, `Fluorescence/ROI Response Series/data` has fewer total frames (`e.g., 14,521` frames = `2,420 s`) than the session wall-clock span (`stop_time[-1] = 3,044.8 s`). Indexing via `round((start_time - t0) * rate)` misaligns trial frames and truncates the final `~22%` of trials (`choice R^2 < 0`). Always index trial boundaries via `np.concatenate([[0], np.cumsum(fpt[:n_trials])])` using `acquisition/TwoPhotonSeries/frames per trial`, add `round(CueTime * rate)` intra-trial offsets, and subtract `0.7 * processing/ophys/Neuropil/ROI Response Series/data`.
  2. **Session-Specific ROI Counts (`N_a != N_b`)**: Different session NWBs segment different total ROI counts (`e.g., 1,100` vs. `688` vs. `2,291` in `sub-BAYLORJH035`); use latent subspace bases (`P_t in R^{N_t x r}`) or explicit ROI spatial footprint registration rather than raw column index matching.
  3. **Filter `GoodTrials` & `LickEarly`**: Exclude `LickEarly` / non-response trials and stratify by `PhotostimulationType` before fitting stationary behavioral encoders.

## 4. Programmatic Download & Quickstart
```bash
uvx dandi download DANDI:001188
```

## 5. Verified Primary References
- **`kim2024combinatorial`**: Kim, J.-H., Daie, K., & Li, N. (2024). *A combinatorial neural code for long-term motor memory*. Nature (`10.1038/s41586-024-08193-3`).
