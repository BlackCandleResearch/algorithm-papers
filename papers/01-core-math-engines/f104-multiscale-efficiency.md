[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Atalanta.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/f104-multiscale-efficiency/)

# BCR-WP-007 · Atalanta

**F1-04 — Multi-Scale Kaufman Efficiency Ratio & Asymmetric Log-Semivolatility**

*Atalanta — The Swift-Striding Efficiency Filter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-007` |
| **Designation** | **Atalanta** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | 4h completed UTC candles + aligned completed 1d daily trend permission (EMA200) |
| **Universe** | Kraken BTC/USD (XBTUSD) spot, long-or-cash only (generalizes to liquid crypto majors) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Atalanta.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/f104-multiscale-efficiency/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`F1-04` is Black Candle's multi-scale directional-efficiency and volatility-asymmetry entry backbone—an alternative to pure Donchian breakouts (`P150`). Rather than triggering on a single price-high crossing, `F1-04` requires **simultaneous structural path efficiency** across medium (`36` bars / 6 days) and slow (`72` bars / 12 days) horizons, **positive upside-over-downside semivolatility dominance** ($`A_{36} \gt 0.30`$), **causal daily macro-trend alignment** ($`\text{Close}_{1d} \gt \text{EMA}_{200,1d}`$), and **48-bar log growth exceeding $`1.5\times`$ the round-trip transaction cost hurdle**.

Its ordinary exit triggers cleanly on either daily macro-trend breakdown ($`\text{Close}_{1d} \lt 0.98\,\text{EMA}_{200,1d}`$) or joint downside-volatility flip below the 48-bar EMA ($`A_{36} \lt -0.35 \wedge C_t \lt \text{EMA}_{48,t}`$).

## 2. Algorithm Specification

### Inputs

- `bars: CausalOHLCVT` (`4h` completed candles).
- Optional `bars_1d: CausalOHLCVT` (strictly aligned via `align_completed_higher_tf(bars.close_ts, bars_1d.close_ts)`; fallback uses `200 * bars_per_day` EMA on `4h` closes).
- `round_trip_log_cost` ($`\kappa_{\text{rt}}`$, default `0.0168` = 168 bps retail round-trip).

### Step-by-Step Rules

1. **Gap-Aware Kaufman Efficiency Ratios:** Track contiguous bar streaks (`streak[i]`); compute `ER36` and `ER72` only when `streak[i] >= period`.
2. **Asymmetric Log-Semivolatility (`A_36`):** Over the trailing `36` contiguous log returns, separate squared positive and negative returns into $`v^+`$ and $`v^-`$, then compute $`A_{36} = \frac{1}{2}\ln((v^+ + \varepsilon)/(v^- + \varepsilon))`$ clamped to $`[-5, +5]`$.
3. **Daily Macro Alignment:** Compute causal `EMA200` on completed daily closes and align strictly causally (`d_close_ts <= bar_close_ts`).
4. **Raw Entry Trigger (`raw_break`):** Fires when all five conditions hold simultaneously:
5. `d_close[t] > d_ema200[t]`
6. `er36[t] >= 0.32`
7. `er72[t] >= 0.22`
8. `asym_sv36[t] > 0.30`
9. `ln(C_t / C_{t-48}) > 1.5 * round_trip_log_cost`

with `raw_reset_ok[t] = not raw_break[t - 1]`.

1. **Ordinary Exit (`ordinary_exit`):** Fires when `d_close[t] < 0.98 * d_ema200[t]` **or** (`asym_sv36[t] < -0.35` **and** `C_t < EMA48[t]`).

### Invariants

- Strictly gap-safe: `compute_kaufman_er_causal` and `compute_asymmetric_log_semivol_causal` emit `NaN` across any non-contiguous bar break.
- Higher-timeframe causality: daily bars enter only after `bars_1d.close_ts <= bars.close_ts[t]`.

## 3. Mathematical Formulation

**Kaufman Efficiency Ratio (Period $`N \in \{36, 72\}`$):**

```math
\text{ER}_{N,t} = \operatorname{clip}\!\left(\frac{|C_t - C_{t-N}|}{\varepsilon + \sum_{k=0}^{N-1} |C_{t-k} - C_{t-k-1}|},\; 0,\; 1\right) \tag{1}
```

**Asymmetric Log-Semivolatility ($`W = 36`$):** Let $`r_k = \ln(C_k / C_{k-1})`$, $`v^+_{36,t} = \frac{1}{36}\sum_{k=t-35}^{t} r_k^2 \mathbf{1}_{\{r_k \gt 0\}}`$, and $`v^-_{36,t} = \frac{1}{36}\sum_{k=t-35}^{t} r_k^2 \mathbf{1}_{\{r_k \lt 0\}}`$:

```math
A_{36,t} = \operatorname{clip}\!\left(\frac{1}{2}\ln\!\left(\frac{v^+_{36,t} + \varepsilon}{v^-_{36,t} + \varepsilon}\right),\; -5,\; +5\right) \tag{2}
```

**Entry & Ordinary Exit Rules:**

```math
\text{raw\_break}_t = \mathbf{1}\!\left\{C^{(1d)}_t > \text{EMA}_{200,t}^{(1d)}\;\wedge\; \text{ER}_{36,t} \ge 0.32 \;\wedge\; \text{ER}_{72,t} \ge 0.22 \;\wedge\; A_{36,t} > 0.30 \;\wedge\; \ln\!\frac{C_t}{C_{t-48}} > 1.5\kappa_{\text{rt}}\right\} \tag{3}
```

```math
\text{exit}_t = \mathbf{1}\!\left\{\left(C^{(1d)}_t < 0.98\,\text{EMA}_{200,t}^{(1d)}\right) \;\vee\; \left(A_{36,t} < -0.35 \;\wedge\; C_t < \text{EMA}_{48,t}\right)\right\} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\text{ER}_{N,t}`$ | $`N`$-bar Kaufman Efficiency Ratio $`\in [0, 1]`$ |
| $`v^+_{36,t}, v^-_{36,t}`$ | Upside & downside 36-bar realized semivariances |
| $`A_{36,t}`$ | Log-ratio of upside-to-downside semivolatility |
| $`\kappa_{\text{rt}}`$ | Round-trip log transaction cost (`0.0168` default) |
| $`\text{EMA}_{200}^{(1d)}`$ | Strictly aligned completed-daily 200-bar EMA |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Entry Backbone (f104_er_semivol_asymmetric preset; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Caporin, M., Di Fonzo, T., & Girardi, A. (2024). *Exploiting Intraday Decompositions in Realized Volatility Forecasting*
2. Wood, K., Roberts, S., & Zohren, S. (2021). *Slow Momentum with Fast Reversion: A Trading Strategy Using Deep Learning and Changepoint Detection*
3. Daniel, K., & Moskowitz, T. J. (2016). *Momentum Crashes*
4. Kaufman, P. J. (1995). *Smarter Trading: Improving Performance in Changing Markets*. McGraw-Hill.
5. Barndorff-Nielsen, O. E., Kinnebrock, S., & Shephard, N. (2010). *Measuring Downside Risk — Realised Semivariance*. In *Volatility and Time Series Econometrics*, Oxford University Press. DOI: `10.1093/acprof:oso/9780199549498.003.0007`.
6. Patton, A. J., & Sheppard, K. (2015). *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility*. Review of Economics and Statistics, 97(3), 683–697. DOI: `10.1162/REST_a_00503`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026atalanta,
  author      = {{Black Candle Research}},
  title       = {Atalanta: F1-04 — Multi-Scale Kaufman Efficiency Ratio \& Asymmetric Log-Semivolatility},
  institution = {Black Candle Research},
  number      = {BCR-WP-007},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/f104-multiscale-efficiency/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-006 Daedalus](./execution-643-policies.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-008 Themis →](./har-tilt-m3-sizer.md)
