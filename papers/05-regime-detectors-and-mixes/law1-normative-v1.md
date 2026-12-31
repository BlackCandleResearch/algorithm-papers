[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Dike.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/law1-normative-v1/)

# BCR-WP-064 · Dike

**Law I 7-Condition Normative Classifier**

*Dike — The Normative Law-I Regime Arbiter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-064` |
| **Designation** | **Dike** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h default (r60_bars = 60 = 10d, crash_day_bars = 6 = 24h, rv_window_bars = 6 = 24h) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Dike.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/law1-normative-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`LawIClassifier` implements the Black Candle Five Laws v1 normative 7-condition market-regime taxonomy (`bull`, `bear`, `sideways`, `crash`, `volatility`, `recovery`, `low_liquidity`) as a causal streaming state machine. It enforces the **Kleene `UNKNOWN` honesty invariant**: whenever a required history window is incomplete or live L2 order-book metrics (`l2_spread_bps`, `l2_depth`) are absent, the corresponding predicate evaluates strictly to `TriBool.UNKNOWN` rather than fabricating an OHLCV proxy or silently coercing to `FALSE`.

## 2. Algorithm Specification

### 2.1 Inputs

- **Bar**: `RegimeBar` (`close_ts`, `open`, `high`, `low`, `close`, `volume`, `trades`, `contiguous_prev`).
- **Optional kwargs**: `l2_spread_bps` (live bid-ask spread in bps), `l2_depth` (live order-book depth), `sub_hour_drop_frac` (sub-hour peak-to-close drawdown fraction).

### 2.2 State Variables & Config Defaults (`LawIConfig`)

- Scale anchor `_anchor_close` (normalized relative closes $`c_t = C_t / C_0`$), `_rel_closes`, `_log_rets`, `_rv_history` (cap `720`), `_l2_spread_history` (cap `720`), `_l2_depth_anchor`, `_l2_depth_history` (cap `720`), cycle peak `_cycle_peak_rel`, `_cycle_peak_idx`, `_cycle_trough_rel`.
- **Gap handling**: On `contiguous_prev = False`, `_rel_closes` and `_log_rets` are cleared so $`R_{60}`$, crash drops, and $`\text{RV}_{24\text{h}}`$ never straddle an outage gap.
- **Thresholds**:
- `r60_bars = 60`, `r60_threshold = 0.10` ($`\pm 10\%`$).
- `crash_short_bars = 1`, `crash_short_drop = 0.05` ($`5\%`$), `crash_day_bars = 6`, `crash_day_drop = 0.10` ($`10\%`$).
- `rv_window_bars = 6`, `rv_min_history = 30`, `rv_quantile = 0.95`.
- `recovery_drawdown_min = 0.20`, `recovery_rebound_min = 0.10`, `recovery_min_bars_since_peak = 30`.
- `l2_min_history = 30`, `l2_spread_quantile = 0.90`, `l2_depth_quantile = 0.10`.

### 2.3 Regime Outputs & Protective-Exit Priority

- **Crash override**: If `crash == TriBool.TRUE`, immediately outputs `RegimeState.CRASH` with $`(0.04, 0.26, 0.05, 0.65)`$, `signal_score = -1.0`, `confidence = max(conf, 0.85)`, `exposure_cap = 0.50` even during primary $`R_{60}`$ warmup.
- **Warmup**: If `primary_known == TriBool.UNKNOWN` and no crash, returns `RegimeState.UNKNOWN` (`is_known = UNKNOWN`) while still reporting exact `flags` (`low_liquidity = UNKNOWN`, etc.).
- **Primary states**: `BULL` ($`p_{\text{BULL}} = 0.55 + 0.25 c`$, `cap = 1.0`), `BEAR` ($`p_{\text{BEAR}} = 0.55 + 0.25 c`$, `cap = 0.50`), `RANGE` ($`p_{\text{RANGE}} = 0.55 + 0.20 c`$, `cap = 1.0`), with crash weight elevated when `volatility == TRUE` (`0.08` in bull, `0.16` in bear).
- **Protective-exit priority**: Protective stops are never blocked; crash and volatility flags feed directly into `EMA200ContextRegime` and `OrthogonalRegimeEnsemble` to tighten stops and veto new directional risk.

## 3. Mathematical Formulation

Let $`c_t = C_t / C_0`$ and $`r_t = \ln(c_t / c_{t-1})`$. All inequalities use `M121c` integer quantization at scale $`10^9`$.

1. **Macro Trend (Conditions 1–3)**: For $`t \gt 60`$ contiguous bars,

```math
R_{60,t} = \frac{c_t - c_{t-60}}{c_{t-60}}, \tag{1}
```

```math
\text{bull}_t = \mathbf{1}(R_{60,t} > 0.10), \qquad \text{bear}_t = \mathbf{1}(R_{60,t} < -0.10), \qquad \text{sideways}_t = \neg \text{bull}_t \land \neg \text{bear}_t, \tag{2}
```

```math
\text{conf}_t = \text{clip}\!\left(1 - \exp\!\left(-\frac{\min(|R_{60,t}-0.10|,|R_{60,t}+0.10|)}{0.05}\right),\; 0.05,\; 1.0\right). \tag{3}
```

1. **Crash Overlay (Condition 4 — Kleene OR)**:

```math
D_{\text{short},t} = \begin{cases}\max(0, d_{\text{sub-hour},t}) & \text{if supplied},\\ \max\!\left(0, \dfrac{\max_{j \in [t-1,t]} c_j - c_t}{\max_{j \in [t-1,t]} c_j}\right) & \text{otherwise},\end{cases} \qquad D_{24\text{h},t} = \max\!\left(0, \dfrac{\max_{j \in [t-6,t]} c_j - c_t}{\max_{j \in [t-6,t]} c_j}\right), \tag{4}
```

```math
\text{crash}_t = \text{TriBool}(D_{\text{short},t} \ge 0.05) \;\lor_{\mathbb{K}_3}\; \text{TriBool}(D_{24\text{h},t} \ge 0.10). \tag{5}
```

1. **Volatility Explosion (Condition 5 — Strictly Prior Type-7 Quantile)**:

```math
\text{RV}_{24\text{h},t} = \sqrt{\sum_{j=0}^{5} r_{t-j}^2}, \qquad \text{vol}_t = \mathbf{1}\!\left(\text{RV}_{24\text{h},t} > Q_{0.95}^{\text{Type-7}}(\text{RV}_{24\text{h},\, t-720 : t-1})\right), \tag{6}
```

evaluated strictly on prior history before appending $`\text{RV}_{24\text{h},t}`$ (requires $`\ge 30`$ prior observations).

1. **Prolonged Recovery (Condition 6)**: Tracking running peak $`c_t^{\text{peak}}`$ at index $`t_{\text{peak}}`$ and post-peak trough $`c_t^{\text{trough}}`$:

```math
\text{DD}_t^{\text{peak}} = \frac{c_t^{\text{peak}} - c_t^{\text{trough}}}{c_t^{\text{peak}}}, \qquad \text{Reb}_t = \frac{c_t - c_t^{\text{trough}}}{c_t^{\text{trough}}}, \tag{7}
```

```math
\text{recovery}_t = \mathbf{1}\!\left(c_t < c_t^{\text{peak}} \land \text{DD}_t^{\text{peak}} \ge 0.20 \land (t - t_{\text{peak}}) \ge 30 \land \text{Reb}_t \ge 0.10\right). \tag{8}
```

1. **Low Liquidity (Condition 7 — Kleene L2 Honesty)**:

```math
\text{low\_liq}_t = \text{TriBool}\!\left(s_t^{\text{L2}} > Q_{0.90}^{\text{prior}}(s^{\text{L2}})\right) \;\lor_{\mathbb{K}_3}\; \text{TriBool}\!\left(\tilde{d}_t^{\text{L2}} < Q_{0.10}^{\text{prior}}(\tilde{d}^{\text{L2}})\right), \tag{9}
```

where $`\tilde{d}_t^{\text{L2}} = d_t^{\text{L2}} / d_0^{\text{L2}}`$; when L2 inputs are absent, both operands are `UNKNOWN`, yielding `UNKNOWN`.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`c_t`$ | `c_rel` | Scale-anchored close $`C_t / C_0`$ |
| $`R_{60,t}`$ | `r60` | 60-bar simple relative return |
| $`D_{\text{short},t}, D_{24\text{h},t}`$ | `d_short`, `d_day` | Peak-to-close short and 24h drawdown fractions |
| $`\text{RV}_{24\text{h},t}`$ | `rv_now` | 6-bar realized volatility |
| $`Q_q^{\text{Type-7}}`$ | `causal_type7_quantile` | Pure-stdlib R/NumPy Type-7 empirical quantile |
| $`s_t^{\text{L2}}, \tilde{d}_t^{\text{L2}}`$ | `l2_spread_bps`, `d_rel` | Live L2 spread (bps) and anchor-normalized L2 depth |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Amihud (2002) — *Illiquidity and Stock Returns: Cross-Section and Time-Series Effects* (`Journal of Financial Markets`, DOI: `10.1016/S1386-4181(01)00024-6`)
2. Andersen & Bondarenko (2014) — *VPIN and the Flash Crash* (`Journal of Financial Markets`, DOI: `10.1016/j.finmar.2013.05.005`)
3. Daniel & Moskowitz (2016) — *Momentum Crashes* (`Journal of Financial Economics`, DOI: `10.1016/j.jfineco.2015.12.002`)
4. Kleene, S. C. (1952). *Introduction to Metamathematics*. North-Holland (Strong 3-valued logic).
5. Hyndman, R. J., & Fan, Y. (1996). "Sample quantiles in statistical packages." *The American Statistician*, 50(4), 361–365 (Type-7 quantile estimator). DOI: `10.1080/00031305.1996.10473566`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026dike,
  author      = {{Black Candle Research}},
  title       = {Dike: Law I 7-Condition Normative Classifier},
  institution = {Black Candle Research},
  number      = {BCR-WP-064},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/law1-normative-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-063 Halcyon](./kalman-ou-stationarity-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-065 Sphinx →](./lo-mackinlay-vr-v1.md)
