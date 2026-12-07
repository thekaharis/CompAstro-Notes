---
type: source
title: "Tripura & Chakraborty 2022 — Wavelet Neural Operator (WNO)"
created: 2026-10-28
updated: 2026-10-28
tags:
  - source/paper
  - domain/ml
  - domain/operator-learning
  - architecture/wno
status: seed
source_type: paper
author:
  - "Tapas Tripura"
  - "Souvik Chakraborty"
date_published: 2022
url: "https://arxiv.org/abs/2205.02191"
arxiv: "2205.02191"
confidence: low
key_claims:
  - "WNO combines an integral kernel with a wavelet transform, giving the operator a multiresolution (localized plus global) basis instead of a purely global Fourier one"
  - "Benchmarked on parametric PDEs including 2D Navier-Stokes; also used for an Earth air-temperature digital twin (from the arXiv listing summary, not read in full)"
related:
  - "[[Walsh-Hadamard Neural Operator]]"
  - "[[Pérez Cuadrado et al 2025 (WHNO)]]"
  - "[[Fourier Neural Operator]]"
  - "[[Structured Transform Neural Operators]]"
  - "[[Inference and ML]]"
---

# Tripura & Chakraborty 2022 — Wavelet Neural Operator (WNO)

> [!key-insight]
> WNO replaces the Fourier multiplier with a wavelet-domain kernel, so the operator keeps localized as well as global basis functions. It is the wavelet member of the basis family the thesis compares (Fourier, Walsh–Hadamard, wavelet).

## Abstract / Overview

Introduces the wavelet neural operator for parametric PDEs. Recorded from the arXiv listing and a search summary only; the full text has not been read.

## Key Results

- Not verified against the full text.
- Reported benchmark: 2D Navier–Stokes (per search summary).

## Methods

- Integral kernel implemented in a wavelet basis; the thesis's Haar version is `HaarWaveletOperator` in `Code/FNO v3/wavelet_operator.py`.

## Connection to Thesis

- **Relevant to P1?** Indirectly. It is operator-architecture background.
- **Relevant to P2?** Indirectly. It bears on whether a cross-simulator operator needs a local basis.
- **Thesis evidence:** the wavelet local slot is the slowest cell in the 3-D matrix (460 min/epoch). See [[3-D Operator Matrix Final Results]].
- **Follow-ups by the same group** (arXiv IDs only, not yet ingested): 2302.05925 (physics-informed), 2208.05606 (multi-fidelity), 2405.06910 (architecture search).

## Open Questions After Reading

> [!gap]
> No WNO-type operator on 21cm lightcones turned up in the 2026-10-28 search, which was a single query. Check again before claiming a gap.

## Citation

Tripura, T., & Chakraborty, S. (2022). Wavelet neural operator: a neural operator for parametric partial differential equations. arXiv:2205.02191.
