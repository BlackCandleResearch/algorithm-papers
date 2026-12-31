[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Heracles.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/breakout-55-20-v2/)

# BCR-WP-026 · Heracles

**Breakout 55/20 V2**

*Heracles — The Enduring Fifty-Five-Bar Barrier Breaker*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-026` |
| **Designation** | **Heracles** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 57) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Heracles.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/breakout-55-20-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Breakout 55/20 V2 is the slow 4-hour BTC/USD Donchian channel breakout strategy (`55`-bar high entry, `20`-bar low exit, `3.0×ATR14_4h` entry-frozen stop). Its V1 control (`slow_55_20_2atr-control`) was the **#1 net-positive frozen `#552` recipe** (`+96.75%` net, `-21.66%` DD), and widening the initial stop to `3.0×ATR14_4h` lifted `2023–24` return to **`+113.50%` with `-20.92%` MaxDD**. Every tightened/trailing exit (`2×ATR` trail, `30`-bar expiry, `+5%` cap, `NEUTRAL`, `ATR-NOW`, `PERCENT-HIGH`, `RETEST`, MACD turn) was statistically falsified against it. It is also an active whitelisted sleeve of the Phase 4 Meta-Bot.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` combined non-breakout reset), enter long via `HarTiltM3Sizer` + `MicrostructureExecutionRouter` when $`C_t \gt \max_{j=1}^{55} H_{t-j}`$ (`require_m125_strong_candle = False`). Unfiltered `-control_v2` is preferred (`-daily` EMA200 cut `2023–24` return by `-29.98 pp`).
- **Ordinary Exit Rule (`donchian_20bar_prior_low_channel_exit`):** 100% ordinary exit (`donchian_20bar_prior_low_channel_exit`) when $`C_t \lt \min_{j=1}^{20} L_{t-j}`$ on a completed 4h close.
- **Protective Stop (`entry_frozen_3.0x_atr14_4h_1m_low_and_live_bid_stop`):** Entry-frozen protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 3.0\,\text{ATR}_{14,4\text{h}})`$ (`stop_mode = atr_entry_frozen`) on completed `1m` lows and fresh live bid (`0ms` market). Trailing stops, dynamic `ATR-NOW`, `RETEST`, and profit caps are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_combined_non_breakout_or_m125_strong_candle_reset` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `daily_ema200_breakout_lag`, `2atr_trailing_stop`, `atr_now_dynamic_stop_tightening`, `retest_anchor_loss_exit`, `macd_histogram_turn_exit`

## 3. Mathematical Formulation

On completed `4h` BTC/USD bars ($`N \ge 57`$):

```math
H^{(55)}_{t-1} = \max_{j=1}^{55} H_{t-j}, \qquad L^{(20)}_{t-1} = \min_{j=1}^{20} L_{t-j} \tag{1}
```

**Entry, Ordinary Exit & Wide Entry-Frozen Stop:**

```math
\text{Enter}_t = \mathbf{1}\bigl\{\text{flat}_t \land \text{reset}_t \land (C_t > H^{(55)}_{t-1})\bigr\} \tag{2}
```

```math
\text{Exit}_t = \mathbf{1}\bigl\{\text{held}_t \land (C_t < L^{(20)}_{t-1})\bigr\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(P_{\text{fill},j} - 3.0\,\text{ATR}_{14,4\text{h}}\bigr) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`H^{(55)}_{t-1}, L^{(20)}_{t-1}`$ | Prior 55-bar highest high and prior 20-bar lowest low (excluding bar $`t`$) |
| $`\text{ATR}_{14,4\text{h}}`$ | 14-bar Wilder Average True Range frozen at entry fill (`3.0×` multiplier) |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. **In-Repo PDF:** Moskowitz, Ooi & Pedersen (2012) — *Time Series Momentum*
3. **In-Repo PDF:** Sullivan, Timmermann & White (1999) — *Data-Snooping, Technical Trading Rule Performance, and the Bootstrap*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§E.1)
5. **In-Repo Bot Doc:** Kronos Lab Review
6. **External Citation:** Donchian, R. D. (1960). High Finance in Copper. *Financial Analysts Journal*, 16(6), 133–142.
7. **External Citation:** Faith, C. (2007). *Way of the Turtle*. McGraw-Hill.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026heracles,
  author      = {{Black Candle Research}},
  title       = {Heracles: Breakout 55/20 V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-026},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/breakout-55-20-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-025 Bellerophon](./breakout-20-10-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-027 Antaeus →](./btc-range-reversion-v2.md)
