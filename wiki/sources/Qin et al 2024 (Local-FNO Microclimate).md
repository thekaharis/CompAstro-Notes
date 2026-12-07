---
type: source
title: "Qin et al 2024 — Localized Fourier Neural Operator for 3D Urban Microclimate"
created: 2026-10-28
updated: 2026-10-28
tags:
  - source/paper
  - domain/ml
  - domain/operator-learning
  - architecture/local-fno
status: seed
source_type: paper
author:
  - "Qin et al."
date_published: 2024
url: "https://arxiv.org/abs/2411.11348"
arxiv: "2411.11348"
confidence: low
key_claims:
  - "Local-FNO trains on local windows, adds geometry encoding and patch overlap, and resolves 3D turbulence at 10 m resolution over a 2 km × 2 km domain on one 32 GB GPU"
  - "Frames plain FNO's limits as blurry outputs, heavy GPU memory use and large data requirements"
related:
  - "[[Windowed Local-FNO U-Net Plan]]"
  - "[[Windowed Local-FNO U-Net Findings]]"
  - "[[Fourier Neural Operator]]"
  - "[[Structured Transform Neural Operators]]"
---

# Qin et al 2024 — Localized Fourier Neural Operator for 3D Urban Microclimate

> [!key-insight]
> Local-FNO is a windowed FNO for high-resolution 3D fields. It trains on overlapping patches, which is the same memory-for-accuracy trade the thesis's windowed local branch makes on 21cm lightcones.

## Abstract / Overview

Models multivariable 3D urban wind and temperature with a Local-FNO. Recorded from the arXiv listing and a search summary only; not read in full.

## Key Results

- Resolves turbulence at 10 m over 2 km × 2 km, with about 150 million feature dimensions on a single 32 GB GPU (per search summary).

## Connection to Thesis

- **Relevant to P1?** Only through the architecture.
- **Relevant to P2?** No direct link.
- **Thesis link:** the windowed local-FNO U-Net design is in [[Windowed Local-FNO U-Net Plan]] and its results in [[Windowed Local-FNO U-Net Findings]]. Check the patch-overlap blending against the thesis's window handling. The paper's geometry encoding has no 21cm analogue.

## Open Questions After Reading

> [!gap]
> Read the full text to confirm how patch overlap is blended. The thesis windows are contiguous native LOS cells, not overlapping patches.

## Citation

Qin et al. (2024). Modeling Multivariable High-resolution 3D Urban Microclimate Using Localized Fourier Neural Operator. arXiv:2411.11348. (Author first names not checked.)
