[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round18-u1-multiphase-clock-resampler-12h-8h-hydra-ultra-meta.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round18-u1-multiphase-clock-resampler-12h-8h-hydra-ultra-meta/)

# BCR-WP-193 · Horae

**Round 18 Stage 1 — Causal 6h/8h/12h Multi-Phase Clock Resampler, G4 Poison Gate, 12h 3-Phase / 8h 2-Phase Ensembles & HYDRA-ULTRA 12h Meta**

*Horae — The Greek Goddesses of Measured Hours, Multi-Phase Clocks, and Seasonal Cadence*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-193` |
| **Designation** | **Horae** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 9-clock causal matrix (1h, 4h, 6h, 8h_p0/p4, 12h_p0/p4/p8, 1d) + phase-invariant 12h_3phase (00/12 + 04/16 + 08/20 UTC), 8h_2phase (00/08/16 + 04/12/20 UTC) & multi_12h_4h composite (G4 delta = 0.0) |
| **Universe** | 3-asset liquid core (BTC/USD, ETH/USD, SOL/USD) across 4 fee schedules (hl_perp_1p5bp, hl_spot_4bp, kraken_vip_15bp, kraken_80bp) on strictly pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round18-u1-multiphase-clock-resampler-12h-8h-hydra-ultra-meta.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round18-u1-multiphase-clock-resampler-12h-8h-hydra-ultra-meta/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 18 Stage 1 (`U1`, Horae)** solves a foundational structural question left open after Round 17's `15m/1h/4h/1d` cross-check: *do intermediate bar clocks (`6h`, `8h`, `12h`) and phase-offset multi-clock ensembles eliminate UTC boundary luck while compressing tail drawdown and transaction-cost drag?* Built inside `core_r18/` and executed across a 23.54-hour 14-worker CPU marathon (`SEED_R18 = 20261268`, tag `r18-24h-ultra-v1` @ `63d7590`, `0.00%` LLM quota burn), Horae constructs strictly causal full-bucket resampled bars across 9 clocks (`1h`, `4h`, `6h`, `8h_p0`, `8h_p4`, `12h_p0`, `12h_p4`, `12h_p8`, `1d`) verified by an independent `G4` future-poison gate (`pre_max_delta = 0.0`, `post_max_delta > 0.0`) across all `8h` and `12h` phases.

> *Can phase-averaged `12h` (`00/12`, `04/16`, `08/20 UTC`) and `8h` (`00/08/16`, `04/12/20 UTC`) clocks combined with `4h` core trend and Charon carry suppress drawdown below `7%` while pushing annualized Sharpe above `2.1` and remaining positive even under `80 bp` starter taker fees?*

## 2. Algorithm Specification

- **Strictly Causal Phase-Shifted Full-Bucket Resampling (`resample_bars_causal`):** Given source bars with interval $\Delta_s$ (`1h` or `4h`), target bar width $\Delta_T$ (`6h/8h/12h`), and UTC phase offset $\phi \in [0, \Delta_T)$ divisible by $\Delta_s$, each bucket aggregates strictly $n_{\text{per}} = \Delta_T / \Delta_s$ complete source bars whose `close_ts <= b_close <= HOLDOUT_CUTOFF_TS`. Partial buckets are dropped (`require_full_bucket = True`) and primary series raise `ReservedHoldoutError` if any timestamp reaches `HOLDOUT_CUTOFF_TS = 1735689600`.
- **BTC-Anchored Multi-Asset Alignment (`build_aligned_custom_panel`):** Aligns all assets onto the anchor grid using `np.searchsorted`, applying causal forward-fill strictly *after* an asset's first valid bar (`volume = 0.0`) with zero lookahead.
- **Independent `G4` Future-Poison Gate (`verify_g4_future_poison_r18`):** Poisons all `4h` bars after `2022-06-01T00:00:00Z` (`1654041600`) and asserts bit-exact `pre_max_delta == 0.0` and `post_max_delta > 0.0` across `8h_p0`, `12h_p0`, `12h_p4`, and `12h_p8` (`all_pass = True`).
- **Phase-Invariant Ensembles & `HYDRA_ULTRA_12H_META`:** Averages daily returns across all 3 `12h` UTC phases (`C7_12H_3PHASE_ENSEMBLE`) and both `8h` UTC phases (`C7_8H_2PHASE_ENSEMBLE`), then constructs the multi-clock composite `HYDRA_ULTRA_12H_META = 0.45 * C7_12H_3PHASE_ENSEMBLE + 0.30 * C7_4h + 0.25 * CharonCarry_hl_spot_4bp`.
- **Honest Scientific Finding:** Single-clock `1d` (`+26.09% CER_5`, `28.44%` DD) and `4h` (`+23.96%`, `26.64%` DD) dominate raw `CER_5` on low-fee Hyperliquid venues, whereas `12h` 3-phase and `8h` 2-phase ensembles cut drawdown by `5x` (`4.99%–5.41%` DD), stay positive even at `80 bp` Kraken taker fees (`+4.41%` / `+7.59%` vs `-2.27%` for `1d` and `-21.92%` for `4h`!), and lift `HYDRA_ULTRA_12H_META` to **`2.157` Sharpe at `6.50%` MaxDD**.

## 3. Mathematical Formulation

### 3.1 Causal Phase-Shifted Bucket Aggregation & Multi-Clock Ensembles

$$
b_i = \left\lfloor \frac{t_i^{\text{open}} - \phi}{\Delta_T} \right\rfloor, \qquad \mathcal{B}_k = \{i : b_i = k\}, \qquad |\mathcal{B}_k| = \frac{\Delta_T}{\Delta_s}, \qquad b_k^{\text{close}} = k\Delta_T + \phi + \Delta_T \le T_{\text{holdout}} \tag{1}
$$

$$
r_t^{\text{12h-3P}} = \frac{1}{3}\sum_{\phi \in \{0, 4, 8\}\text{h}} r_t^{(\text{12h},\phi)}, \qquad r_t^{\text{8h-2P}} = \frac{1}{2}\sum_{\phi \in \{0, 4\}\text{h}} r_t^{(\text{8h},\phi)} \tag{2}
$$

$$
r_t^{\text{ULTRA}} = 0.45\, r_t^{\text{12h-3P}} + 0.30\, r_t^{(4\text{h})} + 0.25\, r_t^{\text{carry}} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\Delta_s, \Delta_T, \phi$ | Source interval (`3600s` or `14400s`), target bar width (`21600s/28800s/43200s`), and UTC phase offset (`0h`, `4h`, or `8h`) |
| $T_{\text{holdout}}$ | Hard pre-2025 cutoff `1735689600` (`2025-01-01T00:00:00Z`), strictly enforced with `holdout_rows_parsed == 0` |
| $r_t^{\text{12h-3P}}, r_t^{\text{8h-2P}}$ | Phase-invariant equal-weighted daily return ensembles across all UTC phase shifts |
| $r_t^{\text{ULTRA}}$ | `HYDRA_ULTRA_12H_META` multi-clock composite combining `12h` 3-phase (`45%`), `4h` core (`30%`), and sealed per-asset Charon carry (`25%`) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — MULTI-CLOCK & MULTI-PHASE SHARPE / DRAWDOWN BREAKTHROUGH (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False, ORDER_ROUTING_MODE = SHADOW_PAPER_ONLY) — G4 future-poison all_pass = True (pre_max_delta = 0.0 across 8h_p0, 12h_p0, 12h_p4, 12h_p8); HYDRA_ULTRA_12H_META delivers 2.157 Sharpe, 6.50% MaxDD, +16.11% CER_5 (28,527.49, RW p_adj = 0.04959); C7_8H_2PHASE_ENSEMBLE delivers 1.737 Sharpe & 4.99% MaxDD (+11.94% CER_5); C7_12H_3PHASE_ENSEMBLE cuts MaxDD to 5.41% (1.528 Sharpe, +4.41% CER_5 even at 80 bp!); C7_ITER3_1d leads raw CER_5.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Kim, C., & Hansen, P. R. (2026).** *The Quarter-Hour Effect: Periodic Algorithmic Trading and Return Predictability.* (DOI: `10.48550/arXiv.2607.09426`)
2. **Barndorff-Nielsen, O. E., Hansen, P. R., Lunde, A., & Shephard, N. (2011).** *Multivariate Realised Kernels: Consistent Positive Semi-Definite Estimators of the Covariation of Equity Prices with Noise and Non-Synchronous Trading.*
3. **Herbster, M., & Warmuth, M. K. (1998).** *Tracking the Best Expert.* Machine Learning, 32(2), 151–178 (DOI: `10.1023/a:1007424614876`)
4. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
5. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`)
6. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (DOI: `10.1081/ETC-120028836`)
7. **Kato, T. (2014).** *Non-linearity of Market Impact Functions: Empirical and Simulation-Based Studies.* (DOI: `10.11540/jsiamt.24.3_203`)
8. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
9. **Hansen, P. R. (2005).** *A Test for Superior Predictive Ability.* Journal of Business & Economic Statistics, 23(4), 365–380 (DOI: `10.1198/073500105000000063`).
10. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026horae,
  author      = {{Black Candle Research}},
  title       = {Horae: Round 18 Stage 1 — Causal 6h/8h/12h Multi-Phase Clock Resampler, G4 Poison Gate, 12h 3-Phase / 8h 2-Phase Ensembles \& HYDRA-ULTRA 12h Meta},
  institution = {Black Candle Research},
  number      = {BCR-WP-193},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round18-u1-multiphase-clock-resampler-12h-8h-hydra-ultra-meta/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-192 Hera](./round17-c8-hydra-omega-multiclock-5pod-rvine100k-wic-stdlib.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-194 Dodekatheon →](./round18-u2-12coin-causal-universe-expansion-multiclock.md)
