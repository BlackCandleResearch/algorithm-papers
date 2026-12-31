[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Charybdis.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/quantile-tail-q05-v1/)

# BCR-WP-082 · Charybdis

**Causal Online Pinball-Loss Quantile Tail Regime**

*Charybdis — The Fifth-Percentile Whirlpool Monitor*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-082` |
| **Designation** | **Charybdis** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | Timeframe- & volatility-invariant streaming (short_horizon = 1, long_horizon = 6 bars) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Charybdis.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/quantile-tail-q05-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`QuantileTailQ05Regime` implements causal online **Koenker–Bassett pinball-loss quantile regression** at quantiles $`\tau \in \{0.05, 0.50, 0.95\}`$ across 1-bar and 6-bar horizons, blended with rolling empirical Type-7 quantiles and strictly sorted to prevent quantile crossing. Linear SGD weights update **only after the $`h`$-bar forward label has fully matured** via pending feature queues, guaranteeing zero lookahead leakage, while dynamic volatility-anchored tail thresholds keep `CRASH`/`BEAR` rates calibrated across both `4h` and `1d` clocks.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`QuantileTailQ05Config`)

- Rolling buffers `_rets_1` (`120`), `_rets_long` (`120`), `_prior_q05_long` (`360`).
- Delayed causal label queues `_pending_short` (`maxlen=1`) and `_pending_long` (`maxlen=6`), storing `(c_rel_at_origin, features)` until $`h`$ bars elapse.
- 5-feature linear weights for $`\tau \in (0.05, 0.50, 0.95)`$ on $`x_t = [1, r_{1,t}, r_{6,t}, \text{RV}_{6,t}, \ln(H_t/L_t)]`$.
- **Defaults**: `learning_rate = 0.004`, `l2_reg = 2e-3`, `crash_quantile_alpha = 0.06`, `bear_quantile_alpha = 0.24`, `warmup_bars = 25`.
- On `contiguous_prev = False`: purges pending queues and rolling buffers so SGD never trains across exchange outages.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH`**: (`q05_l < dyn_crash_cut` AND `r_long < -0.75 * sigma_l`) OR (`acute_shock` AND `q05_l < dyn_bear_cut`) $`\Rightarrow`$ `p = (0.05, 0.30, 0.08, 0.57)`.
- **`BEAR`**: Non-crash with `q05_l < dyn_bear_cut` AND `r_long < 0` $`\Rightarrow`$ `p = (0.10, 0.56, 0.24, 0.10)`.
- **`BULL`**: `q50_l > 0.05 * sigma_l` OR (`r_long > 0.25 * sigma_l` AND `q50_l >= -0.05 * sigma_l`) $`\Rightarrow`$ `p = (0.60, 0.09, 0.29, 0.02)`.
- **`RANGE`**: Otherwise $`\Rightarrow`$ `p = (0.28, 0.18, 0.51, 0.03)`.
- **Protective-exit priority**: Emits `safe_tail_q05` and `extreme_downside_q05` flags; never blocks stops.

## 3. Mathematical Formulation

Check (pinball) loss for quantile $`\tau \in \{0.05, 0.50, 0.95\}`$:

```math
\rho_\tau(u) = u\big(\tau - \mathbf{1}(u < 0)\big), \qquad u = y_{t} - w_\tau^\top x_{t-h}. \tag{1}
```

Strictly causal delayed SGD update (intercept unregularized, slopes L2-decayed with $`\lambda = 2\times 10^{-3}`$, $`\eta = 0.004`$):

```math
g_\tau = \tau - \mathbf{1}(y_t - w_\tau^\top x_{t-h} < 0), \qquad w_{\tau,0}' = w_{\tau,0} + \eta g_\tau, \qquad w_{\tau,k}' = (1 - \eta\lambda)w_{\tau,k} + \eta g_\tau x_{t-h,k}. \tag{2}
```

Clamped empirical-linear blend with warmup weight $`\alpha_{\text{blend}} = \min(0.35, N_{\text{matured}}/200)`$ and Koenker–Bassett non-crossing sort:

```math
\hat{q}_{\tau,t}^{\text{raw}} = \alpha_{\text{blend}}\,\text{clip}\!\big(w_\tau^\top x_t,\; q_{\tau}^{\text{emp}} - 2\sigma,\; q_{\tau}^{\text{emp}} + 2\sigma\big) + (1 - \alpha_{\text{blend}})\,q_{\tau}^{\text{emp}}, \tag{3}
```

```math
(q_{05}, q_{50}, q_{95}) = \text{sort}\!\big(\hat{q}_{0.05}^{\text{raw}}, \hat{q}_{0.50}^{\text{raw}}, \hat{q}_{0.95}^{\text{raw}}\big). \tag{4}
```

Dynamic timeframe-invariant tail cuts (once $`\ge 30`$ prior $`q_{05}`$ samples exist):

```math
c_{\text{crash},t} = \min\!\Big(Q_{0.06}^{\text{prior}}(q_{05,\text{long}}),\; -1.85\sigma_L\Big), \qquad c_{\text{bear},t} = \min\!\Big(Q_{0.24}^{\text{prior}}(q_{05,\text{long}}),\; -1.55\sigma_L\Big). \tag{5}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\rho_\tau(u)`$ | `_pinball_sgd_step` | Koenker–Bassett asymmetric pinball loss |
| $`x_t`$ | `feats` | Clipped 5-vector `[1, r_1, r_6, rv_6, ln(H/L)]` |
| $`q_{05}, q_{50}, q_{95}`$ | `q05_l`, `q50_l`, `q95_l` | Non-crossing 6-bar predictive return quantiles |
| $`c_{\text{crash}}, c_{\text{bear}}`$ | `dyn_crash_cut`, `dyn_bear_cut` | Volatility-scaled dynamic tail cutoffs |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Acerbi & Tasche (2002) — *On the Coherence of Expected Shortfall* (`Journal of Banking & Finance`, DOI: `10.1016/s0378-4266(02)00283-2`)
2. Xu & Xie (2023) — *Conformal Prediction for Time Series* (`IEEE TPAMI`, DOI: `10.1109/tpami.2023.3272339`)
3. Gibbs & Candès (2021) — *Adaptive Conformal Inference Under Distribution Shift* (`NeurIPS 2021`, `arXiv:2106.00170`)
4. Soloviov — *Conformal Prediction for Financial Returns: Where Coverage Survives and Where It Breaks*
5. Koenker, R., & Bassett, G. (1978). "Regression quantiles." *Econometrica*, 46(1), 33–50. DOI: `10.2307/1913643`.
6. Engle, R. F., & Manganelli, S. (2004). "CAViaR: Conditional autoregressive value at risk by regression quantiles." *JBES*, 22(4), 367–381. DOI: `10.1198/073500104000000370`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026charybdis,
  author      = {{Black Candle Research}},
  title       = {Charybdis: Causal Online Pinball-Loss Quantile Tail Regime},
  institution = {Black Candle Research},
  number      = {BCR-WP-082},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/quantile-tail-q05-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-081 Cassandra](./own-btc-crash-hazard-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-083 Janus →](./sma100-hysteresis-v1.md)
