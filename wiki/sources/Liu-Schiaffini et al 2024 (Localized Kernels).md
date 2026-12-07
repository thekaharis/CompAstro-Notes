---
type: source
title: "Liu-Schiaffini et al 2024 — Neural Operators with Localized Integral and Differential Kernels"
created: 2026-10-28
updated: 2026-10-28
tags:
  - source/paper
  - domain/ml
  - domain/operator-learning
status: seed
source_type: paper
author:
  - "Miguel Liu-Schiaffini"
  - "Julius Berner"
  - "Boris Bonev"
  - "Thorsten Kurth"
  - "Kamyar Azizzadenesheli"
  - "Anima Anandkumar"
date_published: 2024
url: "https://arxiv.org/abs/2402.16845"
arxiv: "2402.16845"
confidence: low
key_claims:
  - "Global Fourier operations can over-smooth and miss local detail; adding locally supported integral and differential kernels fixes this"
  - "Differential kernels are stencil-like; integral kernels use a discrete-continuous convolution basis; both keep resolution invariance"
  - "A secondary summary reports 34–72% lower relative L2 error when these layers are added to FNOs (not checked against the paper)"
related:
  - "[[Fourier Neural Operator]]"
  - "[[Structured Transform Neural Operators]]"
  - "[[Windowed Local-FNO U-Net Findings]]"
  - "[[Qin et al 2024 (Local-FNO Microclimate)]]"
---

# Liu-Schiaffini et al 2024 — Neural Operators with Localized Integral and Differential Kernels

> [!key-insight]
> The global Fourier multiplier smooths out local structure. Local kernels, either integral or differential, restore it while keeping the operator resolution-independent. This is the theoretical case for the thesis's local/global split.

## Abstract / Overview

Adds local operators to FNO-type models. Recorded from the arXiv listing and a search summary only; not read in full.

## Key Results

- Reported gains over FNO on turbulent 2D Navier–Stokes and spherical shallow water (per secondary summary; numbers unverified).

## Connection to Thesis

- **Relevant to P1?** Background.
- **Relevant to P2?** No direct link.
- **Thesis evidence:** the local slot sets bubble size, not the global basis (see [[3-D Operator Matrix Final Results]]). This paper gives a mechanism for that, though its failure mode is smoothing, not undersizing.
- **Thesis evidence:** the windowed local branch is the thesis's version of a local kernel. See [[Windowed Local-FNO U-Net Findings]].

## Open Questions After Reading

> [!gap]
> Does a differential local kernel help with sharp ionization fronts, or does it add noise at the walls? The paper's examples are smooth.

## Citation

Liu-Schiaffini, M., Berner, J., Bonev, B., Kurth, T., Azizzadenesheli, K., & Anandkumar, A. (2024). Neural operators with localized integral and differential kernels. arXiv:2402.16845.
