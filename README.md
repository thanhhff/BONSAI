<div align="center">

# BONSAI

### Unified Automatic and Promptable Tree Instance Segmentation of 3D Forest Point Clouds with State Space Models

**B**idirectional **O**rdered **N**eural **S**tate-space architecture for **A**utomatic and **I**nteractive tree segmentation

[![Project Page](https://img.shields.io/badge/Project-Webpage-1b4d3e.svg)](https://thanhhff.github.io/BONSAI/)
[![Status](https://img.shields.io/badge/Paper-Under%20Review-blue.svg)]()
[![Code Status](https://img.shields.io/badge/Code-Coming%20Soon-orange.svg)]()
[![Platform](https://img.shields.io/badge/3Dtrees.earth-Community%20Platform-2e7d32.svg)](https://3dtrees.earth)
[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)

[Trung Thanh Nguyen](mailto:nguyent@cs.is.i.nagoya-u.ac.jp)<sup>1,2*</sup>,
Tuan-Anh Vu<sup>3</sup>,
Phi Le Nguyen<sup>4</sup>,
Yasutomo Kawanishi<sup>5,2,1</sup>,
Takahiro Komamizu<sup>1</sup>,
Ichiro Ide<sup>1</sup>,
Julian Frey<sup>6</sup>,
Teja Kattenborn<sup>6,7</sup>

<sup>1</sup>Nagoya University &nbsp;|&nbsp;
<sup>2</sup>RIKEN &nbsp;|&nbsp;
<sup>3</sup>University of California, Los Angeles &nbsp;|&nbsp;
<sup>4</sup>Hanoi University of Science and Technology &nbsp;|&nbsp;
<sup>5</sup>Ritsumeikan University &nbsp;|&nbsp;
<sup>6</sup>University of Freiburg &nbsp;|&nbsp;
<sup>7</sup>Future Forests Cluster of Excellence, University of Freiburg

</div>

---

> **Release Notice:** This is the official placeholder repository for **BONSAI** (a journal extension of our BMVC 2026 paper [ForestMamba](https://arxiv.org/abs/2606.01549), winner of the *Lloyds Banking Group Award for Sustainability Research*). Source code, Docker environment, evaluation scripts, and pre-trained checkpoints will be publicly released here upon publication.

<p align="center">
  <img src="assets/teaser.png" width="100%" alt="BONSAI workflow overview"/>
</p>

---

## Release Roadmap

- [ ] Clean PyTorch / MMDetection3D implementation of **BONSAI** (`oneformer3d/` modules & configs)
- [ ] Pre-trained BONSAI checkpoint (FOR-instanceV2, trained from scratch, 19.4M parameters)
- [ ] Unified automatic-then-refine annotation evaluation protocol (`FOR-instanceV2` & cross-dataset `LAUTx`)
- [ ] Standalone interactive refinement CLI and [3Dtrees.earth](https://3dtrees.earth) workflow integration
- [ ] Reproducible Dockerfile & data preparation scripts

---

## Overview

Annotating individual trees in dense 3D close-range LiDAR point clouds (TLS, MLS, ULS) remains a major bottleneck for forest monitoring and biodiversity assessment. Existing fully automatic models still merge, fragment, or miss trees in complex canopies without interactive correction, whereas prompt-based interactive models require clicking every tree in a plot.

**BONSAI** unifies both paradigms inside a single **19.4M-parameter** state-space architecture (adding only **7,329 parameters** / `<0.01M` for the prompt encoder and mask feedback):

1. **Shared Structure-Aware Sparse Mamba Backbone & Decoder:** Encodes each forest scene *once* via bidirectional slab-ordered sparse state-space blocks and decodes both automatic embedding-seeded queries and click-derived prompt queries in linear time.
2. **Auto-Conditioned Mask Refinement:** Conditions each refinement round on the selected automatic instance mask via a lightweight low-rank mask feedback module and a ground-truth-free selection anchor, trained via auto-conditioned rollout on the model's own automatic predictions.
3. **Balanced Joint Training from Scratch:** Down-weights the automatic objective ($\lambda_{\mathrm{auto}} = 0.1$) to balance shared-parameter gradients whose directions align (positive cosine similarity $+0.173$) but differ by $67.7\times$ in raw magnitude.

<p align="center">
  <img src="assets/bonsai_overview.png" width="100%" alt="BONSAI architecture overview"/>
</p>

---

## Key Results

### Unified Annotation & Cross-Dataset Generalization

| Benchmark | Auto F<sub>1</sub> | Auto mIoU | Unified F<sub>1</sub>@1 | Unified F<sub>1</sub>@5 | Zero-Click @0.8 / @0.9 | Click Savings vs. Prompt-Only (@0.8 / @0.9) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **FOR-instanceV2** (in-distribution, 7 regions) | **85.9%** | **84.4%** | **91.0%** | **92.5%** | **63.2% / 49.9%** | **-26.0% / -17.0%** |
| **LAUTx** (cross-dataset zero-shot, MLS) | **90.1%** | **96.4%** | -- | -- | **75.5% / 60.6%** | **-67.2% / -55.1%** |

### Efficiency (Single NVIDIA RTX A6000 GPU)

- **Linear-time scaling:** `722 ms` / `11.8 GB` at 1M voxels (`3.2x` faster and `2.6x` less memory than ForestFormer3D); scales to **3M voxels** (`2,262 ms`, `36.0 GB`) where Transformer baselines run out of memory.
- **Real-time interactive refinement:** `77.6 ms` full-plot encoding (`54.2 ms` median, `1.15 GB`) and **`18.3 ms`** per single-tree click decode (`15.0 ms` median).

### Full-Plot 3D Qualitative Comparison

<p align="center">
  <img src="assets/qualitative_scenes.png" width="100%" alt="Full-plot 3D qualitative comparison across ULS, TLS, and cross-dataset MLS"/>
</p>

---

## Datasets

BONSAI is trained and evaluated on two public close-range forest LiDAR benchmarks (raw $(x, y, z)$ coordinates only, without color or intensity):

- **FOR-instanceV2** (7 regions across ULS, TLS, and MLS; 613.9M points): [Xiang et al., ICCV 2025](https://zenodo.org/records/16742708)
- **LAUTx** (6 Austrian beech-spruce MLS plots; 283.1M points, zero-shot cross-dataset test): [Tockner et al., Zenodo 2022](https://doi.org/10.5281/zenodo.6560112)

---

## Related Work

- **ForestMamba (BMVC 2026):** *ForestMamba: Sparse Mamba with Geometry-guided Queries for 3D Forest Point Cloud Segmentation* ([arXiv:2606.01549](https://arxiv.org/abs/2606.01549)), recipient of the Lloyds Banking Group Award for Sustainability Research.
- **3Dtrees.earth:** Open community research infrastructure for 3D tree and forest LiDAR analysis ([https://3dtrees.earth](https://3dtrees.earth)).

---

## Citation

If you find this work useful in your research, please consider citing:

```bibtex
@article{nguyen2026bonsai,
  title   = {Unified Automatic and Promptable Tree Instance Segmentation of 3D Forest Point Clouds with State Space Models},
  author  = {Nguyen, Trung Thanh and Vu, Tuan-Anh and Nguyen, Phi Le and Kawanishi, Yasutomo and Komamizu, Takahiro and Ide, Ichiro and Frey, Julian and Kattenborn, Teja},
  journal = {Under review},
  year    = {2026}
}

@inproceedings{nguyen2026forestmamba,
  title     = {{ForestMamba}: Sparse {Mamba} with Geometry-guided Queries for {3D} Forest Point Cloud Segmentation},
  author    = {Nguyen, Trung Thanh and Vu, Tuan-Anh and Le, Duc Viet and Kawanishi, Yasutomo and Komamizu, Takahiro and Ide, Ichiro and Kattenborn, Teja},
  booktitle = {Proceedings of the 37th British Machine Vision Conference (BMVC)},
  year      = {2026}
}
```

---

## Acknowledgements

This work was supported by the Eva Mayr-Stihl Foundation and the Deutsche Forschungsgemeinschaft (DFG) through the project LeafH2O (541018379) and Germany's Excellence Strategy (Future Forests, EXC-3127-533786343).

## Contact

For questions regarding the paper or upcoming code release, please contact Trung Thanh Nguyen at [nguyent@cs.is.i.nagoya-u.ac.jp](mailto:nguyent@cs.is.i.nagoya-u.ac.jp).
