# The image of the Suslin–Hurewicz homomorphism

**Mengzhudong Feng, Wei Yang, and Haoran Yin**

Preprint · Version 2 · December 4, 2026 · 25 pages

[Read the PDF](paper.pdf) · [Version 2 release](https://github.com/timfeng-research/suslin-hurewicz/releases/tag/v2) · [LaTeX source](https://github.com/timfeng-research/suslin-hurewicz/releases/download/v2/source-v2.zip) · [Paper page](https://www.timfeng.com/research/suslin-hurewicz)

## Overview

For every infinite field and every positive degree n, the authors identify the image of the Suslin–Hurewicz map from Quillen to Milnor K-theory as the subgroup of (n−1)! multiples. The proof compares the map with étale Chern classes at finite coefficients. In characteristic zero, the argument at the prime two uses effective covers of algebraic K-theory and descent along the extension obtained by adjoining a square root of −1.

Over an infinite perfect base field, the authors give the corresponding formula for essentially smooth local algebras. In characteristic different from two, they also determine stabilization kernels in the first unstable homotopy sheaves of the special linear classifying spaces.

## Reading guide

| Start in the PDF | What to look for |
| --- | --- |
| [Theorem 1.2, p. 2](https://www.timfeng.com/research/suslin-hurewicz/paper-v2.pdf#page=2) | The image formula for every infinite field and the outline of the proof. |
| [Residues and transfer, p. 7](https://www.timfeng.com/research/suslin-hurewicz/paper-v2.pdf#page=7) | Section 2.2 studies how étale Chern classes behave under transfer using residues on the affine line. |
| [Mod-2 vanishing, p. 12](https://www.timfeng.com/research/suslin-hurewicz/paper-v2.pdf#page=12) | Section 3 uses effective covers and the motivic Steenrod square to obtain divisibility by two. |
| [Quadratic descent, p. 16](https://www.timfeng.com/research/suslin-hurewicz/paper-v2.pdf#page=16) | Section 4 uses the slice tower and the Milnor norm to establish the required power of two in characteristic zero. |
| [Proof of the main theorem, p. 20](https://www.timfeng.com/research/suslin-hurewicz/paper-v2.pdf#page=20) | Section 5 assembles the prime-by-prime calculations in characteristic zero and positive characteristic. |
| [Local rings and homotopy sheaves, p. 21](https://www.timfeng.com/research/suslin-hurewicz/paper-v2.pdf#page=21) | Section 6 gives the local-ring formula and computes stabilization kernels away from characteristic two. |

## Version history

- [Version 2](https://github.com/timfeng-research/suslin-hurewicz/releases/tag/v2), December 4, 2026. Added Wei Yang to the author list.
- [Version 1](https://github.com/timfeng-research/suslin-hurewicz/releases/tag/v1), December 2, 2026. First public release.

## Citation

Mengzhudong Feng, Wei Yang, and Haoran Yin. *The image of the Suslin–Hurewicz homomorphism*. Preprint, version 2, December 4, 2026. [Versioned release](https://github.com/timfeng-research/suslin-hurewicz/releases/tag/v2).

```bibtex
@misc{fengyangyin2026suslinhurewicz,
  author = {Feng, Mengzhudong and Yang, Wei and Yin, Haoran},
  title = {The image of the {Suslin--Hurewicz} homomorphism},
  year = {2026},
  note = {Preprint, version 2},
  url = {https://github.com/timfeng-research/suslin-hurewicz/releases/tag/v2}
}
```

## Build the manuscript

With TeX Live and `latexmk` installed, run the following command in the directory containing `paper.tex`. The bibliography and diagrams are part of that file.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error paper.tex
```
