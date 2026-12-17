# Stringer & Pachitariu Mouse V1 `jGCaMP8s` Natural-Image Dataset (`Minimodel` · `janelia.28797638`)

## 1. Overview & Breakthrough `>70%` FEVE Scale
- **Core Contribution**: Published in *Nature Communications* (`Du, Núñez-Ochoa, Pachitariu & Stringer, 2025`, HHMI Janelia, `10.1038/s41467-025-61171-9`), this dataset pairs **ultra-fast `jGCaMP8s`** two-photon imaging (`29,608` excitatory V1 neurons across `N = 6` mice; `14,504` high-reliability neurons) with **`32,440–52,868` naturalistic and texture image presentations per mouse** at `7.5 Hz` (`66.7 ms` ON / `66.7 ms` gray ISI), plus `6` retinotopic mapping sessions and a `16`-category (`× 350` images) texture invariance suite (`n = 4` mice).
- **Why It Matters**: Whereas `Stringer-10k` (`2,800` images, `GCaMP6s`) and `Sensorium-2022` (`~5,000` images/mouse) saturate deep shared-core CNNs around `~40–55%` explainable variance, `30k–53k` `jGCaMP8s` trials per neuron allow ultra-compact, interpretable 2-layer per-neuron **`minimodels`** to explain **`>70%` `FEVE`** and power high-fidelity mouse V1 image reconstruction (`NeuroPlato`).

## 2. Critical Pitfalls
1. **Horizontal-Flip Stimulus Twins**: Check stimulus metadata for horizontally mirrored image pairs before building custom decoding/retrieval splits.
2. **Per-Neuron Normalization**: Responses are released unnormalized; fit z-score or Poisson-like scale statistics strictly on the `90%` training split before pooling with `Sensorium` or `Allen-Vis`.

## 3. Access & Citation
- **Portal (`CC-BY-4.0`)**: Janelia Figshare (`https://doi.org/10.25378/janelia.28797638.v2`)
- **`du2025minimodel`**: Du, F., Núñez-Ochoa, M. A., Pachitariu, M., & Stringer, C. (2025). *A simplified minimodel of visual cortical neurons*. Nature Communications, 16, 5724 (`10.1038/s41467-025-61171-9`).
