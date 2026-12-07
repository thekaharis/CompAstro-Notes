---
type: meta
title: "Operation Log"
updated: 2026-10-17
---

# Operation Log

*Append-only. New entries go at the TOP.*

---

## [2026-10-28] ingest | Operator-emulator literature pass (abstract-level)

**Sources**: arXiv 2205.02191, 2411.11348, 2402.16845, 2511.08219, 2503.10736, 2510.01121. Found via web search only; no PDFs in `.raw/`, full texts not read.

**Created**: [[Tripura & Chakraborty 2022 (WNO)]], [[Qin et al 2024 (Local-FNO Microclimate)]], [[Liu-Schiaffini et al 2024 (Localized Kernels)]], [[Rost et al 2025 (FNO Radiative Transfer)]], [[van de Bor et al 2025 (Grackle DeepONet)]], [[Posture et al 2025 (CosmoUiT)]]. All `confidence: low`, `status: seed`.

**Updated**: index (Neural Operator Architectures, new astro-emulators subsection).

**Not added**: 2503.11261, 2509.05096, 2508.13261 (non-operator NN emulators); 2503.05598 (general neural-operator review).

**Open**: Author first names for Qin, van de Bor, Posture not verified. The WHNO page lists "M. Pérez Cuadrado et al."; the arXiv search summary listed Cavallazzi, Pérez Cuadrado, Pinelli for 2511.07347, so the author order needs checking. Not edited.

---

## [2026-10-17] update | Rhizome: two-level model with random T

**Sources**: `rhizome-neural-operator` (`94639f4` random rollout lengths incl. two-level, `658e0a6` rollout diagnostic) — runs `runs/rhizome_mf2d_w64_structured_all_unetC{,_pw0.03_px0.03}_Trand3-6{,_both}/` and the cancelled `..._Trand2-6/`, `runs/eval3d/rollout_diagnostic_two_level{,_randT,_randT_both}/`, `runs/eval3d/native_cyl/`.

**Updated**: [[Rhizome Neural Operator Results]] (key findings, §6.16 recommendation, new §6.17, open items, artifacts), [[Rhizome Neural Operator Figures]] (§10, 6 figures), index, hot.

Fixed-T two-level models degrade beyond their trained length (+23% to +196%), and C's full-resolution level oscillates in a 32% two-cycle. Random T stabilizes exactly the levels it is applied to. Plain loss with random T at both levels gives the best model of the project: val 0.02014, test 0.0863 / 7.55 mK, both levels T-independent. With both power terms there is a trade-off: fine-only random T has the best pixel accuracy (val 0.02337) but an unstable coarse level; both-level random T is stable with the most realistic spectra (absorption-era $T_b$ 84% of native cells within ±10%) at a 4–9% pixel cost. A first attempt with T ∈ {2..6} at both levels plus power terms was unstable and cancelled.

---

## [2026-10-14] update | Rhizome: random-T training and smaller step size

**Sources**: `rhizome-neural-operator` — runs `runs/rhizome_mf2d_w64_structured_all_{Trand3-12,T12_dt0.25}/`, rollout diagnostic `runs/eval3d/rollout_diagnostic_dt_randT/`.

**Updated**: [[Rhizome Neural Operator Results]] (key findings, §6.16, open items, artifacts), [[Rhizome Neural Operator Figures]] (§10, 1 figure), index, hot.

Training with a random T ∈ {3, …, 12} per batch makes the rollout stable: the prediction is identical from t ≈ 5 to 60, the state settles within ~4 updates, and the validation score is the best single-level one (0.02088, −2.2%), at no cost. Halving the step size (T = 12, Δt = 0.25) weakens the residual two-cycle but leaves the degradation beyond the trained T. Random T is recommended as the default.

---

## [2026-10-14] update | Rhizome: updates below 3, frozen gates, two-level rhizome, rollout dynamics

**Sources**: `rhizome-neural-operator` (branch `slicewise-2d-multifield`) — runs `runs/rhizome_mf2d_w64_structured_all_{T1,T2,T1_dt1,gates_frozen_seed0,gates_frozen_seed1,unetA..D,unetB_pw0.03_px0.03,unetC_pw0.03_px0.03}/`, `runs/eval3d/native_cyl/`, `runs/eval3d/rollout_diagnostic{,_cycles}/`; new `RhizomeUNet2d`, `--gate-mode`, `--random-updates`, `ebm21cm/rollout_diagnostic.py`.

**Updated**: [[Rhizome Neural Operator Results]] (key findings, §6.10 extended, new §6.14–6.16, open items, artifacts), [[Rhizome Neural Operator Figures]] (new §10, 5 figures in `figures/rhizome-two-level_20261014/`), index, hot.

- §6.10: T = 1 / 2 cost only 3–4% / 1–2% in test RMSE; one full update without recurrence is within 5% of the best.
- §6.14: gates frozen at the initial state cost ~2% (two seeds); the gating itself (no-gates arm) is still untested, and kernel + inputs cannot explain the advantage over fno.
- §6.15: two-level rhizome with a spectral coarse level and a compact R = 2 fine level is the best plain-loss model (−3% val, half the parameters, no high-k $x_\text{HI}$ deficit); no gain with the power terms.
- §6.16: models use a trained transient (best at their T, degrade beyond, except T = 10); beyond the horizon the state ends in a small two-cycle, an overshooting step; Δt = 0.25 and random-T runs in progress.

---

## [2026-10-13] update | Rhizome: gating mechanism on real slices

**Sources**: `rhizome-neural-operator` at `87d7bcb` — `ebm21cm/mechanism_mf.py`, `ebm21cm/mechanism_avg.py`; outputs `runs/eval3d/mechanism{,_pw_px,_avg}/`.

**Updated**: [[Rhizome Neural Operator Results]] (key findings, new §6.13, artifacts), [[Rhizome Neural Operator Figures]] (new §9, 11 figures in `figures/rhizome-mechanism_20261013/`), index, hot.

Gate re-weighting $M_t(j)$ of a receiver's incoming connections, for the plain and the both-power-terms models: single-slice maps on 4 test slices and radial averages over 7,217 receivers in 120 test slices. The gates extend the bare kernel's 3.6 Mpc half-width to 10–25 Mpc (ionized cells furthest); receiver gates open in ionized gas and keep opening there over the updates, while front and neutral cells settle after 2–3 updates. The power-loss model gates ~2× more strongly and more locally at fronts (3.5× / 9 Mpc vs 2.0× / 14 Mpc). The ring seen in single power-loss maps is not general.

---

## [2026-10-13] update | Rhizome: local kernel, number of updates, history ablation, native-resolution cylindrical power

**Sources**: `rhizome-neural-operator` at `46f0731` — runs `runs/rhizome_mf2d_w64_structured_all_{R1,R2,R3,R4,R6,R8_rank16,T3,T10,T6_seed1,nohist_xhi,nohist_tb}/`, `runs/eval3d/kernel_radius_bench_a100*.json`, `runs/eval3d/native_cyl/`; new `ebm21cm/native_cyl.py`, `plot_cyl_error.py`, `bench_kernel_radius.py`, `LocalConv2d` in `model/rhizome.py`.

**Updated**: [[Rhizome Neural Operator Results]] (key findings, new §6.9–6.12, open items, artifacts), [[Rhizome Neural Operator Figures]] (new §8, 6 figures in `figures/rhizome-cyl-power_20261013/`), index, hot.

- §6.9: a radius-restricted real-space kernel never matches the Fourier kernel (+62% at R = 1, +12–13% at R = 4–6; best R = 8 rank 16 at +6.5%), and at equal training cost (R ≈ 2–3) it is 19–36% worse.
- §6.10: T = 3, 6, 10 are within 2%; two T = 6 seeds agree to five digits on validation; T = 3 trains in 60% of the time.
- §6.11: dropping the emulated $x_\text{HI}$ history costs 15% (both fields lose 10–30% of small-scale power at z ≈ 11–14); dropping the $T_b$ history costs 2%.
- §6.12: at native LOS resolution UFNO loses power at k∥ ≳ 0.5 Mpc⁻¹, which the 512-point evaluation grid hid; the slice-wise rhizome with both power terms is within ±10% in 91–100% of $x_\text{HI}$ (k⊥, k∥) cells.

---

## [2026-10-12] update | Rhizome figures in the vault; x_HI small-scale power loss

**Sources**: `rhizome-neural-operator/runs/eval3d/` (`h2h_rhizome_all_vs_ufno/`, `slicewise2d_mf_xhi_power_loss/`, `slicewise2d_mf_wide_vs_mf/`, `smooth_u_test/`, `mode_weights/`, `rhizome_w48_cont10_vs_fno_whno_es/`, `rhizome_mf_C_B_vs_fno_histtb/`, `slicewise2d_w64_fnosplit_vs_3d/`, `ps_plane3d_best.png`); `runs/rhizome_mf2d_w64_structured_all_pw0.03_px0.03/`, `runs/probes/paired_px_vs.py`.

**Created**: [[Rhizome Neural Operator Figures]] — 49 figures copied to `thesis/findings/figures/rhizome-results_20261012/`, with captions.

**Updated**: [[Rhizome Neural Operator Results]] (figure links per section, key findings, new §6.8, open items, artifacts), index, hot.

The figure note covers the best rhizome vs UFNO head-to-head (physical metrics, power spectra, bubble sizes, fronts, cone pages, error maps, slices, detailed pages, strips), the coherence-vs-power plane, the mode-weight diagnostic, the absorption-era $T_b$ tests, the power-loss variants, slice-wise vs 3-D and the 3-D rhizome runs. §6.8: adding the small-scale power term on $x_\text{HI}$ (λ = 0.03, on top of the $T_b$ term) roughly halves the high-k $x_\text{HI}$ power deficit (active k > 1 error 0.163 -> 0.089; latest stage 0.59 -> 0.15) and gives the closest $x_\text{HI}$ value distribution of all models, keeps the absorption-era $T_b$ fix (+1.3σ), and costs 2–4% per-voxel RMSE, slightly lower small-scale coherence and +18% reionization-era $T_b$ W1.

---

## [2026-10-06] update | Rhizome: small-scale T_b power loss fixes the absorption-era excess

**Sources**: `rhizome-neural-operator/runs/rhizome_mf2d_w64_structured_all_pw0.03/`, `runs/eval3d/slicewise2d_mf_power_loss/`, `runs/probes/paired_pw_vs_all.py`, `runs/probes/tb_offset_pw.py`; evaluation-suite rewrite `ebm21cm/suite_cached.py`.

**Updated**: [[Rhizome Neural Operator Results]] (key findings, §6.3 conclusion, new §6.7, §7 suite timing, open items, artifacts), index, hot.

A loss term on the per-slice log ratio of small-scale $T_b$ power (λ = 0.03) brings the absorption-era power deviation from +24.8σ to +1.5σ, better than the 3-D rhizome (+4.1σ). It also improves $T_b$ power at all stages, bubble sizes (−14%), τ_e (−20%) and the b₁ pull, at a 4–8% per-voxel RMSE cost and slightly worse edges. That is a perception-distortion trade, so both variants are kept. λ = 0.1 was worse on both counts. The evaluation suite is now parallel and cached per model: 2 h 22 min -> 35 / 26 min, byte-identical outputs.

---

## [2026-10-05] update | Rhizome: absorption-era T_b tests, T_b offsets, wide context, inference speed

**Sources**: `rhizome-neural-operator/runs/eval3d/{smooth_u_test, slicewise2d_mf_wide_vs_mf}/`, `runs/probes/tb_offset*.py`, `runs/probes/paired_wide_vs_all.py`, `runs/eval3d/bench_inference_mf_{a100,h200}.json`.

**Updated**: [[Rhizome Neural Operator Results]] (key findings, §6.3 rewritten, new §6.5 and §6.6, §7 cost, open items, artifacts), index, hot.

The absorption-era T_b excess of the slice-wise model survives more data, LOS smoothing of the spin variable (removes it only by destroying real structure: T_b RMSE +40–110%) and ±128-cell context (worse, +36σ). It is concentrated in quiet slices; a power-spectrum loss term is next. A third of pre-reionization T_b error is a per-cone constant offset shared by all model families, information-limited by the history emulator. Wide context improves only the reionization duration and is not adopted. With GPU input building and prefetched reads the best model runs a full cone in 5.5 s (A100) / 3.7 s (H200), faster end to end than both 3-D models.

---

## [2026-10-04] update | Rhizome: multi-field slice-wise 2-D, all-cones training, mode weights

**Sources**: `rhizome-neural-operator/runs/eval3d/{slicewise2d_mf_vs_3d_mf, slicewise2d_mf_all_vs_mf, h2h_rhizome_all_vs_ufno, mode_weights}/`, `runs/rhizome_mf2d_w64_structured*/`, `runs/probes/paired_mf_all.py`.

**Updated**: [[Rhizome Neural Operator Results]] (new §6, key findings, cost, open items, artifacts), index, hot.

The multi-field slice-wise 2-D rhizome is the best variant. It beats the 3-D rhizome C on every $x_\text{HI}$ morphology metric and on $T_b$ during reionization, ties on τ_e and timing, and beats fno's best on everything except absorption-era $T_b$ power. Training on all 6,600 cones (6,169 usable) improves it significantly on all paired metrics (Wilcoxon p ≤ 1e-8) but leaves the absorption-era excess power at +25σ: a structural, per-slice spin-factor effect. LOS smoothing of u is being tested. The rhizome's Fourier kernel shows no spectral bias.

---

## [2026-10-03] ingest | Rhizome neural operator results

**Sources**: `rhizome-neural-operator/runs/` (2-D sweep and final runs, `rhizome3d/`, `rhizome3d_mf/`, `eval3d/` suites, inference benchmarks), `data/eval_cubes/rhizome*`.

**Created**: [[Rhizome Neural Operator Results]]. **Updated**: index (Findings), hot.

Consolidates the rhizome campaign: 2-D sweep (LOS bands carry the gain: single slice 0.174 → all bands 0.112 mixed-slice RMSE), 3-D native-window $x_\text{HI}$ (w48 + warm restart 0.0594 vs fno 0.0684), multi-field A0–C (C 0.0495 / 5.79 mK vs fno 0.0560 / 6.54), the physical suites, the MSE-through-sigmoid explanation of fno's τ_e bias, and the slice-wise 2-D reconstruction that beats native 3-D on the same 1,600 training cones. Multi-field slice-wise 2-D run in flight.

---

## [2026-09-24] update | cnn/swhno full validation

**Sources**: `checkpoints/3d_xhi/los_windows/contiguous_cnn_swhno_2000_w4e30_s0/val_full_metrics.json` (job 5101370).

**Updates**: [[Native LOS Window Training]] §2-§3, index, hot.

The native-window `cnn/swhno` run's end-of-run evaluation on all 200 validation cones is **0.00777** (r 0.969), against a best 40-cone subset score of 0.00886 at the same checkpoint. The full/subset ratio is 0.88 here, after 0.82 (r3) and 1.09 (`cnn/whno`). Three runs, two directions: the subset is not a calibrated proxy for the full split, and runs should be ranked on the full evaluation only. Test MSE (0.00714) was already recorded.

---

## [2026-09-24] lint | Renamed irregularly named notes to descriptive titles

| old | new |
|---|---|
| `findings/23.md` | [[FNO Lightcone Experimental Findings (2026-06-06 Draft)]] (older copy of [[FNO Lightcone Experimental Findings]]; frontmatter title updated) |
| `findings/FINDINGS-2026-07-21.md` | [[Auto-Generated Findings Report 2026-07-21]] |
| `notes/FINDINGS-2026-07-26.md` | [[Auto-Generated Findings Report 2026-07-26]] |
| `findings/sota_comparison.md` | [[Density to x_HI Surrogates vs State of the Art]] |
| `findings/xhi2d_all_variants.md` | [[2-D x_HI Variant Leaderboard (35 Runs)]] |
| `notes/NOTES-contrast-map.md` | [[Contrast Map Working Notes]] |
| `planning/LOCAL_FNO.md` | [[Windowed Local-FNO U-Net Design Note]] |
| `report/README-neural-operator-package.md` | [[Neural-Operator Report Package Guide]] |
| `planning/Meetings/04.05.2026.md` | [[Meeting 2026-05-04]] |
| `planning/Meetings/Meeting.md` | [[Meeting Notes July 2026 - Bubble Sizes and LoReLi]] (undated; first committed 2026-07-28) |

References in pages updated to wikilinks: [[Loss Objective and Operator Basis Sweep]], [[Hedging Bias of Pointwise Losses]], [[Walsh-Hadamard Neural Operator]], [[Contrast Map]], [[Contrast Map Sharpening]], [[LOS-Monotone Theta Key in 3-D]], [[Windowed Local-FNO U-Net Findings]], [[Windowed Local-FNO U-Net Plan]], index (new "Reports, Working Notes and Meetings" section). Stale links to the old vault path `Thesis/FNOs/LOCAL_FNO.md` now point at the design note.

**Deleted** (at Haris's request): the two empty (0-byte) untitled notes `thesis/Unbenannt.md` and `thesis/Unbenannt 1.md`.

**Not changed**: past log entries (append-only; they record the names as they were); `.raw/reports/` source copies and links to them; the generated table `findings/figures/operator-benchmark_20260728/xhi2d_all_variants_table.md` inside a figure bundle; Repo-side files in `fno-21cm` keep their names; `util/make_findings_report.py` would write any new report under the old naming scheme.

---

## [2026-09-24] ingest | Native LOS windows, multi-field data, excursion set, history emulator (work of 2026-09-14 to 2026-09-24)

**Sources**: `fno-21cm` commits 7f63cbb, c412c25, 2eedba6, e25fb06, d34c2f1, 7c5b8cc, 57a9d26 (branch `codex/frequency-mixing-transform`); repo notes `notes/multifield-data-configuration.md`, `notes/los-window-sampling.md`, `experiments/multifield/pilot_report.md`; jobs 4923961, 4929874, 4952130/1, 5096595, 5101369-72, 5101442, 5144031, 5144754, 5144829, 5145857-62, 5148078, 5158645.

**Updates**: new [[Multi-Field 21cmFAST Data]], [[Native LOS Window Training]], [[Excursion-Set Diagnostic]], [[Global Reionization History Emulator]], [[Excursion-Set Input Layer]], [[Transverse Symmetry Augmentation]]; [[Laplace Neural Operator Port]] gains a 3-D section; [[Excursion Set Formalism]] gains an "In This Project" section; index, hot.

**Data.** Four plain fields (density, $x_\text{HI}$, $T_b$, LOS velocity), agreed with Codex on 2026-09-14. Velocity is comoving $dx/dt$ in Mpc/s (established empirically: coefficient/$fH$ = 0.997-0.998, flat in z). Plain $T_b$ is real-space but already includes the dv/dr optical-depth term. Ionized $x_\text{HI}$ is exactly zero. Each lightcone tiles one periodic box ~16 times along the LOS. 33 cones with NaN $T_b$ (0.5%) are excluded from every mapping. A 256-point cache was built (398 GiB), then a chunked native mirror (1.3 TB) that makes window reads 20x faster.

**Training.** Native-LOS windows avoid the 256-point grid, which the round-trip bound shows causes 60-98% of end-to-end error. Best: contiguous `cnn/fno`, test 0.00596. `cnn/whno` and `cnn/swhno` from the 3-D winners finish at 0.00716 / 0.00714. `cnn/lap4` runs out of memory. Multi-field windows are running.

**Diagnostics.** With an oracle barrier, 21cmFAST's sharp-k excursion set beats the network late in reionization and loses early. Every run reionizes the earliest test cone too late (regression to the mean in parameters -> timing); a global-history emulator trained on 5,322 dense histories fixes the timing, but hard re-levelling erases real slice-level structure. Both are now optional input channels; three single-change `cnn/whno` runs are queued (augmentation, excursion set, history).

**Corrections recorded on the pages.**
- The pilot's $x_\text{HI}$ round-trip figure (0.0037) came from a near-uniform neutral cone; on ionized cones the loss is 25-64x larger (dated section in [[Multi-Field 21cmFAST Data]]).
- Mid-run I told Haris that `cnn/whno` matched the old `cnn/fno`. That came from subset validation; the full evaluation shows it ~20% worse ([[Native LOS Window Training]] §3).
- I also said the 40-cone subset was ~1.2x harsher than the full split, from a single run; on the next run it was easier.
- I once attributed the "25-64x" figure to network loss on ionized cones. It is grid round-trip loss.

**Pitfalls worth keeping**: `np.polyfit` in float32 on millions of points silently corrupts slopes (default rcond ~ len*eps); `sbatch --export` splits on commas; pilot cone selection must span the target's dynamic range and check finiteness at full resolution; sharp-k radii above $L/2\pi$ give a constant field.

---

## [2026-09-15] measure | The Laplace operator clears the replicate floor -- the first architecture change in the campaign to do so

**Sources**: `fno-21cm` -- jobs 4922105-10 and 4931776-81 (`checkpoints/2d_xhi/fno_lap/*`, pole counts 2/4/8/16 x 3 seeds), control and mixing arms 4921861-69. Diagnostics: 4934131 (representative viz), 4934109 (P(k)), 4934153 (edge). New `viz/edge_metrics_xhi2d.py`, `viz/seal_truncated_run.py`, `viz/compute_final_report.py`.

**Updates**: new [[Laplace Operator on 2-D x_HI]]; [[Laplace Neural Operator Port]] marked resolved; index, hot.

**Headline**: the pole-residue operator in the global slot beats a matched-seed `fourier`/`fourier` control by **-0.0056 to -0.0057 val_l2** at a matched epoch 50, for pole counts 2, 4 and 8. Against the sd 0.0002-0.0009 replicate floor that is ~**6x**, and **every seed of every arm is negative**. For contrast, frequency mixing on the same control gives -0.0013 with mixed signs and a mean carried by one seed.

**The pole budget does not matter between 2 and 8** (-0.0056/-0.0057/-0.0057, differences smaller than the per-seed spread); `p16` is mildly worse. Two poles per axis buy the entire effect, so the gain is the pole-residue **form**, not the resolution of many poles -- and the cheapest configuration is as good as any.

**Confirmed on an independent metric family** by running the trainer's own `final_report` over the recorded split: val_rmse **0.1446 vs 0.1741** (-17%), test_rmse -16%, mean x_HI MAE -22%.

**What it is not.** Boundary-band total squared error falls 29%, but near-front L2 improves only 5-9%, the H1 (gradient) bands are identical to four decimals, and the error *fraction* within 5 Mpc is **higher** for Laplace. The representative slices agree: positions and topology are right, and the residual error is thin dipole rings at every bubble wall with soft interiors. **This is not a front-sharpness fix**; the standing [[Hedging Bias of Pointwise Losses]] is untouched.

**Two of my own predictions failed.** I expected the pole count to matter -- it does not. And when queuing I argued 2-D was "not a fair test of the method's actual claim" because these slices have no time-like axis, LNO being built for non-periodic transients. It works here anyway, and **why** is now the open question. Until that is answered this is an empirical result, not an understood one. The obvious next test is an ablation zeroing the transient term.

**Caveats carried into the page**: no run reached its 100-epoch budget (all killed by the 8 h wall, so the matched-epoch comparison is the only defensible one); every diagnostic uses **epoch-50 weights, not the arm's best** (epoch 63, 0.0015 better) because periodic checkpoints land every 25 epochs and the run died at 66; diagnostics are seed 0 only; and the two high-k power-ratio metrics **disagree in sign** about which model is closer to truth, so neither is quoted as settled.

**Cost**: 3-4x a Fourier epoch. A per-channel Python loop in `_steady_field` is the suspect and is an implementation cost, not intrinsic. Worth optimizing before the 3-D follow-up, which is where the method's own claim can finally be tested.

---

## [2026-09-14] build | Two operators beyond diagonal-in-frequency: mixing, and pole-residue

**Sources**: `fno-21cm` branch `codex/frequency-mixing-transform` (commit 153798a); new `laplace_operator.py` + `tests/check_laplace_equivalence.py` ported from `github.com/qianyingcao/Laplace-Neural-Operator`. Jobs 4921861-4921869 (mixing, running) and 4922105-4922110 (Laplace, queued).

**Updates**: new [[Frequency-Mixing Operator]] and [[Laplace Neural Operator Port]].

**No results yet** — both pages are method + verification + pre-registered expectations, written while the runs are in flight.

**Why both matter**: every operator in the campaign so far is *diagonal in frequency* and they differ only in which basis is diagonalized. Frequency mixing breaks the diagonality; LNO replaces the multiplier with a pole-residue response that can represent non-periodic transients. LNO in particular is the one basis [[Learned Waveform Basis Operator]] could not have found — that search was over dilations and phase shifts of a mother waveform, which cannot produce a decaying exponential.

**Frequency mixing, verified**: the synthesis net is zero-initialized, so at step 0 the operator is *exactly* a plain FNO — confirmed in float64 at `max abs(diff) = 0.000e+00`, residual Frobenius 0.0. A mixing run and a Fourier control at matched seed are the same function at step 0, making this the best-controlled paired contrast in the campaign. Cost measured on the real A100 runs: **+2%** per epoch at the bottleneck, **+22%** in the windowed local branch.

**LNO, ported**: the reference implementation is `O(C^2 * prod(M) * prod(N))` — 0.23 GB at their published 50x50 size, **115 GB** at ours. Both offending tensors are outer products over the mode axes, so the pole sums can be taken before the grid contraction and neither needs to exist; cost falls to `O(C^2 * max(prod(N), prod(M)))` and **1 GB** measured. Equivalence against a literal transcription of `PR2d` holds at **3e-16 to 6e-16 relative** across three configurations — machine precision, so this is LNO and not something LNO-shaped.

**Two precision traps worth remembering**: `Module.double()` does not convert **complex** parameters (they are not `is_floating_point()`), and `torch.fft.fftfreq` returns **float32** by default. Either one silently caps an operator at single precision.

**A correction to my own diagnostic**: I had flagged the Fourier baseline's `weights2` as possibly dead, on a zero gradient. It is healthy — the probe used a `.sum()` loss, and `sum(irfftn(out))` depends only on the DC bin, so every non-DC gradient is structurally zero. Under a proper loss both quadrants get gradients of 353 and 360. No bug.

**Pre-registered**: a result has to clear a paired mean of about -0.001 val_l2 against the `fno_fno` control to be distinguishable from the sd 0.0002-0.0009 seed floor. Noted in advance that the 2-D task has no time-like axis, so it is not a fair test of LNO's actual claim; the LOS axis of the 3-D task is.

---

## [2026-09-13] analyse | The learned basis rediscovers Fourier: four inits, one destination

**Sources**: `fno-21cm` — jobs 4902218/19/21 and 4905501/02 (identity ablation, `checkpoints/2d_xhi/{id_fno,id_lwf}/`), jobs 4899328-33 (separate transform), the 21-run seeded control matrix. New `IdentityOperator` in `operators.py`, positional grid embedding in `models_zre_2d.py` / `local_fno_3d.py`, figures under `figures/shared/diagnostics/waveforms/`.

**Updates**: new [[Learned Waveform Basis Operator]]; pointers from [[Square-Wave Basis for Ionization Fields]], [[Structured-Transform Operator Findings]], index.

**Question**: the Walsh results motivated a square-wave basis for a two-phase ionization field. Given a *learned* mother waveform instead, what basis does the model actually pick?

**Headline**: **Fourier, from every direction tried.** With the local branch replaced by an identity operator so the global slot is the only operator left, the bottleneck mother table converges to a sine from sine (fixed point), square (0.914 → 0.9997), sawtooth (0.781 → 0.9995) and random (partial, one axis 0.9972), independently on both spatial axes.

**Three checks against trivial explanations**: (1) the resampler keeps 15 harmonics at $k=1$ — the full Nyquist budget for a 31-bin table — so a square was fully representable and held no shape it could not have kept; (2) the table norm is conserved to 1.5-5% while the shape changes completely, the square's peak going 1.0 → 1.42 $\approx \sqrt{2}$, exactly the equal-RMS sine, so the motion runs along the sphere as the parametrization's gauge invariance predicts; (3) x and y are independent parameters and agree to four decimals.

**Both halves of the result matter.** Positive: Fourier is the optimum within this candidate family on 2-D $x_\text{HI}$, *demonstrated* by convergence rather than assumed — and the square-wave intuition does not survive contact with a basis that can choose. Negative: every arm scores within 0.0013 of a plain FNO at 715 k vs 779 k parameters, so the adaptive basis has no headroom on this task.

**Also settled**: separate analysis/synthesis banks are a clean null (square +0.0002, sawtooth -0.0005, both inside the floor) *despite* the banks genuinely diverging — to r = 0.67 at encoder0, while the bottleneck stays at 0.99. The freedom is used at the shallowest slots and ignored where it would matter. And deleting the windowed local branch costs at most one floor width while running **~4x faster** on 13% fewer parameters — the second time the window loop rather than the weight count has proved to be where the compute goes.

**A prediction of mine failed and is recorded as such**: I expected the sawtooth's jump discontinuity to be a representational barrier and predicted it would stall near 0.89. It went to 0.9995. The barrier is the local branch, not the discontinuity — with a windowed local operator present the same sawtooth does stall at ~0.89 across three seeds.

**Caveats**: single seed per identity arm; 2-D and bottleneck only; the §3 divergence is measured on mother tables, not effective post-QR bases; the identity arms carry grid embedding and the references do not, so the local-branch cost is really "local branch minus grid embedding".

---

## [2026-09-12] analyse | The U-FNO's 3-D advantage is transverse, not line-of-sight

**Sources**: no new runs — cylindrical reanalysis of `figures/shared/eval/final_eval/matrix/ps/ps_results.npz` (`cyl_ratio_med`, `cyl_r_med`, 200 cones). New script `viz/cyl_anisotropy_decomposition.py`; outputs `figures/shared/eval/final_eval/matrix/ps/cyl_anisotropy_decomposition.{png,csv}`.

**Updates**: new §7.1 in [[3-D Operator Matrix Final Results]], plus §8 point 6 and one Open item closed; pointer added to [[LOS Bandwidth as the 3-D Bottleneck]].

**Question**: the U-FNO's two headline 3-D wins — front width 8.73 vs 25.34 Mpc for `fno/whno`, and best $P(k)$ coherence — are both naturally read as line-of-sight wins, and [[LOS Bandwidth as the 3-D Bottleneck]] says $z$ is where the spectral headroom is. Were *all* of the gains in $z$?

**Method**: split the cylindrical error into amplitude $|\log_{10} P_\text{pred}/P_\text{truth}|$ and decoherence $1-r(k)$, then decompose U-FNO's advantage over each of the other eight matrix models into $k_\parallel$ and $k_\perp$ main effects plus a residual (two-way variance shares, averaged over the three redshift slabs).

**Headline**: **no.** Across all 18 comparisons $k_\parallel$ never explains more than **14.9%** of the advantage structure and usually under 7%, while $k_\perp$ carries **43–94%**. The amplitude advantage is a horizontal band (flat in $k_\parallel$) and the coherence advantage a vertical stripe at the highest $k_\perp$. The hypothesis fails on its own predicted signature — the observed pattern is the transpose of a LOS-concentrated gain.

**Why this fits**: the U-Net path is an *isotropic* 3-D convolution, and the same `cnn` local slot wins on Darcy, which has no line of sight. $z$ determines where a general capability pays off in these lightcones, not what the capability is. It also closes the §3 null — transverse-only edge losses did nothing for U-FNO (8.728 → 8.736) because the U-Net path had already saturated the transverse direction, while `fno/whno` still had 25.34 → 19.86 Mpc to gain.

**Caveats**: the $k_\parallel$ grid only reaches $0.16\ h\,$Mpc$^{-1}$ against 1.9 for $k_\perp$, so a LOS gain at $k_\parallel > 0.2$ would be invisible — the claim holds only within the sampled band. The front-width win stands and is still LOS geometry, but it shows up as broadband low-$k$ phase accuracy rather than a $z$-specific capability. And U-FNO is not the cylindrical leader: `cnn/swhno` and `cnn/whno` beat it on amplitude while it still leads everything on decoherence.

---

## [2026-08-23] analyse | Phase coherence, not small-scale amplitude, controls the bubble-size distribution

**Sources**: no new runs — reanalysis of `figures/shared/eval/final_eval/matrix/{ps/ps_results.npz, bsd/bubble_size_metrics.csv, rmse/rmse_r2.csv}` from the closed matrix. New scripts `Poster/euCAIF/make_coh_bsd_fig.py`, `Poster/euCAIF/make_mechanism_fig.py`.

**Updates**: new [[Phase Coherence and Bubble Size Bias]]; pointers added to [[3-D Operator Matrix Final Results]] §5, §7.

**Method**: correlate per-cell $P(k)$ diagnostics against the MFP bubble-size metrics across the 9 `localop` cells at the active stage (U-FNO carried as reference, excluded from fits). Rank correlations throughout, plus rank partial correlations controlling for RMSE and ionized-fraction error, a per-$k$-bin scan, and a level-crossing-rate ($\sigma_1/\sigma_0$) test of the proposed mechanism.

**Headline**: **the cross-correlation $r(k)$ at $k > 1\,\text{Mpc}^{-1}$ predicts bubble-size bias at Spearman $+0.88$ ($R^2 = 0.88$, zero bias at $r \approx 0.73$) and JS divergence at $-0.92$ — while the small-scale amplitude ratio predicts nothing** ($-0.27$, $p = 0.49$; partial $+0.35$ once $r$ is held fixed). This revises the §5/§7 reading: the local slot appeared to "set bubble size" because the local slots differ in how much *wrong-phase* power they inject, and the amplitude leader has no morphology claim to make.

**Mechanism, tested three ways**: (1) the per-$k$-bin correlation rises monotonically from $+0.73$ at $k = 0.036$ to **$+0.97$ at $k = 1.9$** — the signal really is at small scales; (2) at $\bar{x}_\text{HI} = 0.40$–$0.60$ every cell reproduces the ionized *area* to within 1–3% while the MFP bias spans $-0.006$ to $-0.487$, so the failure is **fragmentation of ionized regions, not under-ionization**; (3) the $k^2$-weighted level-crossing rate $\nu = \sigma_1/\sigma_0$ tracks the mean-MFP ratio at $\rho = -0.83$ — Walsh/SIREN cells at $\nu = 1.16$–$1.19$ (too many boundaries), CNN cells and U-FNO at $0.84$–$0.87$ (too few, hence bias $\ge 0$). The MFP estimator is a first-passage statistic, so the shortest obstruction scale dominates the mean.

**Caveat filed with the result**: the CNN cells' near-zero bias is partly cancellation — they under-produce boundaries and land near zero — so their real BSD evidence is the JS/Wasserstein, not the bias. $n = 9$ non-independent cells; pooling across stages inverts the sign (Simpson's paradox).

---

## [2026-08-17] measure | Inference cost of the matrix checkpoints; the parameter-efficiency headline is storage-only

**Sources**: `fno-21cm` — job 4584895 (`figures/shared/eval/final_eval/matrix/speed/`), new `viz/inference_speed_eval.py` and `viz/plot_inference_speed.py`, `speed` suite added to `slurm/final_eval_suite.sbatch`.

**Updates**: [[3-D Operator Matrix Final Results]] §1, §2.1 (new), §8.

**Method**: same trained checkpoints, forward pass only, one A100 80GB, batch 1, whole 140x140x256 cubes, `LOCALFNO_PATCH_CHUNK_SIZE=64` throughout, median of 15 timed passes after 3 discarded warmup passes with `cuda.synchronize()` around each. p16-p84 spread under 0.5% per model.

**Headline**: **parameter count carries no information about inference cost.** Pearson correlation between log-params and throughput is **0.011**; the rank correlation is mildly *positive* (Spearman 0.53). U-FNO carries **299x** the parameters of `swhno/swhno` and runs **60% faster**.

**This qualifies the campaign's parameter-efficiency headline.** `sfno/swhno` — within 2.3% of U-FNO's RMSE at 271x fewer parameters — is the **second slowest model in the matrix**, 1.7x slower than the U-FNO it undercuts on size. The saving is storage; the SIREN pays it back in compute by regenerating its kernel every forward pass. On inference cost at equal accuracy the recommendation is instead **`cnn/whno`**: 2.4x faster than U-FNO, 2.4x lighter on peak memory, +6.1% RMSE. `cnn/whno` and U-FNO are the **only two members** of the speed-accuracy Pareto front — every Walsh/SIREN cell is beaten on both axes at once.

**The global operator is free.** `fno/fno` and `fno/whno` time at **347.07 and 347.06 ms**, identical to 0.005%, across a 14.7 M parameter difference. The 2-D benchmark's "<1% between global slots" reproduces on trained 3-D cubes. Combined with §5's finding that the *local* slot sets bubble size: the local/global split governs cost and morphology, the global basis governs accuracy.

**Memory does not track parameters either**: U-FNO peaks at 10.3 GB, but the ~1 M-parameter `bw48om60` cells peak at 8.3 GB against 3.8 GB for the 2.6 M-parameter `whno/whno`. Activation shape and window chunking set peak memory.

**Caveat recorded**: `LOCALFNO_PATCH_CHUNK_SIZE` is a speed/memory knob only the windowed local operators have. It was held at the eval-config value rather than tuned per model, so those timings are movable in a way U-FNO's and the CNN's are not.

---

## [2026-08-17] ingest | 3-D matrix campaign closed; final held-out evaluation of every cell

**Sources**: `fno-21cm` — 27 completed `checkpoints_3d_*/metrics.jsonl`, final eval suite jobs 4580652–4580663 (`figures/shared/eval/final_eval/matrix/{rmse,bsd,edge3d,edgeslice,parity,ps}/`), loss-axis edge comparison (`figures/shared/eval/final_eval/lossaxis/`), transverse runs (`figures/3d_xhi/eval/edge_metrics_out/tsw_*_slice/`), regenerated `figures/summary/operator_variant_benchmark.json`.

**New page**: [[3-D Operator Matrix Final Results]] — the campaign result for the 3-D task.

**Headline**: `sfno/swhno` reaches **RMSE 0.0591 against U-FNO's 0.0578 with 271x fewer parameters** (748 k vs 202.9 M) on 200 held-out cones. The **Walsh–Hadamard global slot transfers from 2-D to 3-D** — the open question left by [[Square-Wave Basis for Ionization Fields]] — and the SIREN-generated variant (`swhno`) is the best global operator tested, beating plain Walsh by 11% *while being smaller*.

**Parameter counts corrected campaign-wide.** `numel()` counts a complex tensor as one number, which halved every FNO-family count and made Fourier and Walsh models incomparable. Counting complex weights as two reals: U-FNO **202.9 M** (not 102.2 M), `fno/fno` 20.4 M, `fno/whno` 5.71 M. All Walsh/wavelet models are real-valued and unchanged. Every size comparison in the campaign was understating the FNO family by ~2x.

**Cost is no longer predicted by size.** U-FNO is the largest model and the third fastest per epoch; `sfno/swhno` is 271x smaller and 2.6x slower (the SIREN regenerates the kernel each forward pass); the wavelet local slot costs **460 min/epoch** — 7.2x U-FNO — for last place. The `wno` row is the one cell that did not get its 20 epochs (cut at 12).

**The loss axis, measured on its own target at last.** The plain < hybrid < bsd < expwall ordering on `val_l2` now holds across all four architectures (the theta cell is the only one not consistently ordered: worst of all on U-FNO, marginally better than plain expwall on `fno/whno`). But `val_l2` is the metric these terms are guaranteed to lose on, and the front width was not measured until the end: **hybrid halves the U-FNO front width, 16.32 → 8.72 Mpc against truth 3.60, for 4% of val_l2**. Pure expwall without the L² anchor is worse on *both* axes than hybrid — the same anchoring result already found for BSD. That is an explicit frontier the thesis has to choose a point on, and it is bounded above by [[Warped LOS Grid Evaluation]]'s 12.7% cache sharpness ceiling, not by the objective.

**Four metric families, four different leaders.** RMSE → U-FNO. Bubble size → `cnn/swhno` (within 2% of truth at every stage 0.20–0.80, vs U-FNO +5.7%); the sign is structured — U-FNO oversizes, everything with a Walsh global slot and no CNN local slot undersizes by 35–43%, so the *local* operator sets bubble size. $P(k)$ amplitude → `swhno/swhno` (6.5% error at $k>1$) vs U-FNO's 48%. $P(k)$ coherence → U-FNO, which holds $r>0.9$ to 3–5x higher $k$ than any Walsh model. Phase coherence and amplitude fidelity are **anti-correlated across the matrix**; no model is good at both, which is a concrete new motivation for the untried FNO+WHNO ensemble.

**Universal, untouched**: every model is biased **+0.19 high at true $x_\text{HI}\approx0.05$** and unbiased above 0.90, flipping sign only at 0.40–0.56 — the asymmetric hedge of [[Hedging Bias of Pointwise Losses]], and its ordering tracks the RMSE ordering exactly. Nothing in the sweep trades accuracy for calibration in ionized gas.

**Transverse-only (XY-slice) edge losses**: negative for U-FNO (front width 8.728 → 8.736, i.e. nothing, for 4.7% val_l2), mildly positive for `fno/whno` (25.34 → 19.86 Mpc for 5.1%). Unexplained asymmetry; plausibly the U-FNO's U-Net path already resolves the transverse direction.

---

## [2026-08-10] ingest | BSD auxiliary loss works; 3-D leaderboard re-scored on a 20-epoch cap

**Sources**: `fno-21cm` — runs 4485729/30/31 (seed-matched ufno expwall/hybrid/bsd), BSD evaluation job 4494775 (`figures/3d_xhi/eval/bubble_size_out/ufno_trio/`), `losses.py` `GranulometrySpectrum`, all completed 3-D `metrics.jsonl`.

**New page**: [[Granulometry (BSD) Auxiliary Loss]] — positive.

**Headline**: the granulometry term halves the bubble-size bias (+0.060 -> +0.029) for 6.5% of val_l2. It is the first auxiliary loss in the campaign to improve its target metric; expwall, theta and BSD all cost whole-volume accuracy, but only this one buys something measurable back.

**Leaderboard re-scored.** Section 3 of [[Loss Objective and Operator Basis Sweep]] now caps **every** run at its best epoch <= 19, so a 20-epoch cell and a 100-epoch cell compete on equal budget. This moves numbers that were previously headline: `ufno_16modes_weights_viz` was the leader at 0.0397 on epoch 91 and is **0.0478** within 20 epochs; `archive/checkpoints_3d_ufno` reads 0.0426 rather than 0.0408. The U-FNO floor holds either way -- the top six rows are all U-FNO -- but the cost picture changes: `ufno_plain_gnorm` reaches **0.0467 in 20 epochs / 21 h** where `localsirenfno_bw48om60_l2only` needed 50 epochs / ~71 h for 0.0453, and only 0.0488 on equal budget. 30 completed runs; still-training and warped256 rows excluded.

**Loss ordering, now consistent across three architectures** (ufno, fno_whno, whno_whno): plain L2 < hybrid < bsd < expwall < expwall+theta on whole-volume metrics. Every added term costs; only BSD returns anything on its own axis.

---

## [2026-08-06] ingest | 3-D matrix campaign: BatchNorm defect found and fixed; theta key pre-registration answered

**Sources**: `fno-21cm` at `ce8f385` — live 3-D architecture x loss matrix (runs 4425979–4457034), `checkpoints_3d_*/metrics.jsonl`, `logs/watch-3dmatrix.log`, `notes/NOTES-contrast-map.md` §8, checkpoint introspection of `checkpoints_3d_ufno_hybrid/best_model_state_dict.pt`.

**New pages**
- [[U-FNO BatchNorm Train-Eval Mismatch]] — closed, positive.
- [[LOS-Monotone Theta Key in 3-D]] — open, negative so far.

**Headline**: U-FNO's default `batchnorm` is unusable at batch size 1 in 3-D. Training loss was normal while `val_l2` was 4.6x worse; the cause was located in the saved checkpoint (31/32 channels of `unet3.conv3_1` with `running_var` below `eps`, a 28.6x train/eval scale discrepancy) rather than by ablation. Switching to `UFNO_NORM=groupnorm` made U-FNO the **best completed cell of the matrix** — val_l2 0.0471 / val_h1 9.15 in 23.6 h, against fno_whno-plain 0.0611 / 10.97 in 53.1 h.

**Theta**: §8's pre-registered stop condition fired on both architectures at epoch 1. `key_jitter` ~0 means the per-slice means are already monotone, so LOS isotonic smoothing has no jitter to remove and the key error is bias. `frac_band` fell 0.5% -> 0.1%, i.e. 2-10 of 2048 refit slices in the responsive band. Runs left going at the owner's request to inspect predictions qualitatively.

**Also measured, not yet filed as pages**
- fno_whno row completed: plain 0.0611 / 10.97 beats hybrid 0.0650 / 11.63; `sat_low` stays exactly 0 for plain but drifts to 0.063 for hybrid. The expwall term helped at epochs 3-6 and cost slightly by epoch 19.
- Wavelet local operator is **~3x slower per epoch** (459 min vs fourier 151, hadamard 120) and cannot finish 20 epochs inside the 96 h walltime. Cause is implementation, not mathematics: `wavelet_operator.py` does 14 `_split_axis` + 14 `_merge_axis` strided slice/scatter operations per forward at `levels=2`, ~170-200 small kernels per call against ~3-5 for the cuFFT path. Its strong epoch-0 result did **not** persist (5.3% epoch-1 gain vs 27-32% for the others).
- whno_whno (hadamard/hadamard) trains at 120 min/epoch and **12.4 GB peak** — small enough for an A30, unlike the 22-25 GB cells.

**Infrastructure**: `fno_21cm_3d.py:415` crashed every non-Fourier architecture (whno_whno, wno_whno — 6 of 12 matrix cells) because `SpectralWeightHistory.record(-1)` sat outside the try/except written for exactly that case. Fixed in `fc53545`, verified in production. Two separate sick-node incidents (gpu2-05, gpu2-03) destroyed 15 queued jobs with `ExitCode 0:53` in seconds; both nodes self-recovered within the hour and no exclusions were used.

**Note relocation**: repo notes consolidated into `fno-21cm/notes/`; `wiki/thesis/notes/NOTES-contrast-map.md` refreshed from 13 KB to the current 28 KB version (it was missing §7 and §8).

---

## [2026-07-28] ingest+synthesis | 07-28 work filed; merged with the 07-26/27 parallel ingest

**Sources**: `fno-21cm` at `6bded26` (40 commits since 07-17) — `FINDINGS-2026-07-26.md`, `NOTES-contrast-map.md`, `losses.py`, `operators.py`, `README.md` §modular operator slots, `figures/summary/xhi2d_all_variants.md`, `figures/summary/operator_variant_benchmark.json`, `figures/shared/eval/grid_eval_out50_real/`, `figures/3d_xhi/eval/bubble_size_out/`, `figures/localfno-mode-weights-{3d,zre}_20260720/`, plus 29 completed 2-D and 26 completed z_re checkpoint dirs.

> [!note] **This entry is the result of a two-branch merge.** The 07-26 and 07-27 entries below were written in a parallel session and pushed to `origin/main`; this session's work was committed locally from the same 07-16 base. Both were merged rather than either being force-overwritten. Where the two sessions wrote the same concept under different names, the **earlier (remote) name is canonical** and this session's version was folded into it and deleted:
> - `Hedged Edges vs Blurred Edges` → folded into **[[Hedging Bias of Pointwise Losses]]**
> - `Contrast Map Investigation` → folded into **[[Contrast Map Sharpening]]**
>
> `Structured Transform Neural Operators` was kept but narrowed to the *slot abstraction*, deferring the basis definition to [[Walsh-Hadamard Neural Operator]]. [[z_re Map Training Results]] and [[Structured-Transform Operator Findings]] were kept as the detailed companions to [[Loss Objective and Operator Basis Sweep]], which remains the consolidated 07-26 summary.

**New material this session (no counterpart in the 07-26/27 ingest)**:
- [[Edge and Wall-Placement Losses]] — the constructive answer to the hedging diagnosis, and the campaign's **first training-time sharpness result**. Measured: H¹ seminorm and H² change by **exactly 1.00×** between 4 px and 48 px of wall misplacement (L² 3.5×, signed-distance 144×) — gradient-only losses are blind to displacement. **`ExponentialWallDistance` reaches front width 1.16 px against truth 1.46**, where every RMSE-optimal model sits at ~2.9, for ~22% RMSE and high-$k$ power ratio 0.51 → 0.82. Scale is unforgiving (scale 4 collapses). `WallPlacementLoss` alone saturates to a uniform field by epoch 0; `edgeonly` fails outright — an L² or BCE anchor is not optional. **This resolves the "transport not steepness" lead left open in [[Transport-Based Edge Losses]], with an amendment: SWD was not the winner** — the decisive property is *absolute* rather than *squared* error (conditional median, not mean).
- [[Warped LOS Grid Evaluation]] — real-cone round trip (926,903 front rays, 8 grids). The production `uniform_z_256` cache recovers **12.7%** of true front sharpness and misses **11.7%** of fronts; `warped_256` reaches 33.2% / 4.9% at the same budget and **beats uniform-$z$ at 512 slices** — placement dominates count. `crop15_chi_256` is nearly as good with no ensemble-derived warp. Warped-cache training runs are flagged **uninterpreted** (different target grid ⇒ different voxel population).
- [[Bubble Size Distribution]] — **fills a dead wikilink** live in the index since April. Transverse periodic mean-free-path estimator with censoring; first measurement on the best U-FNO: bubbles **+6.8% / +9.3% too large** at $\bar{x}_\text{HI}$ 0.02–0.20 / 0.20–0.40, crossing to −2.6% at the end, JS ≤ 0.017 throughout (shape right, scale drifts).
- [[Sliced Wasserstein Edge Loss]] — concept note for the transport term (unit-mass edge measures, precomputed sort orders, why the Wasserstein barycenter of shifted sharp edges stays sharp). Complements the [[Transport-Based Edge Losses]] gap.
- [[z_re Map Training Results]] and [[Structured-Transform Operator Findings]] — per-run tables, the 29-run shared-slice leaderboard with `width`/`blur` columns, the A30 parameter-vs-throughput benchmark (local models **20–60× smaller** than the U-FNO at better accuracy), the per-branch mode-weight diagnostic, and the figures.

**Additions folded into existing notes**: [[Hedging Bias of Pointwise Losses]] gained the blur-vs-hedge discriminating measurement (−9.28% on band-limited truth vs **+0.00%** on the model at matched width; ~86% of the error is not blur), the displacement-blindness table, and the expwall resolution. [[Contrast Map Sharpening]] gained the $\bar{x}_\text{HI}$-banded θ analysis (genuine held-out **2–9% at 0.005–0.05**, −0.16% pooled) and the in-loop schedule runs. [[Spectral Mode Cutoff in FNOs]] and [[Fourier Neural Operator]] gained the LOS-vs-transverse split and the basis-as-slot generalization. [[Lightcone z_re Map Target]] → `trained-results-filed`; [[Warped LOS Grid Plan]] → `evaluated`.

**Figures copied to the vault** (`wiki/thesis/findings/figures/`, with `.gitignore` exceptions added for the embedded images): `operator-benchmark_20260728/`, `xhi2d-wall-losses_20260728/`, `contrast-map_20260727/`, `localfno-mode-weights_20260720/`, `warped-los-grid_20260716/`, `bubble-size_20260722/`, `power-spectra_20260722/`, `zre-maps_20260719/`.

**Indexes/cache updated**: `wiki/index.md`, `wiki/concepts/_index.md`, `wiki/thesis/planning/_index.md`, `wiki/hot.md` (rewritten over the union of both branches).

**Where the thread stands**: the objective-not-bandwidth diagnosis from 07-27 is confirmed *and* acted on — expwall is the first lever that moved front width, and it did so without changing basis or bandwidth. The data-side bound is now quantified and large but not yet converted into a trained result. The target-side ($z_\text{re}$) thread is still unresolved because the reconstruction test has not been run. **Two decisive open experiments: expwall in 3-D, and the $z_\text{re}$ reconstruction evaluation.**

---

---
## [2026-07-27] ingest | contrast-map investigation closed (negative) + the hedging mechanism named

**Source**: `wiki/thesis/notes/NOTES-contrast-map.md` (dropped into the vault 2026-07-27); implementation `contrast.py`, `CONTRAST_MODE` in `fno_21cm.py`; runs 4358634 / 4358635 / 4358636, all `whno_glob`, 30 epochs, pure L2.

**Created**: [[Contrast Map Sharpening]] (finding, status closed/negative), [[Contrast Map]] (concept — the $(\theta,\tau)$ object itself), [[Hedging Bias of Pointwise Losses]] (concept — the mechanism), [[Transport-Based Edge Losses]] (gap, high priority).

**Core**: The two-parameter monotonic reshaping $g(x;\theta,\tau)$ was the direct **output-side** attack on bubble-wall blurring. Both routes are now closed. **Post-hoc**: per-slice oracle fitting gives a genuine cross-validated **−6.17%** (0.15328 → 0.14382), strongly superadditive (~8× the sum of θ-only −0.40% and τ-only −0.33%), but **τ is not predictable from anything available at inference** — $R^2\approx0$ from pooled stats, and *negative* (−1.10) when conditioning on redshift + the 11 cosmological parameters. Because the gain needs both jointly there is no partial credit, so 6.2% is an **oracle ceiling**; a trained `ContrastHead` confirmed it empirically (+0.05%, training loss *rising* 0.0171 → 0.0203, τ pinned at its bound). A global θ is strictly worse than the identity, which had to be so: **post-hoc pointwise sharpening can never improve L² for a converged model with a sigmoid output** — a general result. **End-to-end**: with a differentiable dial free in [0.02, 5.0] and gradients verified to reach it *and* all 84 base tensors, θ moved 4.75 → **4.43** — the learned map differs from the identity by ≤9e-4, **~130× less** than the θ ≈ 0.30 that matches truth sharpness. Val/test disagree in sign and the spread is tenths of a percent: **no effect**. This refutes the pre-registered band-limitedness argument (that a post-synthesis pointwise nonlinearity adds high-k content the spectral operator cannot represent): L² simply does not want that content.

**Generalized into [[Hedging Bias of Pointwise Losses]]**: the L²-optimal prediction under edge-position uncertainty is the expectation — a ramp — so L² *rewards* blurring, and H¹ repeats the pathology one derivative up ($\mathbb{E}[\nabla]$ = low wide bump). Resolves why 3-D fronts are 12–14 Mpc against 3.6 Mpc truth despite a 99.4%-H¹ loss, and why every basis-side attack left the gap intact. Sharpness is **representable and unused** (predictions 1.7–3.4 px vs truth 0.9 px; local branch capable of 1.3–2.7 px) → the constraint is the objective, not the bandwidth.

**Two reusable engineering lessons recorded**: (1) `nn.init.zeros_` on a last layer is unsafe when that layer is the sole backward path — the `head` run collapsed to a constant ($W_0\sim$5e-28 from ~0.4), so it is *not* independent evidence about input-dependent contrast, just a slower measurement of the global case; (2) highK **combined with** contrast NaNs by epoch 10 (CUDA assert location is a red herring) though each trains cleanly alone — plausibly highK's $\log(P_\text{pred}/P_\text{true})$ gradient and $\partial g/\partial\theta\sim1/\theta^2$ driving each other.

**Live lead carried forward**: penalise *misplaced* edges rather than reward *steep* ones → SWD, the only edge term costing <1.2% L². Hard constraint already established: `edgeonly` (no L²) failed at 0.9098, so an L² anchor is not optional.

**Indexes/cache updated**: `wiki/index.md` (Findings + new "Loss Design / Boundary Sharpness" concept group + Gaps), `wiki/hot.md` (facts + active threads rewritten around the objective-not-bandwidth conclusion).

---

## [2026-07-26] ingest | consolidated three-task findings report — pure L2 wins, WHNO wins in the global slot

**Source**: `wiki/thesis/notes/FINDINGS-2026-07-26.md`, auto-generated by `util/make_findings_report.py` from `final_report.json` / `metrics.jsonl` / `run_metadata.json`. Supersedes the un-ingested `wiki/thesis/findings/FINDINGS-2026-07-21.md`.

**Created**: [[Loss Objective and Operator Basis Sweep]] (finding), [[LOS Bandwidth as the 3-D Bottleneck]] (gap).

**Core — loss objective**: **Pure L² beats L²+H¹ on $z_\text{re}$ by ~35% for every architecture tested** (fno 0.1168 vs 0.1822; ufno 0.1505 vs 0.2381; localfno 0.3047 vs 0.3022), and improves the H¹ metric itself — the H¹ term was not buying gradient fidelity. The test/train gap roughly halves at the same time. **Nominal weights were misleading**: at absolute-mode 0.5/0.5 the H¹ term supplies **99.4%** of the 3-D training loss (raw H¹ ≈ 180× raw L²), ~88% in relative mode → **every archived "L²+H¹" 3-D run is retroactively H¹-dominated**, and a genuinely balanced 3-D run (`..._bw32om60_relbal`) has only now been queued.

**Core — $z_\text{re}$ sweep (14 Local-SirenFNO runs, 660 held-out cones)**: SIREN-generated spectral weights take Local-FNO from worst (0.305) to second best (0.123) with the train→test gap collapsing 3.0× → 1.2×. **Width saturates at 32** (bw48 consistently worse at matched settings, even on 300-epoch schedules). **Mid-run LR comparisons are unreliable** — the epoch-50 leader (lr 1e-4) finished last of three. ω=60 helps at low width only; bandwidth knobs hurt, but **that null must not transfer to 3-D** ($z_\text{re}$ has 7–11× less small-scale transverse power than $x_\text{HI}$ slices). Best: bw32/ω30/lr3e-4/pure L²/300 ep → 0.1233, beating U-FNO by 18% with ~54× fewer parameters; plain FNO still leads at 0.1168. Two failure modes documented: the SirenFNO NaN chain (mostly-zero target → sigmoid saturation → exactly-zero L² norm → `PowBackward0` NaN; loss-agnostic, unclippable; fixed by DC-mode decoupling + linear output head) and a frozen relative-mode L1+H2 run.

**Core — 2-D $x_\text{HI}$, the clean architecture comparison** (same task/split/resolution, no z-interpolation, 30 epochs): **`localop(fourier/hadamard)` — Walsh–Hadamard in the GLOBAL slot only — is the new best model** at val 0.1453 / test 0.1502, the first to beat plain Local-FNO (0.1487) and ~9% ahead of U-FNO (0.1595). Every *local*-slot Hadamard variant sits below Local-FNO (0.151–0.153). Across six configs the **local→global slot move was worth ~5%, more than any other knob**, while sequency-vs-natural ordering was worth <1% — and LocalWNO (wavelet-local, Fourier-global) landing merely level with Local-FNO says the same from the other structured-transform family. **Conclusion: the global whole-field bottleneck is where a non-Fourier operator pays off, not the windowed local branches** — the opposite of the premise [[Square-Wave Basis for Ionization Fields]] was filed on. **Retraction**: LocalWNO's earlier large apparent lead over the 3-D baselines was mostly a **z-interpolation handicap on those baselines**; its genuine edge is stage-localized (strongest where the field is mostly neutral with sparse compact bubbles). U-FNO generalizes worst on every task (val/train 1.19× vs ~1.08×).

**Core — 3-D**: the U-FNO floor holds at test RMSE **0.0397** / R2_struct 0.872; 87% of test variance is the global reionization history, so `R2_struct` is the column to read. New mode-weight diagnostic: edge/peak weight ratio 0.03–0.20 transverse but **0.60–0.78 on the LOS axis**, with headroom in both `LOCALFNO_MODES_Z` (12, cap 17) and the bottleneck z modes (16, cap 33) → filed as [[LOS Bandwidth as the 3-D Bottleneck]]. Power spectra: both models lose transverse power above $k_\perp\sim1$ Mpc⁻¹; Local-FNO additionally gains spurious low-k power early (window-grid artifact). Boundary band: fronts 12–14 Mpc vs 3.6 Mpc truth — the observation the contrast-map work then explained.

**Infrastructure**: $z_\text{re}$ input cache (startup ~2 h → minutes, verified byte-identical); `metrics.jsonl` + `run_metadata.json` for $z_\text{re}$ runs; per-task dashboard pages with a differing-parameters-only config table; metadata backfill for historical $z_\text{re}$ runs — **ω was never logged and is inferred from directory names** (`siren_omega_inferred_from_dirname`), so treat ω in archived rows as inferred.

**Cross-updates**: [[Walsh-Hadamard Neural Operator]] gained a "First results on 21 cm data" section and moved `seed` → `active`; [[Square-Wave Basis for Ionization Fields]] moved `open` → `partially-answered` with the premise revised.

**Indexes/cache updated**: `wiki/index.md` (Findings, Gaps), `wiki/hot.md`.

---

## [2026-07-24] ingest | Walsh–Hadamard Neural Operator — step-function basis (idea → prior art)

**Source**: idea raised in conversation (replace the FNO's sine/cosine basis with square/step waves, à la Fourier) → matched to [[Pérez Cuadrado et al 2025 (WHNO)]] (arXiv:2511.07347, J. Comp. Phys. 2026).

**Created**: [[Pérez Cuadrado et al 2025 (WHNO)]] (paper), [[Walsh-Hadamard Neural Operator]] (concept), [[Square-Wave Basis for Ionization Fields]] (gap — first note in `wiki/gaps/`).

**Core**: WHNO = FNO with the Fourier transform swapped for the **Walsh–Hadamard transform**, a *global* basis of rectangular ±1 step waves. Represents piecewise-constant/discontinuous fields **without Gibbs ringing**, at the same $O(n\log n)$ cost (fast WHT = adds/subtracts only, no trig). Beats param-matched FNO on 2D heat conduction and Burgers with discontinuous coefficients/ICs; **the headline is a one-scalar FNO+WHNO ensemble that strictly beats either alone on all 7 configs**. Their Haar-WNO control formalises the global-vs-local-support tradeoff I flagged for wavelets (local wins on locally-determined solutions, global Walsh wins on long-range dependence). Positioned as the **untried basis-side attack** on bubble-wall Gibbs blurring — every prior attack ([[Windowed Local-FNO U-Net Findings|Local-FNO]], [[SirenFNO Spectral Bias Investigation|SirenFNO]]) stayed inside the Fourier basis. Caveats to test: Walsh pointwise-multiply = **dyadic (XOR) convolution** (breaks ordinary translation equivariance); tensor-product Walsh has grid-axis anisotropy vs curved walls (cf. Shearlet NO).

**Indexes/cache updated**: `wiki/index.md` (Neural Operator Architectures + Inference/ML concepts + Gaps), `wiki/hot.md`.

---

---
## [2026-07-16] ingest+synthesis | z_re map target implemented + warped LOS grid plan filed

**Source**: new code in `Code/FNO v3` (fno_zre.py, dataset/zre_target.py, dataset/dataset_zre.py, models_zre_2d.py, slurm/train_zre.sbatch, viz/los_grid_evaluation.py, build_cubes.py/fno_21cm_3d.py extensions) + `figures/Z_RE reconstruction/`.

**Notes created**:
- [[Lightcone z_re Map Target]] — candidate 1 of the [[Smooth-Target Reparametrization Plan]] implemented, with a modification: per-pixel $z_\text{re}(x,y)$ **fitted from existing lightcones** (Gompertz-front midpoint or exact LS step per sightline; sidecar HDF5 cache) instead of the native `z_re_box` — no re-simulation, and the learning problem becomes 2-D (64 density LOS slices + 11 params as channels → $z_\text{re}$ map; NaN pixels edge-clamped + masked; absolute L²/H¹ loss; masked MSE reported separately). Reconstruction sanity (12 cones): lo-z-crossing / optimal-step global $x_\text{HI}(z)$ round-trip at voxel MSE ≈ 0.008–0.05 (hi-z crossing bad); late reionizers 79–99% no-front — sentinel contamination confirmed as the main practical issue. Training pending.
- [[Warped LOS Grid Plan]] — the cube cache's 256-slice uniform-z LOS grid is ~37 Mpc at low z (where fronts live) vs ~5 Mpc at saturated high z: a model-independent bound on wall fidelity, logically prior to all architecture/target attacks. Candidates: **warped** (density ∝ ensemble-mean $|d\langle x_\text{HI}\rangle/d\chi|$ + 20% floor, CDF-inverted), envelope90, uniform-χ, crop15-χ, at budgets 256/512. Training-free round-trip evaluator with per-timing-class metrics (transition RMSE, sharpness ratio, fronts missed) + selftest; `build_cubes.py --target-z` and `LOSS_LOS_VOLUME_WEIGHTS=1` (Δχ quadrature) merged. Real-data evaluation pending.

**Cross-updates**: [[Smooth-Target Reparametrization Plan]] got a status-update banner pointing to both notes.

**Indexes/cache updated**: `wiki/index.md` (Planning Notes), `wiki/thesis/planning/_index.md`, `wiki/hot.md` (facts + active threads rewritten around the two new items).

---

## [2026-07-15] synthesis | Smooth-Target Reparametrization plan filed

**Source**: discussion with Haris on FNO limitations at sharp fronts — idea: don't learn $x_\text{HI}$ directly; learn a smooth surrogate compatible with the FNO basis and reconstruct $x_\text{HI}$ deterministically.

**Plan created**:
- [[Smooth-Target Reparametrization Plan]] — reparametrize the *target*, not the basis. Core argument: the measured failure mode (diffuse ≈0.3 interiors, blurred walls, the H¹ ceiling) is L²-optimal *hedging* on a discontinuous target; a smooth-surrogate target converts model uncertainty into front **displacement** instead of front **blurring**, so walls stay step-sharp by construction. Candidates in priority order: (1) **$z_\text{re}(\mathbf{x})$** — native 21cmFAST `z_re_box` output, free targets, deterministic threshold + lightcone-interpolation reconstruction, Battaglia et al. 2013 literature cover, bias-expansion connection to [[P1 EFT Characterization]]; caveat: assumes monotonic ionization + sentinel handling for never-ionized cells; (2) **signed distance to the front** (level-set/DeepSDF trick, survives recombinations, needs truncation-radius and anisotropic-voxel choices); (3) **pre-threshold excursion-set latent** with a fixed physics layer — most principled, needs 21cmFAST code surgery, parked.

**Positioning**: orthogonal axis to all three basis-side attacks ([[SirenFNO Spectral Bias Investigation]], [[Windowed Local-FNO U-Net Plan]], [[Siren3D Residual Refinement Plan]]), which fight the Fourier-vs-step mismatch; this dissolves it. Cheapest remaining lever: same pipeline, same conditioning, one new cache field.

**Success criterion**: reconstructed-field 10–90% front width < 10.7 Mpc (beat U-FNO; truth 3.6) with test L² within 10% of the U-FNO floor and no $P(k)$/$r(k)$/$\bar{x}_\text{HI}(z)$ regression. Evaluation always in reconstructed $x_\text{HI}$-space, never target-space.

**Run order**: (0) ceiling check — reconstruct truth $x_\text{HI}$ from truth `z_re_box`, one afternoon, kills the approach early if the reconstruction ceiling is already worse than the U-FNO floor; then target cache → U-FNO on $z_\text{re}$ → plain-FNO on $z_\text{re}$ (does the smooth target rescue the weak architecture?) → decision point.

**Indexes/cache updated**: `wiki/index.md` (Planning Notes), `wiki/thesis/planning/_index.md` (also back-filled the missing [[Windowed Local-FNO U-Net Plan]] entry), `wiki/hot.md`.

---

## [2026-06-28] ingest+synthesis | Windowed Local-FNO U-Net first-run findings filed

**Source**: `Thesis/FNOs/LocalFNO/` — user-supplied training log `lfno-run-6-6-12.jsonl` (21 epochs), boundary comparison `boundary_band_overlay.png`, benchmark `training_trajectories.png`, and the design note `LOCAL_FNO.md`.

**Finding created**:
- [[Windowed Local-FNO U-Net Findings]] — first training run of the [[Windowed Local-FNO U-Net Plan]] (local modes `(6,6,12)`, ~10.2 M params, 4× H200 DDP). **Negative result against the design hypothesis.** Boundary-band diagnostic vs the U-FNO benchmark (200 test cones): Local-FNO 10–90% front width **32.2 Mpc** vs U-FNO **10.7 Mpc** (truth 3.6 Mpc) — ~3× *broader*; higher peak RMSE at the front (0.32 vs 0.28) and higher gradient error (0.19 vs 0.16, the H¹ axis the design targets). Whole-volume at epoch 20: val L² 0.0593 / H¹ 10.59, test L² 0.0569 / H¹ 10.25 — roughly the plain-FNO L² level, short of the U-FNO floor (0.0418 / 8.27). **Caveat**: run is undertrained (21 vs U-FNO's converged 30 ep, still descending) — but a 3× front-width gap is too large to be undertraining alone. No visible patch seams (Hann taper + overlap-add + shifted grids working).

**Interpretation**: windowed-Fourier mixing is still a Fourier basis (Gibbs within each window) and does not, by itself, reproduce the U-FNO's wall sharpness — evidence the U-FNO's edge comes from its **real-space conv path**, not merely from locality. This is the "local path control" implied by [[SirenFNO Spectral Bias Investigation]]; like SirenFNO, it does not yet beat the U-FNO.

**Next levers** (per plan ablations): finish to 70 epochs + re-run boundary diagnostic; widen local mode budget `(8,8,16)` / smaller window; global-bottleneck on/off; boundary-aware loss; Local-FNO + real-space conv-path hybrid.

**Figures copied to vault**: `_attachments/localfno_boundary_band_overlay.png`, `_attachments/fno_training_trajectories.png`.

**Indexes/cache updated**: `wiki/index.md` (Findings), `wiki/hot.md` (recent facts + active threads).

---

## [2026-06-21] ingest | Windowed Local-FNO U-Net approach filed

**Source**: `Thesis/FNOs/LOCAL_FNO.md` — user-authored design note for a new architecture.

**Plan created**:
- [[Windowed Local-FNO U-Net Plan]] — a U-FNO whose encoder/decoder spectral mixing happens inside small, overlapping spatial windows (window `(16,16,32)`, stride 50%, retained local modes `(6,6,12)`, square-root Hann analysis/synthesis + normalized overlap-add, Swin-style shifted window grids), with a single global low-resolution Fourier bottleneck (`N_MODES=16³`) retained for large-scale morphology. Key idea: a low mode inside a 16-voxel window is a *high effective frequency* on the full grid → cheap localized fine structure + confined Gibbs ringing at bubble walls. ~10.2 M params (vs ~28 M U-FNO), 13 input channels, sigmoid output, same `0.5·L²+0.5·H¹` objective for a clean architecture-only comparison. v1 predicts on the original grid (higher *effective spectral* resolution, not spatial super-resolution).

**Positioning**: third attack on the bubble-wall floor from [[FNO Lightcone Experimental Findings]] / [[Spectral Mode Cutoff in FNOs]]. SirenFNO and Siren3D change *which modes the kernel represents*; Local-FNO changes *where the transform is applied*. It is the "local path" control implied by [[SirenFNO Spectral Bias Investigation]] (SirenFNO removes the spectral bias but lacks a U-Net local path).

**Success criterion**: improved boundary-band H¹ and 10–90% front width over the strongest U-FNO baseline, ≤5% val-L² regression, no visible patch seams.

**Cross-links added**: [[Spectral Mode Cutoff in FNOs]], [[SirenFNO Spectral Bias Investigation]], [[FNO Approach for 21cm Emulation]] (related lists + next-step pointers).

**Indexes/cache updated**: `wiki/index.md` (Planning Notes), `wiki/hot.md` (active threads).

---

## [2026-06-21] ingest+synthesis | SirenFNO spectral-bias investigation filed

**Sources**: `Thesis/FNOs/SIRENFNO results/` — spectral-weight histories (UFNO 32/64 LOS modes + SirenFNO), `Stable Siren Run`, `ufno benchmark run`, `standard FNO bce run benchmark` metrics, `sirenfno-detailed_20260621-191553_job3999451` viz, and `Thesis/FNOs/SirenFNO.pdf`.

**Paper summarized**:
- [[Shi et al 2025 (SirenFNO)]] — SIREN hypernetwork generates the Fourier kernel for *all* modes (no truncation), constant resolution-independent parameter count, attacks the FNO low-frequency bias at the kernel; CP/TT/Tucker decompositions. Distinct from the residual-head [[Siren3D Residual Refinement Plan]].

**Finding created**:
- [[SirenFNO Spectral Bias Investigation]] — (1) new per-mode RMS weight diagnostic; (2) the U-FNO learned spectrum **collapses to low modes within epoch 0** (32-mode: low-quarter holds 52%, cutoff ratio →0.1–0.45); (3) 3-D SirenFNO keeps the spectrum flat (low-quarter pinned 0.25, cutoff ≈1.0) — bias removed; (4) on held-out error SirenFNO (test L²=0.050, H¹=9.82) beats plain FNO (0.057, 11.64) but trails the U-FNO benchmark (0.040, 7.87). Caveat: SirenFNO has no local U-Net path; comparison not yet apples-to-apples.

**Concept updated**:
- [[Spectral Mode Cutoff in FNOs]] — added the *measured* low-frequency weight collapse, turning the earlier mode-count inference into a direct measurement.

**Figures**: curated set copied to `wiki/thesis/findings/figures/sirenfno-spectral-bias_20260621/`.

**Indexes/cache updated**: `wiki/index.md` (new paper + finding), `wiki/concepts/_index.md`, `wiki/hot.md`.

**Decision order (updated)**: run the boundary-band + $P(k)$/$r(k)$ diagnostic on the existing SirenFNO checkpoint → build a SirenFNO×U-Net hybrid as the controlled test → only then weigh SirenFNO vs the [[Siren3D Residual Refinement Plan]] residual head.

---

## [2026-06-20] synthesis | Mode-cutoff findings consolidated; Siren3D plan filed

**Sources**: [[FNO Lightcone Experimental Findings]] Acts 3, 5, 6, and 7; current U-FNO v1/v2/v3 metrics and experiment interpretation.

**Concept created**:
- [[Spectral Mode Cutoff in FNOs]] — distinguishes the spectral branch's `n_modes` truncation from a hard output band-limit. Documents why pointwise, nonlinear, and U-Net paths can produce above-cutoff structure; translates mode counts into nominal axis-dependent physical edges; and records the repeated null results from isotropic modes, asymmetric LOS modes, and enlarged LOS receptive field.

**Planning note created**:
- [[Siren3D Residual Refinement Plan]] — proposes a frozen-U-FNO + coordinate-conditioned SIREN logit-residual head, zero-initialized to preserve the baseline. Includes boundary-aware sampling, staged fine-tuning, parameter-matched controls, success/stop criteria, and risks.

**Finding note updated**:
- Added the precise mode-cutoff interpretation and the empirical claim that the tested models are not bottlenecked by retained mode count.
- Added Siren3D as the next different-basis test after the global-pooling residual.
- Replaced the stale “try U-NO” item: the local-path experiment has already succeeded through U-FNO.

**Indexes/cache updated**: `wiki/index.md`, `wiki/thesis/planning/_index.md`, `wiki/concepts/_index.md`, and `wiki/hot.md`.

**Decision order**: global-pooling residual → boundary-distance diagnostic → frozen-U-FNO Siren3D with controls → limited joint fine-tuning only after a clean residual-only win.

---

## [2026-06-07] finding | U-FNO + SyncBN -- architectural breakthrough; Act 5 written up

**Source**: 30-epoch U-FNO + SyncBN run on the 4× H200 NVL cluster, `checkpoints_3d_ufno/metrics.jsonl`.  16-cone detailed viz run on the converged checkpoint (`figures/archive/ufno-detailed_20260606-234954_job3966888/`) confirms the cone-61 high-z artefact diagnosed at epoch 20 of the pre-SyncBN run is fully resolved.

**Finding note updated**: [[FNO Lightcone Experimental Findings]] gains a new **§Act 5 -- U-FNO architecture: decisive breakthrough**.  Subsections: hypothesis, change, the **SyncBN gotcha** (documented as a methodological lesson), the 30-epoch trajectory table, comparison vs the FNO 100-epoch asymptote, **visual evidence** (embeds three diagnostic-cone lightcone strips + the 16-cone summary grid), and a paragraph on why `val_h1 = 8.27` is the bubble-wall-sharpness signal.  The §Headline Results table is updated from 4 to 5 rows; the §Synthesis section is rewritten -- the previous "information-bound" diagnosis is explicitly retracted in favour of an **inductive-bias-bound** reading with two boxed operational floors (pure-FNO at 0.056 / 11.36, U-FNO at 0.042 / 8.27).

**Headline numbers**:
- val L²:  FNO 100-ep. 0.0561 → **U-FNO 30-ep. 0.0418** (−25%)
- val H¹:  FNO 100-ep. 11.36 → **U-FNO 30-ep. 8.27** (−27%)
- val H¹ < 11 achieved for the first time in the entire campaign (the bubble-wall-sharpness signal we'd been watching for)

**Methodological lesson documented**: BatchNorm running stats are **not** synchronised by DDP -- only parameters are.  At `batch_size=1` per rank under 4-rank DDP the per-rank BN sees a single sample, the running stats drift independently, only rank-0's are saved, and the all-reduced eval metric averages over inconsistent forward passes.  Fix is one line (`nn.SyncBatchNorm.convert_sync_batchnorm`) inserted before the DDP wrap.  No-op for pure-FNO (no BN); critical for any architecture with BN under DDP.

**Index updated**: `wiki/index.md` `updated` bumped to 2026-06-07.

**Three follow-up experiments queued** (priority order):
1. Asymmetric Z-modes (`n_modes=(16,16,32)`) on the U-FNO -- physically motivated by LOS step-function content; cheap to test (no FFT cost change).
2. 100-epoch U-FNO baseline run to confirm the asymptote (~3-8 % marginal improvement expected).
3. `BATCH_SIZE=2` per rank on U-FNO to test convergence-speed / final-quality at larger effective batch.

---

## [2026-06-06] finding | 100-epoch BCE run completed — operational floor confirmed and tightened

**Source**: Full 100-epoch run on the cluster (BCE @ 0.5 variant of the modes=16 + parameter-conditioned configuration), `checkpoints_3d/metrics.jsonl`.  Same hardware as the original campaign (4× H200 NVL DDP, ~192 s/epoch, ~5.3 h total wall time).

**Finding note updated**: [[FNO Lightcone Experimental Findings]] gains a new "Addendum (2026-06-06): full 100-epoch trajectory of the BCE run" section under §Act 4 with milestone metrics every ~10 epochs, and the boxed operational-floor line in §Synthesis is tightened to the empirical 100-epoch asymptote.

**Three things this settles**:
1. **Operational floor refined**: `val_l2 ≈ 0.058` → **`val_l2 = 0.0561`**, `val_h1 = 11.36` at epoch 99. The §Synthesis projection from a 20-epoch extrapolation was ~3% conservative but qualitatively right.
2. **Cosine annealing earns the full 100 epochs**: between epochs 30 and 99, `val_l2` dropped 0.060 → 0.0561 (6.5%) and the val-metric oscillation visible at warmer LR (~10% bounce at epochs 15-20) is gone by epoch ~70. Earlier "plateau" calls (epoch 20-30) were premature.
3. **BCE didn't change the asymptote**: the earlier observation (epoch 19: BCE 4% worse than L²+H¹) was an early-trajectory artifact. By epoch 100, both runs are within noise at the floor. Information-bound diagnosis confirmed at the asymptote, not just at the early-epoch comparison.

**Implication for the queued experiments** (in [[FNO Lightcone Experimental Findings]] §"What to Try Next"): the 100-epoch BCE run establishes the empirical baseline that the U-FNO experiment (next up, sbatch script already in place) needs to *beat*, not just tie.  Tie = info-bound diagnosis is final; break = architectural inductive bias mattered after all.

**Index updated**: `wiki/index.md` `updated` bumped to 2026-06-06.

---

## [2026-06-05] finding | 3-D FNO lightcone experiments — parameter conditioning breakthrough + modes/BCE negative findings

**Source**: Experimental campaign on `Code/FNO v3/` (cluster `/pfs/10/work/hd_id260-fno_training/fno-21cm/`). 6600 21cmFAST lightcones from an 11-parameter LHS design, trained as a 3-D FNO mapping density → $x_\text{HI}$ on full $(140, 140, 256)$ cubes under 4× H200 NVL DDP.

**Finding note created**:
- [[FNO Lightcone Experimental Findings]] — Four-act ablation: density only → +parameters → +modes → +BCE.
  - **Act 1 (density only)**: Degenerate constant predictor, val L² = 0.20 flat, val H¹ = 17.85 flat. Visualisation shows cone 6 (a no-reionization extreme) predicted as fully ionized — maximally wrong.
  - **Act 2 (+ 11 LHS params as broadcast channels)**: val L² 0.20 → 0.06 (−61%) at epoch 0 alone; val H¹ 17.85 → 12.5 → 11.5. Predictions show qualitatively correct bubble morphology and correct reionization timing per cone. **Breakthrough.**
  - **Act 3 (n_modes 16 → 24)**: trajectories overlap from epoch ~10. Spectral capacity is not the bottleneck.
  - **Act 4 (BCE term @ weight 0.5)**: val_bce drops fast in epoch 0→1 then plateaus; val L² / val H¹ unchanged at the floor; mild regression at hardest slice ($z=5$ MSE 0.085 → 0.119). BCE commits uncertain voxels to the marginal prior (toward ionized at $z=5$ in the LHS sample), not toward truth.
- **Synthesis**: ceiling is input information, not capacity / loss formulation. Operational floor: val L² ≈ 0.058, val H¹ ≈ 11.5. Per-voxel residual is the irreducible stochasticity that EFT's $P_{\varepsilon\varepsilon}$ term is supposed to capture analytically — natural complement to [[P1 EFT Characterization]].

**Engineering wins documented**:
- Cube precompute + **direct-chunk merge** via `h5py.read_direct_chunk` / `write_direct_chunk`: ~43× speedup over decompress-recompress merge, made the 33-shard cluster build fit in walltime.
- Local NVMe staging in sbatch (28 TB per H200 node) → all 4 ranks share ~3 GB/s local I/O.
- 4-GPU DDP scaling: ~4.1× speedup over single H200 (near-ideal), bringing per-epoch from ~44 min (A30 streaming) → ~4.5 min.

**Methodological lessons**:
- Visualisation caught a silent checkpoint-loading bug (DDP `module.` prefix mismatch + `strict=False`) — viz was showing a random-init model for several runs before discovery. Fixed by an autodetect prefix loader that fails loudly on zero key matches.
- Negative findings (modes=24, BCE) are *informative* — they eliminate entire classes of explanation for the ceiling.

**Index updated**: new "Findings" section in `wiki/index.md`; `updated` bumped to 2026-06-05.

**Next experiments queued** (priority order, documented in finding note §"What to Try Next"):
1. Auxiliary global-history output ($\bar{x}_\text{HI}(z)$ as second head) — cheap regulariser
2. Early-time density as auxiliary input — addresses the diagnosed information bottleneck directly, but expensive (re-run 21cmFAST or compute linear field analytically)
3. Pivot loss to power-spectrum / summary statistics — what [[P2 Cross-Simulator Inference]] / SBI actually needs
4. [[FiLM Conditioning]] instead of channel concatenation
5. [[U-NO]] architecture trial

---

## [2026-05-12] ingest | Weekly arXiv digest (May 4–11, 2026) — 4 papers + FNO concept update

**Source**: Weekly arXiv digest scheduled task, run for the May 4–11 window. Searched four topic clusters (21 cm/EoR, EFT/bias expansion, SBI/neural inference, simulation codes) plus an ad-hoc cluster on Fourier Neural Operators in physical modeling. arXiv API was unreachable from this environment, so the digest was built from the live `astro-ph.CO` `/new` listing and targeted searches.

**Paper notes created**:
- [[Staddon 2026 (Isotropic FNO)]] — arXiv:2605.02597. Radially-binned spectral kernel $R(|\mathbf{k}|)$ makes the FNO $SO(d)$-equivariant. ~16x (2D) / ~96x (3D) parameter cut at matched accuracy on isotropic-PDE benchmarks. Distinguishes equivariance (operator-level) from invariance (output-level); anisotropic inputs still produce anisotropic outputs.
- [[Worku et al 2026 (PMFs 21cm Forecasts)]] — arXiv:2605.05323. Extends `zeus21` with a PMF contribution to $P_\text{lin}(k)$; HERA/SKA forecasts. Modular new-physics-prior pattern that EFT also slots into.
- [[Wang & Shan 2026 (JWST Reionization Degeneracy)]] — arXiv:2605.03635. Structural $f_\text{esc} \times f_{\star,0}$ degeneracy of global reionization observables; JWST UV LF shape breaks it; proposed JWST "crisis" excluded at 4.5σ. Relevant to what 21 cm alone can pin down vs. needs external priors.
- [[Byrne et al 2026 (Digital Whitening Systematic)]] — arXiv:2605.05489. Instrumentation-systematics paper; standard bandpass calibration does not remove the digital-whitening gain distortion. Filed under "forecast realism caveat", not on the critical path.

**Concept note updated**:
- [[Fourier Neural Operator]] — new "Symmetry: Isotropic / Equivariant FNOs and the 21 cm Anisotropy" section. Covers the equivariance-vs-invariance distinction; the correct factorization of the 21 cm forward chain (isotropic FNO core $\to$ explicit downstream symmetry-breaking layers for RSD, light-cone, beam, wedge); the LOS-as-input subtlety for the redshift-space map; symmetry-axis escalation path (vanilla → isotropic → equivariant w/ LOS input). Frontmatter `updated` bumped to 2026-05-12; `sources` extended with Staddon 2026; `related` extended with [[Redshift Space Distortions]].

**Index updated**: bumped `updated` to 2026-05-12; added [[Staddon 2026 (Isotropic FNO)]] under "Neural Operator Architectures"; new sub-section "21 cm Forecasts & Reionization (recent arXiv digest, May 2026)" with the three EoR-side papers; source count 20 → 24.

**Already-in-wiki paper cross-listed this week** (no new note needed):
- [[Solt et al 2026 (Multi-Simulator Training)]] (arXiv:2601.05229) appeared as a cross-listing in today's astro-ph.CO `/new` page. The paper itself is unchanged; flagged here for awareness that the empirical baseline P2 must beat is still actively circulating.

**Papers explicitly *not* ingested**:
- arXiv:2605.05114 (EFT of LSS with Newtonian motion gauges) — EFT extension for general LSS, no 21 cm / reionization application; tangential.
- arXiv:2605.00980 (frequentist tests of SBI for primordial non-Gaussianity) — SBI methodology, but the application is non-Gaussianity not EoR; noted only as a "general SBI-diagnostic caution" for the digest, not worth a wiki entry.

**Key new structural insight (this ingest)**: The thesis now has a clean symmetry argument tying its two halves together. EFT factorizes the ionization field into universal operators (rotationally symmetric in the physics) times code-specific bias coefficients (which absorb the symmetry-breaking small-scale astrophysics). An isotropic-FNO surrogate enforces the same factorization at the architectural level: the spectral kernel is rotationally symmetric, while observation-side anisotropies (RSD, LOS, wedge) live in explicit downstream layers. The two halves of the pipeline now share the same inductive bias rather than re-discovering it independently.

---

---

## [2026-05-11] ingest | New concept note — FiLM Conditioning

**Source**: Working conversation on input architecture for FNO/U-NO surrogate; how to inject cosmological / astrophysical / EFT parameters into spatial field emulators.

**Concept note created**:
- [[FiLM Conditioning]] — Feature-wise Linear Modulation: definition, tensor-level form of the affine transformation ($\gamma_c(\theta) \cdot h_{c,x} + \beta_c(\theta)$, channel-wise, spatial-constant), conditioning-MLP recipe with identity-init trick, placement inside FNO/U-NO blocks, Fourier-space interpretation, escalation path (channel-wise → spectral FiLM → hypernetwork), pitfalls for EFT-coefficient recovery in Task 2.

**Index updated**: added [[FiLM Conditioning]] to "Inference / ML" concepts section.

**Cross-link**: [[FNO Approach for 21cm Emulation]] Strategy B updated from bare "Feature-wise Linear Modulation" text to a wikilink.

**Key new insight (not previously captured)**: FiLM acts in Fourier space as a wavenumber-independent gain per channel — it cannot reshape the spectral profile of a channel, only re-weight which channels dominate. This is the precise reason a future spectral-FiLM or hypernetwork upgrade is needed if $R_\text{mfp}$-like parameters (which control characteristic scales) need to be conditioned on directly. Useful boundary for Task 2 design.

---

---

## [2026-04-28] ingest | Batch ingest — 2 FNO papers + 1 new planning note

**Sources**: `Thesis/FNOs/1910.03193v3.pdf`, `Thesis/FNOs/2204.11127v3.pdf`

**PDFs copied to**: `.raw/articles/`

**Summaries created**:
- [[Lu et al 2020 (DeepONet)]] — DeepONet: branch-trunk universal operator approximation; arbitrary output locations; high-order convergence; comparison to FNO
- [[Rahman et al 2023 (U-NO)]] — U-NO: U-shaped neural operators; encoder-decoder with skip connections; first 3D spatiotemporal neural operator; 26–44% gains over FNO on Darcy/Navier-Stokes

**Planning note created**:
- [[FNO Approach for 21cm Emulation]] — Detailed operational plan for two emulation tasks:
  1. Task 1: $\mathcal{G}_1: (\delta_m^\text{lin}, \theta) \to T_b(\mathbf{x},z)$ — brightness temperature surrogate for use as P2 forward model
  2. Task 2: $\mathcal{G}_2: (\delta_m, \theta) \to x_\text{HI}(\mathbf{x},z)$ — neutral fraction operator with explicit EFT connection; includes FNO–EFT scale decomposition analysis; FiLM conditioning strategy; cross-code transfer test via BEoRN

**Index updated**: new "Neural Operator Architectures" section under Papers; new "Planning Notes" section; source count 18 → 20

**Key new insight**: U-NO's native 3D spatiotemporal capability enables treating reionization as a single joint spatial+redshift operator, rather than slicing along redshift. The U-NO encoder bottleneck has a natural EFT interpretation (coarse-scale compression ↔ EFT truncation at $k_\text{max}$). DeepONet's arbitrary output locations are noted as an alternative for irregular observational geometries.

---

---

## [2026-04-20] ingest | Qin et al. 2022 (arXiv:2205.06270) — PDF ingested

- Source: `EFT for Reionization Simulations/An Effective Bias Expansion for 21 cm Cosmology in Redshift Space.pdf`
- Action: PDF copied to `.raw/articles/2205.06270 - Qin et al 2022 (EFT Redshift Space).pdf`
- Wiki note: [[Qin et al 2022 (EFT Redshift Space)]] was already mature from prior summary ingest; no content changes needed
- hot.md: updated PDF download status from ❌ to ✅
- Note: This is the same paper as "An Effective Bias Expansion for 21 cm Cosmology in Redshift Space" (the full title of the Qin et al. 2022 paper). It is the RSD + renormalization extension of [[McQuinn & D'Aloisio 2018]] and is central to P1's renormalization methodology.

---

## [2026-04-20] ingest | Batch ingest — 3 new papers

- Sources: `EFT for Reionization Simulations/EFT_of_ionization_fields_v2.pdf`, `EFT for Reionization Simulations/21cmFAST.pdf`, `Suggested Literature/2508.12939v1.pdf`
- Summaries created: [[Thesis Proposal (EFT of Ionization Field)]], [[Mesinger et al 2010 (21cmFAST)]], [[Deistler et al 2025 (SBI Guide)]]
- Index updated: added entries under Reionization Simulations (Background), SBI Pipelines & ML Methods, and new Thesis Documents section
- Domains updated: [[Simulation and Codes]] — 21cmFAST section linked to original paper
- Key insights:
  - **EFT_of_ionization_fields_v2.pdf**: This is the supervisor's thesis proposal document — the single most important document in the wiki. It defines the thesis hypothesis (EFT coefficients as a shared simulator-independent representation), frames P1 (EFT characterisation across 21cmFAST and SCRIPT) and P2 (EFT-informed cross-simulator inference), and explicitly cites all major motivating papers. The key theoretical move: instead of targeting the composite 21cm field, build the EFT directly for $x_\text{HII}(\mathbf{x},z)$, which is where simulator disagreement actually lives.
  - **21cmFAST.pdf** (Mesinger, Furlanetto & Cen 2010): Original 21cmFAST paper. Establishes the FFRT excursion-set algorithm for ionization and Zel'dovich density evolution. ~10% power spectrum agreement with full RT at k ≲ 0.5 h/Mpc. The native parameter set ($\zeta$, $T_\text{vir}$, $R_\text{mfp}$) defined here is the one Berklas & Pober 2025 shows is unreliable as an inference target — motivating the EFT approach.
  - **2508.12939v1.pdf** (Deistler et al. 2025): The `sbi` package's official tutorial paper. Covers NPE/NLE/NRE algorithms, the full workflow, and critically — SBC and TARP diagnostics for posterior calibration. Essential reference for implementing P2's inference pipeline.

---

---

## [2026-04-15] extend | Wiki-wide propagation of background paper content

- Domains updated (bodies extended, sources populated):
  - [[Reionization Physics]] — full photon budget section, halo mass function, observational probes table, ionization topology, EFT connection
  - [[Simulation and Codes]] — full code taxonomy table, semi-numerical + DMO+SAM + RT sections, AMBER/ASTRAEUS/DRAGONS/ARTIST added, RT algorithm taxonomy (moments/MC/ray-tracing)
  - [[Effective Field Theory]] — physical interpretation of EFT coefficients from new papers; Sources section populated
  - [[21cm Cosmology]] — spin temperature saturation note; new sources added
  - [[Thesis Work]] — background reading table added
  - [[overview]] — Background Reading section added
- Concept files created (8 new):
  - [[Excursion Set Formalism]] — Press-Schechter / Sheth-Tormen / ionized bubble criterion
  - [[Clumping Factor]] — recombination sink; code implementations; EFT connection
  - [[Neutral Fraction]] — definition, evolution table, observational constraints, local vs global
  - [[Ionization Morphology]] — inside-out topology, three morphological stages, simulator dependence
  - [[Mean Free Path]] — LLS physics; $R_\text{mfp}$ as simulation parameter; connection to $b_{\nabla^2}^x$
  - [[Lyman Alpha Forest]] — GP effect; saturation subtlety; relevance to thesis
  - [[Radiative Transfer]] — full RT equation; three algorithm families; convergence; why semi-numerical codes skip RT
  - [[Spin Temperature]] — coupling mechanisms; saturated limit; thesis assumption justified
- Entity files created (3 new):
  - [[Choudhury, Tirthankar Roy]], [[Ferrara, Andrea]], [[Gnedin, Nickolay Y.]]
- Index files updated: concepts/_index.md (✓ markers added), entities/_index.md (grouped by role)

---

## [2026-04-15] ingest | Batch ingest — 4 background papers (Reionization and Second Pass subfolder)

- Sources: `Suggested Literature/Reionization and Second Pass/` — 4 new PDFs
- Summaries created: [[Choudhury 2022 (Reionization Intro)]], [[Ferrara & Pandolfi (IGM Reionization)]], [[Trac & Gnedin 2009 (Reionization Simulations)]], [[Gnedin & Madau 2022 (Modeling Reionization)]]
- Entities noted (not yet created): [[Choudhury, Tirthankar Roy]], [[Ferrara, Andrea]], [[Pandolfi, Stefania]], [[Trac, Hy]], [[Gnedin, Nickolay Y.]], [[Madau, Piero]]
- Domains updated: [[Reionization Physics]] (sources section), [[Simulation and Codes]] (sources section)
- Key insights:
  - **Choudhury 2022**: Best single source for the derivation of the global reionization equation and the photon budget formalism that 21cmFAST implements. Sheth-Tormen mass function is more accurate than Press-Schechter at high masses — relevant for understanding collapsed-fraction differences between codes.
  - **Ferrara & Pandolfi**: Strongest on IGM observational probes (Lyman-alpha forest, GP trough) and inside-out vs outside-in topology. Physical intuition for what EFT coefficients encode in terms of bubble morphology.
  - **Trac & Gnedin 2009**: The three RT algorithm families (moments, Monte Carlo, ray-tracing) have converged; quasars insufficient to reionize. Establishes why full RT codes are the ground truth against which semi-numerical approximations are measured.
  - **Gnedin & Madau 2022**: Complete code taxonomy for 2022. 21cmFAST section (6.1.1) directly relevant to P1. Confirms that the speed/fidelity trade-off is fundamental — no code captures all physics.

---

## [2026-04-15] ingest | Batch ingest — 7 papers

- Sources: `EFT for Reionization Simulations/1806.08372v3.pdf`, `Understanding the Epoch of Cosmic Reionization.pdf`, and 5 papers in `Suggested Literature/`
- Summaries created: [[McQuinn & D'Aloisio 2018]], [[Mesinger 2016]], [[Pietschke et al 2025 (EoRFlow)]], [[Pietschke et al 2026 (cross-correlation)]], [[Ore et al 2025 (SKATR)]], [[Schosser et al 2025 (Starobinsky)]], [[Duruisseaux et al 2026 (FNO)]]
- Entities created: [[Heneka, Caroline]], [[Pietschke, Yannic]], [[Ore, Ayodele]], [[Schosser, Benedikt]], [[Mesinger, Andrei]], [[EoRFlow]], [[SKATR]]
- Concepts created: [[2D Power Spectrum]], [[Cross-Power Spectrum]], [[Self-Supervised Learning]], [[Vision Transformer]], [[Fourier Neural Operator]]
- Domains updated: [[Inference and ML]] (methods table, new entities/concepts, SKATR vs P2 comparison), [[21cm Cosmology]] (2DPS and cross-power added to observables)
- Key insight: SKATR (Ore et al. 2025) demonstrates cross-simulator generalization via self-supervised learning — the ML-driven approach to the same problem P2 addresses via EFT physics. The Heidelberg group (Heneka et al.) are likely connected to the supervisor's network; all 4 of their papers are in the suggested literature.

---

## [2026-04-14] scaffold | Scaffold complete

- Templates created: source, concept, entity, domain, comparison, question
- Sub-indexes created: domains/_index.md, concepts/_index.md, entities/_index.md
- Meta: wiki/meta/dashboard.md (Dataview), .obsidian/snippets/vault-colors.css
- Git: repo initialized, .gitignore written; run `git add -A && git commit -m "Initial vault scaffold"` from terminal to make first commit
- Note: Obsidian not yet installed — download at obsidian.md/download; enable vault-colors snippet in Settings > Appearance > CSS Snippets after install

---

## [2026-04-14] scaffold | Initial wiki structure

- Mode: E (Research)
- Purpose: Master's thesis — EFT-based simulator-robust 21 cm reionization inference
- Structure created: wiki/, .raw/, _templates/, domains (6), core meta pages
- Pages created: [[Wiki Index]], [[Overview]], [[Hot Cache]], [[21cm Cosmology]], [[Reionization Physics]], [[Effective Field Theory]], [[Simulation and Codes]], [[Inference and ML]], [[Thesis Work]]
- Key insight: Wiki initialized from conversation context; foundational papers and concepts already identified from supervisor's project proposal and McQuinn & D'Aloisio 2018.
