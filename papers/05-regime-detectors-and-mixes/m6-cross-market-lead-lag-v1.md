[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Castor.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m6-cross-market-lead-lag-v1/)

# BCR-WP-071 · Castor

**Black Candle M6 Circular Cross-Market Lead-Lag Phase**

*Castor — The Cross-Market Lead-Lag Twin*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-071` |
| **Designation** | **Castor** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1h aligned leader-target pair (window = 36 bars) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Castor.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m6-cross-market-lead-lag-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`M6CrossMarketPhaseLeadLag` detects statistically significant **directional and volatility-magnitude lead-lag propagation** from a macro leader (e.g., BTC) to a target asset (e.g., ETH/SOL/altcoin) using a circular odd-kernel antisymmetric cross-correlation filter (`4, 2, 1` lag weights normalized by the root-mean-square across the full circular shift orbit). Self-normalizing against the entire circular orbit provides an intrinsic permutation-like null scale without parametric ARMA assumptions.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed target `RegimeBar` (`bar`) PLUS `leader_close` (or `leader_bar`).
- Strictly returns `TriBool.UNKNOWN` (`reason = "leader_close_absent"`) whenever `leader_close` is missing, non-finite, or $`\le 0`$.

### 2.2 State Variables & Config Defaults (`M6LeadLagConfig`)

- `_leader_rets`, `_target_rets` (`deque(maxlen=36)`).
- **Defaults**: `window = 36`, `lead_z_threshold = 1.25`.
- Gap (`contiguous_prev = False`) clears both return deques.

### 2.3 Regime Outputs & Protective-Exit Priority

- **Downside Contagion (`z_dir > 1.25` AND `recent_leader_drift < 0`)**: `CRASH` if `z_mag > 1.25` (`p = (0.05, 0.40, 0.13, 0.42)`), else `BEAR` (`p = (0.08, 0.60, 0.22, 0.10)`).
- **Bull Propagation (`z_dir > 1.25` AND `recent_leader_drift > 0`)**: `BULL` (`p = (0.66, 0.08, 0.24, 0.02)`).
- **Neutral / Divergent**: `RANGE` (`p = (0.25, 0.22, 0.50, 0.03)`), flagging `negative_lag_divergence` when `z_dir < -1.25`.
- **Protective-exit priority**: Invoked inside `RegimeArchetypeRouter` for `MIX-05` cross-asset rotation (`z_dir <= -1.25` vetoes rotation entries while keeping stops unconditional).

## 3. Mathematical Formulation

Given $`n = 36`$ aligned leader returns $`x`$ and target returns $`y`$, center and unit-normalize both vectors:

```math
\tilde{x}_i = \frac{x_i - \bar{x}}{\|x - \bar{x}\|_2}, \qquad \tilde{y}_i = \frac{y_i - \bar{y}}{\|y - \bar{y}\|_2}, \qquad c_s = \sum_{i=0}^{n-1} \tilde{x}_i\,\tilde{y}_{(i+s)\bmod n} \quad (s = 0,\dots,n-1). \tag{1}
```

Evaluate the odd-kernel antisymmetric lead-lag statistic at every circular shift $`s`$ and normalize by the orbit RMS:

```math
A_s = \frac{4(c_{s+1} - c_{s-1}) + 2(c_{s+2} - c_{s-2}) + (c_{s+3} - c_{s-3})}{7} \quad (\text{indices mod } n), \tag{2}
```

```math
Z_{\text{lead}}(0) = \frac{A_0}{\sqrt{\frac{1}{n}\sum_{s=0}^{n-1} A_s^2 + \epsilon}}. \tag{3}
```

Computed on both signed returns ($`Z_{\text{dir}}`$) and absolute return magnitudes ($`Z_{\text{mag}}`$), paired with 6-bar leader drift $`D_{\text{lead},6} = \sum_{j=0}^{5} x_{n-1-j}`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`c_s`$ | `c_corr[s]` | Circular cross-correlation at shift $`s`$ |
| $`A_s`$ | `a_vals[s]` | Odd-kernel `(4, 2, 1)/7` lead-minus-lag contrast at shift $`s`$ |
| $`Z_{\text{dir}}, Z_{\text{mag}}`$ | `z_dir`, `z_mag` | Orbit-RMS-normalized directional and magnitude lead-lag scores |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Diebold & Yılmaz (2012) — *Better to Give Than to Receive: Predictive Directional Measurement of Volatility Spillovers* (`International Journal of Forecasting`, DOI: `10.1016/j.ijforecast.2011.02.006`)
2. Makarov & Schoar (2019) — *Price Discovery in Cryptocurrency Markets* (`AEA P&P`, DOI: `10.1257/pandp.20191020`)
3. Jing & Rocha (2026) — *When Market Boundaries Weaken: Network Reconfiguration and Regime-Dependent Cross-Asset Spillovers* (`arXiv:2605.30442`)
4. Hoffmann, M., Rosenbaum, M., & Yoshida, N. (2013). "Estimation of the lead-lag parameter from non-synchronous data." *Bernoulli*, 19(2), 426–461. DOI: `10.3150/11-BEJ404`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026castor,
  author      = {{Black Candle Research}},
  title       = {Castor: Black Candle M6 Circular Cross-Market Lead-Lag Phase},
  institution = {Black Candle Research},
  number      = {BCR-WP-071},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m6-cross-market-lead-lag-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-070 Ares](./m2-passage-contestation-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-072 Selene →](./m60-complex-4state-phase-v1.md)
