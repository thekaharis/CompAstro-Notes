---
type: source
title: "Posture et al 2025 — CosmoUiT: ViT–U-Net Hybrid for 21-cm Emulation"
created: 2026-10-28
updated: 2026-10-28
tags:
  - source/paper
  - domain/inference
  - domain/ml
  - domain/21cm
status: seed
source_type: paper
author:
  - "Posture et al."
date_published: 2025
url: "https://arxiv.org/abs/2510.01121"
arxiv: "2510.01121"
published_in: "JCAP (2025), per Density to x_HI Surrogates vs State of the Art"
confidence: low
key_claims:
  - "Vision Transformer–U-Net hybrid emulates 3D 21-cm cubes from dark-matter and halo density fields plus reionization parameters"
  - "Validated on bubble size distribution, power spectrum and morphology"
  - "Reported percent-level accuracy on large and small scales; the attention mechanism is the main thing beating UFNO at small k (from the thesis comparison, not checked)"
related:
  - "[[Density to x_HI Surrogates vs State of the Art]]"
  - "[[Vision Transformer]]"
  - "[[Bubble Size Distribution]]"
  - "[[Power Spectrum Error]]"
  - "[[Ore et al 2025 (SKATR)]]"
---

# Posture et al 2025 — CosmoUiT

> [!key-insight]
> The strongest field-level 21cm emulator in the current comparison. It is not an operator, but it is the benchmark the thesis's small-scale weakness is measured against.

## Abstract / Overview

Field-level emulator for 21-cm maps from the EoR, combining a ViT with a U-Net. Recorded from the arXiv listing and the thesis comparison; not read in full.

## Key Results

- Percent-level agreement on large and small scales (per [[Density to x_HI Surrogates vs State of the Art]]).

## Connection to Thesis

- **Relevant to P1?** Yes. It is the benchmark for small-scale accuracy.
- **Relevant to P2?** Not directly.
- **Thesis link:** the thesis's main weakness is k > 1 power, which CosmoUiT beats. See [[Density to x_HI Surrogates vs State of the Art]].

## Open Questions After Reading

> [!gap]
> Does the CosmoUiT small-scale advantage survive on binary x_HI rather than density-to-21cm maps? The target differs, so the comparison is indicative only.

## Citation

Posture et al. (2025). CosmoUiT: a vision transformer–U-Net hybrid for fast and accurate emulation of 21-cm maps from the epoch of reionization. JCAP. arXiv:2510.01121. (Author first names not checked.)
