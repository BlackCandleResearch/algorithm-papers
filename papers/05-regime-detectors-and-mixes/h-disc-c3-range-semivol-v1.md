[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Nemesis.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/h-disc-c3-range-semivol-v1/)

# BCR-WP-062 · Nemesis

**Discovery v1 H-DISC-C3 Range-Weighted Asymmetric Log-Semivolatility**

*Nemesis — The Range-Position Asymmetry Judge*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-062` |
| **Designation** | **Nemesis** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h default (window = 72 = 12d, downside_var_window = 20) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Nemesis.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/h-disc-c3-range-semivol-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`HDiscoC3RangeSemivol` (Discovery v1 survivor `H-DISC-C3`) multiplies rolling 72-bar asymmetric log-semivolatility $`A_W`$ by the centered close position within the 72-bar high–low envelope $`(2 u_W - 1) \in [-1, +1]`$ to form a composite regime score $`S_C`$. Bull admission additionally requires 20-bar downside realized variance $`V_{20}^-`$ to remain below its strictly prior 95th percentile (`Q95`), blocking entries during downside variance explosions.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`HDiscoC3Config`)

- `_highs_rel` (`maxlen=72`), `_lows_rel` (`maxlen=72`), `_log_rets` (`maxlen=72`), `_prior_v_minus` (`maxlen=360`).
- **Defaults**: `window = 72`, `downside_var_window = 20`, `prior_quantile_min = 25`, `prior_quantile_cap = 360`, `theta_c = 0.15`, `asym_min = 0.20`, `bear_asym_exit = -0.25`, `bear_range_exit = 0.35`.
- Gap (`contiguous_prev = False`) resets rolling price/return windows.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH`**: `not downside_ok` ($`V_{20}^- \ge Q_{0.95}^{\text{prior}}`$) AND $`A_{72} \lt -0.45`$ $`\Rightarrow`$ `p = (0.04, 0.28, 0.10, 0.58)`, `score = -1.0`.
- **`BULL`**: $`S_C \gt 0.15 \land A_{72} \gt 0.20 \land \text{downside\_ok}`$ $`\Rightarrow`$ `p = (0.70, 0.06, 0.22, 0.02)`.
- **`BEAR`**: $`A_{72} \lt -0.25 \lor (u_{72} \lt 0.35 \land A_{72} \lt 0)`$ $`\Rightarrow`$ `p = (0.08, 0.62, 0.23, 0.07)`.
- **`RANGE`**: Otherwise $`\Rightarrow`$ `p = (0.24, 0.18, 0.55, 0.03)`.
- **Protective-exit priority**: Non-blocking diagnostic/ensemble vote; `downside_var_ok = FALSE` immediately flags downside variance tail stress.

## 3. Mathematical Formulation

Over contiguous window $`W = 72`$:

```math
A_{W,t} = \frac{1}{2} \ln\!\left(\frac{\frac{1}{W}\sum_{j=0}^{W-1}\max(r_{t-j},0)^2 + \epsilon}{\frac{1}{W}\sum_{j=0}^{W-1}\min(r_{t-j},0)^2 + \epsilon}\right), \tag{1}
```

```math
u_{W,t} = \text{clip}\!\left(\frac{c_t - \min_{j < W} l_{t-j}}{\max_{j < W} h_{t-j} - \min_{j < W} l_{t-j} + \epsilon\max(c_t,1)},\; 0,\; 1\right), \qquad S_{C,t} = A_{W,t}\,(2 u_{W,t} - 1). \tag{2}
```

Downside variance tail gate on $`V_{20,t}^- = \frac{1}{20}\sum_{j=0}^{19}\min(r_{t-j}, 0)^2`$:

```math
\text{downside\_ok}_t = \mathbf{1}\!\left(V_{20,t}^- < Q_{0.95}^{\text{Type-7}}(V_{20,\,t-360:t-1}^-)\right). \tag{3}
```

Confidence is $`\text{clip}(\vert \tanh(1.5 S_{C,t})\vert , 0.15, 1.0)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`A_{W,t}`$ | `a_w` | 72-bar asymmetric log-semivolatility |
| $`u_{W,t}`$ | `u_w` | Normalized close location in 72-bar high–low envelope |
| $`S_{C,t}`$ | `s_c` | Range-weighted semivolatility score $`A_W(2u_W - 1)`$ |
| $`V_{20,t}^-`$ | `v_minus_20` | 20-bar realized downside variance |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Barndorff-Nielsen & Shephard (2004) — *Power and Bipower Variation with Stochastic Volatility and Jumps*
2. Caporin, Di Fonzo & Girolimetto (2024) — *Exploiting Intraday Decompositions in Realized Volatility Forecasting*
3. Andersen, Bollerslev & Diebold (2007) — *Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility* (`Review of Economics and Statistics`)
4. Patton, A. J., & Sheppard, K. (2015). "Good volatility, bad volatility: Signed jumps and the persistence of volatility." *Review of Economics and Statistics*, 97(3), 683–697. DOI: `10.1162/REST_a_00503`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026nemesis,
  author      = {{Black Candle Research}},
  title       = {Nemesis: Discovery v1 H-DISC-C3 Range-Weighted Asymmetric Log-Semivolatility},
  institution = {Black Candle Research},
  number      = {BCR-WP-062},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/h-disc-c3-range-semivol-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-061 Hades](./forward-gaussian-hmm-2d-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-063 Halcyon →](./kalman-ou-stationarity-v1.md)
