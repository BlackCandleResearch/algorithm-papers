[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Theia.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/f603-vol-skew-v1/)

# BCR-WP-060 · Theia

**Discovery v2 F6-03 Golden/Death Cross Hysteresis + Stepped Vol-Skew**

*Theia — The Volatility-and-Skew Clarity Filter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-060` |
| **Designation** | **Theia** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 1d canonical (bars_per_year = 365.25; used as daily structural anchor in MIX-07) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Theia.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/f603-vol-skew-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`F603VolSkewRegime` (Discovery v2 Family 6, arm `F6-03`) pairs a $`\pm 1.5\%`$ hysteresis golden/death cross (`EMA50 / EMA200`) with a 3-level stepped exposure ceiling $`\{0.0, 0.5, 1.0\}`$ conditioned on annualized realized volatility ($`\text{RV}_{20,\text{ann}} \le 60\%`$) and rolling 36-bar return skewness ($`\text{skew}_{36} \ge -0.35`$). A wide `0.35` rebalance deadband prevents turnover when toggling between intermediate weights while allowing immediate `0.0` cash exits on a death cross.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`F603VolSkewConfig`)

- `_ema50`, `_ema200`, `_rets` (`deque(maxlen=36)`), `_trend_on: bool`, `_applied_weight: float`.
- **Defaults**: `fast_ema_len = 50`, `slow_ema_len = 200`, `cross_band = 0.015`, `rv_window = 20`, `skew_window = 36`, `bars_per_year = 365.25`, `rv_ann_ceiling = 0.60`, `skew_floor = -0.35`, `rebalance_deadband = 0.35`, `warmup_bars = 50`.
- On `contiguous_prev = False`: clears `_rets`, resets `_ema50`, `_ema200`, `_bars_seen = 0`, and returns `UNKNOWN` preserving `_applied_weight`.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`trend_on == False` (`BEAR`)**: `p = (0.10, 0.65, 0.20, 0.05)`, `exposure_cap = 0.0`, `applied_weight` immediately drops to `0.0` (bypassing deadband).
- **`trend_on == True` and calm (`raw_target == 1.0`, `BULL`)**: `p = (0.72, 0.06, 0.20, 0.02)`, `exposure_cap = 1.0`.
- **`trend_on == True` and elevated vol or negative skew (`raw_target == 0.5`)**: `RANGE` if $`\text{RV}_{20,\text{ann}} \gt 0.60`$ else `BULL`, `p = (0.44, 0.14, 0.34, 0.08)`, `exposure_cap = 0.5`.
- **Protective-exit priority**: Zero-weight exits bypass the `0.35` rebalance deadband immediately; protective stops remain unconditionally permitted.

## 3. Mathematical Formulation

With $`c_t = C_t / C_0`$, $`r_t = \ln(c_t / c_{t-1})`$, and recursive $`\text{EMA}_{50,t}, \text{EMA}_{200,t}`$:

```math
\rho_t = \frac{\text{EMA}_{50,t}}{\max(\text{EMA}_{200,t}, \epsilon)}, \qquad T_t = \begin{cases} 1 & T_{t-1}=0 \land \rho_t > 1.015,\\ 0 & T_{t-1}=1 \land \rho_t < 0.985,\\ T_{t-1} & \text{otherwise.}\end{cases} \tag{1}
```

Rolling 20-bar annualized volatility and 36-bar sample skewness:

```math
\text{RV}_{20,\text{ann},t} = \sqrt{\frac{365.25}{20} \sum_{j=0}^{19} (r_{t-j} - \bar{r}_{20})^2}, \qquad \text{skew}_{36,t} = \frac{\frac{1}{36}\sum_{j=0}^{35} (r_{t-j} - \bar{r}_{36})^3}{\left(\frac{1}{36}\sum_{j=0}^{35} (r_{t-j} - \bar{r}_{36})^2 + \epsilon\right)^{3/2}}. \tag{2}
```

Stepped target exposure $`w_t^{\text{raw}}`$ and deadband-filtered applied weight $`w_t^{\text{app}}`$:

```math
w_t^{\text{raw}} = \begin{cases} 0.0 & \text{if } T_t = 0,\\ 1.0 & \text{if } T_t = 1 \land \text{RV}_{20,\text{ann},t} \le 0.60 \land \text{skew}_{36,t} \ge -0.35,\\ 0.5 & \text{otherwise,}\end{cases} \tag{3}
```

```math
w_t^{\text{app}} = \begin{cases} w_t^{\text{raw}} & \text{if } |w_t^{\text{raw}} - w_{t-1}^{\text{app}}| \ge 0.35 \;\lor\; w_t^{\text{raw}} = 0.0,\\ w_{t-1}^{\text{app}} & \text{otherwise.}\end{cases} \tag{4}
```

Confidence is $`\text{clip}(\vert \rho_t - 1\vert /0.06, 0.20, 1.0)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\rho_t`$ | `cross_ratio` | $`\text{EMA}_{50} / \text{EMA}_{200}`$ ratio |
| $`T_t`$ | `self._trend_on` | $`\pm 1.5\%`$ hysteresis golden/death cross latch |
| $`\text{RV}_{20,\text{ann},t}`$ | `rv_ann` | 20-bar annualized return standard deviation |
| $`\text{skew}_{36,t}`$ | `skew_36` | 36-bar standardized third central moment |
| $`w_t^{\text{raw}}, w_t^{\text{app}}`$ | `raw_target`, `self._applied_weight` | Raw stepped target and deadband-applied exposure ceiling |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Moreira & Muir (2017) — *Volatility-Managed Portfolios* (`Journal of Finance`, DOI: `10.1111/jofi.12513`)
2. Cederburg et al. (2020) — *On the Performance of Volatility-Managed Portfolios* (`Journal of Financial Economics`)
3. Fernandez-Perez et al. (2018) — *The Skewness of Commodity Futures Returns* (`Journal of Banking & Finance`, DOI: `10.1016/j.jbankfin.2017.06.015`)
4. Grobys et al. (2025) — *Cryptocurrency Momentum Has (Not) Its Moments* (`Financial Markets and Portfolio Management`, DOI: `10.1007/s11408-025-00474-9`)
5. Barroso, P., & Santa-Clara, P. (2015). "Momentum has its moments." *Journal of Financial Economics*, 116(1), 111–120. DOI: `10.1016/j.jfineco.2014.11.010`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026theia,
  author      = {{Black Candle Research}},
  title       = {Theia: Discovery v2 F6-03 Golden/Death Cross Hysteresis + Stepped Vol-Skew},
  institution = {Black Candle Research},
  number      = {BCR-WP-060},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/f603-vol-skew-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-059 Helios](./f5-cross-asset-breadth-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-061 Hades →](./forward-gaussian-hmm-2d-v1.md)
