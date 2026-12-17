# BANC — Unified Adult *Drosophila* Brain-and-Nerve-Cord Connectome (`Nature` 2026)

## 1. Overview & Landmark Connectomics Significance
- **Core Contribution**: Published in *Nature* (`Bates, Phelps, Kim, ..., Drugowitsch, Wilson & Lee, Aug 2026`, vol. 656, pp. 957–970, `10.1038/s41586-026-10735-w`), **BANC (`Brain and Nerve Cord`)** is the **first synapse-resolution connectome of the entire central nervous system of an adult limbed animal**, reconstructing **`~160,000` neurons and `~10^8` (`100 million`) synapses** across the **brain, cervical neck connective, and ventral nerve cord (`VNC`) in a single adult female *Drosophila melanogaster***.
- **Closing the Brain–Body Loop**: Whereas `FlyWire` (`FAFB v783`) ended at the severed neck and `MANC` reconstructed an isolated male VNC, `BANC` traces uninterrupted sensorimotor and recurrent ascending–descending feedback loops linking eyes/antennae/proprioceptors, central brain hubs, VNC premotor modules, leg/wing motor pools, and visceral organs.

## 2. Modeling Guardrails
1. **Single-Animal Brain–VNC Ground Truth**: Use `BANC` directly whenever modeling closed-loop locomotion, descending command synergies, or efference-copy ascending feedback (`ascending neurons` outnumber `descending neurons` ~`2:1` in the neck connective!).
2. **Edge Thresholding & Missing Biophysical Modes**: Filter weak (`1–2` synapse) unproofread edges, incorporate predicted neurotransmitter signs (`ACh`, `GABA`, `Glu`, `monoamines`), and remember that electrical gap junctions (`innexins`) and peptidergic volume transmission are invisible in conventional EM.

## 3. Programmatic Access & Citation
- **Interactive Explorer**: `https://codex.flywire.ai/?dataset=banc`
- **Static Edgelist & Annotations (`CC-BY-4.0`)**: Harvard Dataverse (`https://doi.org/10.7910/DVN/8TFGGB`) & `flyconnectome/bancr`
- **`bates2026banc`**: Bates, A. S., Phelps, J. S., Kim, M., ..., Drugowitsch, J., Wilson, R. I., & Lee, W.-C. A. (2026). *Distributed control circuits across a brain-and-cord connectome*. Nature, 656, 957–970 (`10.1038/s41586-026-10735-w`).
