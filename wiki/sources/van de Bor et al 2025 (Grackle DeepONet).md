---
type: source
title: "van de Bor et al 2025 — Using Neural Operators to Emulate Chemical Evolution"
created: 2026-10-28
updated: 2026-10-28
tags:
  - source/paper
  - domain/ml
  - domain/operator-learning
  - domain/simulation
status: seed
source_type: paper
author:
  - "van de Bor et al."
date_published: 2025
url: "https://arxiv.org/abs/2503.10736"
arxiv: "2503.10736"
published_in: "Open Journal of Astrophysics, vol. 8, July 2025"
confidence: low
key_claims:
  - "DeepONet-style neural operators emulate the Grackle chemistry solver used in cosmological hydrodynamics"
  - "Errors below about 0.6 dex in most cases, with speed-ups up to about 6×"
  - "Flags instability over iterative timesteps as an open problem"
related:
  - "[[Lu et al 2020 (DeepONet)]]"
  - "[[Rhizome Neural Operator Results]]"
  - "[[Simulation and Codes]]"
  - "[[Inference and ML]]"
---

# van de Bor et al 2025 — Using Neural Operators to Emulate Chemical Evolution

> [!key-insight]
> A cosmology-code precedent for operator emulators. Its open problem, instability over repeated steps, is the same failure the thesis's rhizome rollout has, and the thesis fixed it with random rollout lengths.

## Abstract / Overview

Emulates the Grackle chemistry solver with neural operators to speed up cosmological hydrodynamics. Recorded from the arXiv listing and a search summary only; not read in full.

## Key Results

- Errors under about 0.6 dex in most cases; speed-ups up to about 6× (per search summary).

## Connection to Thesis

- **Relevant to P1?** Background, as a neural-operator precedent in cosmology.
- **Relevant to P2?** No direct link.
- **Thesis link:** the iterative-instability warning matches the rollout findings. See [[Rhizome Neural Operator Results]], where random-T training made the rollout stable.

## Open Questions After Reading

> [!gap]
> Does the paper test rollout stability beyond a few steps, and does it use a training-length curriculum like the thesis's random-T fix?

## Citation

van de Bor et al. (2025). Bridging machine learning and cosmological simulations: using neural operators to emulate chemical evolution. Open Journal of Astrophysics 8. arXiv:2503.10736. (Author first names not checked.)
