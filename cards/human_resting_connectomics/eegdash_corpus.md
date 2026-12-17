# EEGDash Corpus (`eegdash-corpus-reve-v0`) — 13,854-Hour Public EEG Foundation Store

## 1. Overview & Motivation (The EEG Counterpart to `ReadyNeuro` & `Open-fMIND`)
- **Core Contribution**: Built by the EEGDash / Braindecode / SCCN team (`Shahi, Aristimunha & Delorme, 2026`, `arXiv:2611.06356`), **EEGDash Corpus** solves the non-redistributable clinical-archive bottleneck (`TUEG` DUA gates) by packaging **78 redistributable public OpenNeuro (`ds*`) and NEMAR (`nm*`) EEG datasets** into a unified **`3.75 TB` Zarr store (`eegdash-corpus-reve-v0`, `13,853.6 hours`, `4,966,388` `10 s` windows at `200 Hz`, mean `112` channels)** downloadable anonymously without tokens or accounts.
- **Empirical Finding**: Pretraining `REVE-Base` from scratch on this purely public corpus matches official `61,415 h` `REVE` weights on 7 `OpenEEGBench` linear-probing tasks within random-seed variance (`0.331` vs. `0.333` chance-adjusted balanced accuracy; untrained `0.200`).

## 2. Critical Pitfalls & Decontamination Rules
1. **`v0` -> `eegdash-corpus-reve-v0` Deduplication Fix (`2026-12-15`)**: The initial `v0` build (`77` studies, `14,075 h`) duplicated 5 datasets (`2,062` sessions / `227.4 h`) and was superseded on Dec 15, 2026 by **`eegdash-corpus-reve-v0`** (`78` studies, `13,853.6 h`, strict 1-pass manifest deduplication).
2. **`PEERS` (`ds004395`) `65%` Hour Dominance**: A single episodic-memory study (`ds004395`, `364` subjects, `9,111 h`) accounts for nearly two-thirds of total corpus hours—apply temperature-scaled per-study sampling rather than uniform window sampling!
3. **MOABB & `THINGS-EEG1` Pretraining Overlap**: Explicitly filter out `ds003825` (`THINGS-EEG1`) and MOABB motor-imagery/ERP datasets (`nm000338`, `nm000245`, `nm000172`, `nm000250`, etc.) before evaluating downstream transfer on those benchmarks.

## 3. Programmatic Download & Citation
```bash
python -m pip install "git+https://github.com/eegdash/EEGDash.git"
python -m eegdash.corpus download-zarr eegdash-corpus-reve-v0 --cache-dir ./eegdash-cache --accept-licences
```
- **`shahi2026eegdash`**: Shahi, K., Aristimunha, B., & Delorme, A. (2026). *EEGDash Corpus: A Training-Ready Public Corpus for EEG Foundation Models* (`arXiv:2611.06356`).
