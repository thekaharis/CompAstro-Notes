---
type: source
title: "Rost, Branca & Buck 2025 — Emulating Radiative Transfer in Astrophysical Environments"
created: 2026-10-28
updated: 2026-10-28
tags:
  - source/paper
  - domain/simulation
  - domain/ml
  - domain/operator-learning
  - concept/radiative-transfer
status: seed
source_type: paper
author:
  - "Rune Rost"
  - "Lorenzo Branca"
  - "Tobias Buck"
date_published: 2025
url: "https://arxiv.org/abs/2511.08219"
arxiv: "2511.08219"
confidence: low
key_claims:
  - "FNO combined with U-Nets emulates 3D monochromatic radiative transfer under an absorption-emission approximation"
  - "Reported more than 100× faster than direct solvers, with average relative error below 3% (abstract summary, not checked)"
  - "Proposed for use inside hydrodynamic simulations"
related:
  - "[[Radiative Transfer]]"
  - "[[Fourier Neural Operator]]"
  - "[[Structured Transform Neural Operators]]"
  - "[[Simulation and Codes]]"
---

# Rost, Branca & Buck 2025 — Emulating Radiative Transfer in Astrophysical Environments

> [!key-insight]
> This is the nearest astrophysics precedent for an FNO + U-Net surrogate. It targets radiative transfer, the physics that drives reionization, and reports a speed-up with a relative-error budget.

## Abstract / Overview

Surrogate for solving RT in time-dependent 3D settings, to avoid running a direct solver on the fly. Recorded from the arXiv listing and a search summary only; not read in full.

## Key Results

- Speed-up above 100× and mean relative error below 3% (per abstract summary; the abstract was not checked against the paper).

## Connection to Thesis

- **Relevant to P1?** Yes, as a precedent for U-FNO-style hybrids in astrophysics.
- **Relevant to P2?** Only if the RT surrogate is ever used to generate simulator-independent training data.
- **Thesis link:** [[Radiative Transfer]] concept. The thesis uses 21cmFAST's semi-numerical RT, not a learned RT.

## Open Questions After Reading

> [!gap]
> Does the 3% error hold for ionization-front statistics (bubble sizes, cross-power), or only for the mean field? Check the full text.

## Citation

Rost, R., Branca, L., & Buck, T. (2025). Emulating radiative transfer in astrophysical environments. arXiv:2511.08219.
