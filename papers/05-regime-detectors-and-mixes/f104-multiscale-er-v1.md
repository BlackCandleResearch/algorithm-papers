[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Nike.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/f104-multiscale-er-v1/)

# BCR-WP-055 · Nike

**Discovery v2 F1-04 Multi-Scale Kaufman Efficiency Ratio + Asymmetric Semivolatility**

*Nike — The Multi-Scale Trend-Efficiency Gauge*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-055` |
| **Designation** | **Nike** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h default (ER(12, 36, 72) = 2d, 6d, 12d; semivol_window = 36 = 6d) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Nike.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/f104-multiscale-er-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`F104MultiScaleERRegime` (Discovery v2 Family 1, arms `F1-02` & `F1-04`) separates clean, directional trending markets from high-churn choppy ranges by jointly measuring **multi-scale Kaufman Efficiency Ratios** across short (`12`), medium (`36`), and long (`72`) horizons together with **asymmetric realized log-semivolatility** (`asym_sv36`). It distinguishes healthy upward trend efficiency from violent downward crash efficiency (`er_12 >= 0.45`, `asym_sv36 < -0.85`).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`F104MultiScaleERConfig`)

- `_anchor_close`, `_closes_rel` (`deque(maxlen=74)`), `_log_rets` (`deque(maxlen=48)`).
- **Defaults**: `er_short = 12`, `er_mid = 36`, `er_long = 72`, `semivol_window = 36`, `er_mid_min = 0.32`, `er_long_min = 0.22`, `er_geo_min = 0.30`, `bull_asym_min = 0.30`, `bear_asym_max = -0.35`.
- Requires `73` contiguous closes and `36` returns before emitting `TriBool.TRUE`. Gap (`contiguous_prev = False`) clears buffers cleanly.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH`**: $`\text{ER}_{12} \ge 0.45 \land A_{36} \lt -0.85 \land d_{36} \lt -0.05`$ $`\Rightarrow`$ `p = (0.04, 0.28, 0.08, 0.60)`, `score = -1.0`.
- **`BULL`**: `f104_bull` ($`\text{ER}_{36} \ge 0.32 \land \text{ER}_{72} \ge 0.22 \land A_{36} \gt 0.30 \land d_{36} \gt 0`$) OR `f102_bull` ($`\text{ER}_{\text{geo}} \ge 0.30 \land \text{SR}_{36} \ge 1.30 \land d_{36} \gt 0`$) $`\Rightarrow`$ `p = (0.68, 0.07, 0.23, 0.02)`.
- **`BEAR`**: Non-crash with $`A_{36} \lt -0.35 \land \text{ER}_{36} \ge 0.22`$ $`\Rightarrow`$ `p = (0.08, 0.64, 0.21, 0.07)`.
- **`RANGE`**: Otherwise $`\Rightarrow`$ `p = (0.23, 0.19, 0.55, 0.03)`.
- **Protective-exit priority**: Entry/swing-quality classifier; protective stops remain unconditionally permitted.

## 3. Mathematical Formulation

With $`c_t = C_t / C_0`$ and $`r_t = \ln(c_t / c_{t-1})`$:

```math
\text{ER}_L(t) = \frac{|c_t - c_{t-L}|}{\sum_{i=t-L+1}^{t} |c_i - c_{i-1}|} \in [0, 1], \qquad \text{ER}_{\text{geo}}(t) = \Big(\text{ER}_{12}(t)\,\text{ER}_{36}(t)\,\text{ER}_{72}(t)\Big)^{1/3}. \tag{1}
```

Upside and downside realized semivariances over $`W = 36`$ bars:

```math
V_t^+ = \frac{1}{36} \sum_{j=0}^{35} \max(r_{t-j}, 0)^2, \qquad V_t^- = \frac{1}{36} \sum_{j=0}^{35} \min(r_{t-j}, 0)^2, \tag{2}
```

```math
A_{36,t} = \frac{1}{2} \ln\!\left(\frac{V_t^+ + \epsilon}{V_t^- + \epsilon}\right), \qquad \text{SR}_{36,t} = \sqrt{\frac{V_t^+ + \epsilon}{V_t^- + \epsilon}} = e^{A_{36,t}}, \qquad d_{36,t} = \ln\!\left(\frac{c_t}{c_{t-36}}\right). \tag{3}
```

Confidence is $`\text{clip}\!\big(0.85 \max(\text{ER}_{\text{geo}}, 1 - \text{ER}_{\text{geo}}),\; 0.15,\; 1.0\big)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\text{ER}_{12}, \text{ER}_{36}, \text{ER}_{72}`$ | `er_12`, `er_36`, `er_72` | Kaufman path efficiency ratios at 12, 36, and 72 bars |
| $`\text{ER}_{\text{geo}}`$ | `er_geo` | Geometric mean tri-scale path efficiency |
| $`V_t^+, V_t^-`$ | `v_plus`, `v_minus` | Upside and downside 36-bar realized semivariances |
| $`A_{36,t}, \text{SR}_{36,t}`$ | `asym_sv36`, `semivol_ratio` | Log-semivolatility asymmetry and semivolatility ratio |
| $`d_{36,t}`$ | `net_drift` | 36-bar cumulative log drift |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Barndorff-Nielsen & Shephard (2004) — *Power and Bipower Variation with Stochastic Volatility and Jumps* (`Journal of Financial Econometrics`, DOI: `10.1093/jjfinec/nbh001`)
2. Caporin, Di Fonzo & Girolimetto (2024) — *Exploiting Intraday Decompositions in Realized Volatility Forecasting* (`Journal of Financial Econometrics`, DOI: `10.1093/jjfinec/nbae014`)
3. Shen, Urquhart & Wang (2022) — *Bitcoin Intraday Time Series Momentum*
4. Kaufman, P. J. (1995). *Smarter Trading: Improving Performance in Changing Markets*. McGraw-Hill (Kaufman Efficiency Ratio).
5. Barndorff-Nielsen, O. E., Kinnebrock, S., & Shephard, N. (2010). "Measuring downside risk — realised semivariance." In *Volatility and Time Series Econometrics*, Oxford University Press.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026nike,
  author      = {{Black Candle Research}},
  title       = {Nike: Discovery v2 F1-04 Multi-Scale Kaufman Efficiency Ratio + Asymmetric Semivolatility},
  institution = {Black Candle Research},
  number      = {BCR-WP-055},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/f104-multiscale-er-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-054 Aether](./ema200-context-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-056 Scylla →](./f2-skew-vov-tail-v1.md)
