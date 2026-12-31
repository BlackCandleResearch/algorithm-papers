[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Bellerophon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/breakout-20-10-v2/)

# BCR-WP-025 · Bellerophon

**Breakout 20/10 V2**

*Bellerophon — The Swift Twenty-Bar Vaulting Rider*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-025` |
| **Designation** | **Bellerophon** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 22) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Bellerophon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/breakout-20-10-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Breakout 20/10 V2 is the fast 4-hour BTC/USD Donchian channel breakout strategy (`20`-bar high entry, `10`-bar low exit, `2.0×ATR14_4h` entry-frozen stop). Backtesting showed that the lagging daily `EMA200` filter hurt `4h` `20/10` breakouts by `-20.96 pp` (`+17.95% -> -3.01%`), whereas adding the `M125` strong-candle quality filter (bullish body `>= 50%` of bar range AND close in top `25%` of range) improved breakout quality (`standardized notional` in `p150-reset`). V2 auto-enrolls `wic.kraken.four-hour.position.v2` with `1m` low + live bid stops, `C2c` combined reset, `M100` dust sweep, `HarTiltM3Sizer`, and `MicrostructureExecutionRouter`.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` combined non-breakout / strong-candle reset), enter long via `HarTiltM3Sizer` + `MicrostructureExecutionRouter` when $`C_t \gt \max_{j=1}^{20} H_{t-j}`$ AND the `M125` strong-candle predicate holds: $`(C_t - O_t) \ge 0.50(H_t - L_t)`$ and $`(C_t - L_t)/(H_t - L_t) \ge 0.75`$ (with $`H_t \gt L_t`$).
- **Ordinary Exit Rule (`donchian_10bar_prior_low_channel_exit`):** 100% ordinary exit (`donchian_10bar_prior_low_channel_exit`) when $`C_t \lt \min_{j=1}^{10} L_{t-j}`$ on a completed 4h close.
- **Protective Stop (`entry_frozen_2.0x_atr14_4h_1m_low_and_live_bid_stop`):** Entry-frozen protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}})`$ (`stop_mode = atr_entry_frozen`) on completed `1m` lows and fresh live bid (`0ms` market). Trailing stops, `30`-bar expiries, and `+5%` gain caps are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_combined_non_breakout_or_m125_strong_candle_reset` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `daily_ema200_breakout_lag`, `2atr_trailing_stop`, `atr_now_dynamic_stop_tightening`, `retest_anchor_loss_exit`, `macd_histogram_turn_exit`

## 3. Mathematical Formulation

On completed `4h` BTC/USD bars ($`N \ge 22`$), define the prior 20-bar high, prior 10-bar low, and `M125` strong-candle quality filter:

```math
H^{(20)}_{t-1} = \max_{j=1}^{20} H_{t-j}, \qquad L^{(10)}_{t-1} = \min_{j=1}^{10} L_{t-j} \tag{1}
```

```math
\text{StrongCandle}_t = \mathbf{1}\!\left\{H_t > L_t \;\land\; \frac{C_t - O_t}{H_t - L_t} \ge 0.50 \;\land\; \frac{C_t - L_t}{H_t - L_t} \ge 0.75\right\} \tag{2}
```

**Entry, Ordinary Exit & Entry-Frozen Stop:**

```math
\text{Enter}_t = \mathbf{1}\bigl\{\text{flat}_t \land \text{reset}_t \land (C_t > H^{(20)}_{t-1}) \land \text{StrongCandle}_t\bigr\} \tag{3}
```

```math
\text{Exit}_t = \mathbf{1}\bigl\{\text{held}_t \land (C_t < L^{(10)}_{t-1})\bigr\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}}\bigr) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`H^{(20)}_{t-1}, L^{(10)}_{t-1}`$ | Prior 20-bar highest high and prior 10-bar lowest low (excluding bar $`t`$) |
| $`\text{StrongCandle}_t`$ | Bullish body $`\ge 50\%`$ of high-low range and close in top $`25\%`$ of range |
| $`\text{ATR}_{14,4\text{h}}`$ | 14-bar Wilder Average True Range frozen at entry fill |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. **In-Repo PDF:** Moskowitz, Ooi & Pedersen (2012) — *Time Series Momentum*
3. **In-Repo PDF:** Hudson & Urquhart (2021) — *Technical Trading and Cryptocurrencies*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§E.1)
5. **In-Repo Bot Doc:** Recipe Study #644
6. **External Citation:** Donchian, R. D. (1960). High Finance in Copper. *Financial Analysts Journal*, 16(6), 133–142 (original Donchian channel breakout).
7. **External Citation:** Faith, C. (2007). *Way of the Turtle*. McGraw-Hill (20/10 & 55/20 breakout channel + 2N ATR stop).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026bellerophon,
  author      = {{Black Candle Research}},
  title       = {Bellerophon: Breakout 20/10 V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-025},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/breakout-20-10-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-024 Chiron](./bc-svapo-4h.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-026 Heracles →](./breakout-55-20-v2.md)
