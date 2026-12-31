[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Aeolus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/lazybear-sqzmom-3-2-v2/)

# BCR-WP-034 · Aeolus

**LazyBear SqzMom 3/2 V2**

*Aeolus — The Bottled-Momentum Squeeze Releaser*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-034` |
| **Designation** | **Aeolus** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 1d (86400s bar, 60s release delay, 60s stop resolution, minimum_bars = 43) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Aeolus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/lazybear-sqzmom-3-2-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

LazyBear SqzMom 3/2 V2 is a daily BTC/USD contrarian trough-rebound strategy implemented purely in own-authored Black Candle Python (`compute_lazybear_sqzmom_causal` — zero third-party Pine script copied). It enters on the 4-bar momentum histogram deceleration pattern `["red", "maroon", "maroon", "maroon"]` and exits on the positive rollover `["lime", "green", "green"]`. V1 risked multi-month stranding in 2015–22 bear markets when `"lime"` never printed (`-69.73%` DD), while every tight `#644` stop was statistically falsified at `p >= 0.98` in `2023–24`. V2 adds a 2-`"red"` failed-trough breakdown exit (`Close < entry - 2×ATR14_1d`) and an ultra-wide `15%` (`3.5×ATR14_1d`) catastrophe floor.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` fresh 4-bar sequence reset post-sale), enter long when the trailing 4 daily Squeeze Momentum histogram colors equal `["red", "maroon", "maroon", "maroon"]` (negative momentum decelerating for 3 consecutive daily bars).
- **Ordinary Exit Rule (`lime_green_green_rollover_or_2red_below_entry_minus_2atr14_1d_trough_failure`):** 100% ordinary exit (`lime_green_green_rollover_or_2red_below_entry_minus_2atr14_1d_trough_failure`) when either (1) the trailing 3 daily histogram colors equal `["lime", "green", "green"]` (positive momentum rolling over), OR (2) 2 consecutive `"red"` daily closes print strictly below `entry_close - 2.0×ATR14_1d` (failed-trough invalidation).
- **Protective Stop (`ultra_wide_min_3p5_atr14_1d_or_15pct_capped_18pct_floor_1m_and_bid`):** Immutable per-lot ultra-wide catastrophe floor $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(0.82\,P_{\text{fill},j},\; \min(P_{\text{fill},j} - 3.5\,\text{ATR}_{14,1\text{d}},\; 0.85\,P_{\text{fill},j}))\bigr)`$ (`15%–18%` room, `stop_mode = ultra_wide_catastrophe`), monitored on `1m` lows and live bid. `2×ATR14_1d` stops/trails, `5%` fixed stops, and `20`-bar time expiries are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_fresh_red_maroon3_sequence_post_sale` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `2atr_1d_tight_stop`, `10pct_tight_cap`, `5pct_fixed_stop`, `2atr_1d_trail`, `20bar_time_expiry`

## 3. Mathematical Formulation

At each daily index $`i \ge 19`$, define the detrended price series over the trailing 20-bar Donchian/SMA midpoint:

```math
d_i = C_i - \frac{1}{2}\!\left(\frac{\max_{j=0}^{19} H_{i-j} + \min_{j=0}^{19} L_{i-j}}{2} + \frac{1}{20}\sum_{j=0}^{19} C_{i-j}\right) \tag{1}
```

**20-Point OLS Linear-Regression Endpoint ($`t \ge 38`$):** Using centered indices $`x_k = k - 9.5`$ ($`k = 0, \dots, 19`$, $`\sum x_k^2 = 665`$) on $`y_k = d_{t-19+k}`$:

```math
\bar{y}_t = \frac{1}{20}\sum_{k=0}^{19} y_k, \qquad \hat{\beta}_t = \frac{1}{665}\sum_{k=0}^{19} (k - 9.5)(y_k - \bar{y}_t), \qquad m_t = \bar{y}_t + 9.5\,\hat{\beta}_t \tag{2}
```

**4-Color Momentum State & Rules:**

```math
\text{color}_t = \begin{cases} \text{lime} & m_t > 0 \land m_t > m_{t-1} \\ \text{green} & m_t > 0 \land m_t \le m_{t-1} \\ \text{red} & m_t \le 0 \land m_t < m_{t-1} \\ \text{maroon} & m_t \le 0 \land m_t \ge m_{t-1} \end{cases} \tag{3}
```

```math
\text{Enter}_t = \mathbf{1}\bigl\{\text{flat}_t \land \text{reset}_t \land (\text{color}_{t-3:t} = [\text{red}, \text{maroon}, \text{maroon}, \text{maroon}])\bigr\} \tag{4}
```

```math
\text{Exit}_t = \mathbf{1}\Bigl\{\text{held}_t \land \bigl(\text{color}_{t-2:t} = [\text{lime}, \text{green}, \text{green}] \;\lor\; (\text{color}_{t-1:t} = [\text{red}, \text{red}] \land C_t < C_{\text{entry}} - 2.0\,\text{ATR}_{14,1\text{d}})\bigr)\Bigr\} \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`d_i`$ | Close minus average of 20-bar Donchian midpoint and 20-bar SMA |
| $`m_t`$ | 20-bar OLS linear-regression endpoint evaluated at $`k=19`$ (right endpoint) |
| $`\text{color}_t`$ | 4-state histogram sign & first-difference regime (`lime`, `green`, `red`, `maroon`) |
| $`P_{\text{stop},j}`$ | Ultra-wide `3.5×ATR14_1d` catastrophe floor clamped in `[15%, 18%]` |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Lo, Mamaysky & Wang (2000) — *Foundations of Technical Analysis*
2. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?*
3. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§D.3)
4. **External Citation:** Carter, J. F. (2012). *Mastering the Trade* (2nd ed.). McGraw-Hill (TTM Squeeze momentum concept).
5. **External Citation:** Black Candle own-authored Python implementation in `algos/:1032-1070`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026aeolus,
  author      = {{Black Candle Research}},
  title       = {Aeolus: LazyBear SqzMom 3/2 V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-034},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/lazybear-sqzmom-3-2-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-033 Perseus](./hudson-15m-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-035 Demeter →](./long-term-cycle-profit-v2.md)
