[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Perseus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/hudson-15m-v2/)

# BCR-WP-033 · Perseus

**Hudson V2**

*Perseus — The Five-Close Breakout Striker*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-033` |
| **Designation** | **Perseus** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 15m (900s bar, 60s release delay, 60s stop resolution, minimum_bars = 205) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Perseus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/hudson-15m-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Hudson V2 is a 15-minute BTC/USD support/resistance channel breakout rule adapted from Hudson & Urquhart (2021). It repairs two major V1/R39 defects: (1) V1 had no intraday protective stop and latched indefinitely across data gaps, while (2) R39's 4-trigger `hudson_644` stack (`2×ATR14_15m` stop + 1-bar `anchor_lost` + `672`-bar `max_hold`) collapsed `2023–24` return from `+270.70%` to `+4.05%` (`standardized notional`/entry, `p = 0.0040`). Hudson V2 pairs the native 5-close 200-bar buffered mirror exit with a wide fixed `5.0%` catastrophe stop (`native_stop5`), `200`-bar post-gap recovery, `HarTiltM3Sizer` position sizing, and `MicrostructureExecutionRouter` maker-first execution.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` post-sale reset is satisfied), enter long (`w_t` from `HarTiltM3Sizer`) when 5 consecutive completed 15m closes finish strictly above the frozen upper resistance anchor $`U = 1.01 \cdot \max_{j=1}^{200} C_{t_0-j}`$ anchored at the first breach bar $`t_0`$. Across any data gap, require 200 contiguous completed bars for state recovery (`gap_recovery_bars = 200`). `Daily EMA200` lagging filter is explicitly forbidden (`forbid_daily_ema200_lag = True`).
- **Ordinary Exit Rule (`hudson_5close_200low_mirror_break`):** 100% ordinary exit (`hudson_5close_200low_mirror_break`) when 5 consecutive completed 15m closes finish strictly below the frozen lower support anchor $`D = 0.99 \cdot \min_{j=1}^{200} C_{t_1-j}`$. `enable_anchor_lost = False`, `enable_max_hold_672 = False`, and trailing stops are explicitly disabled.
- **Protective Stop (`fixed_5pct_catastrophe_stop_1m_and_bid`):** Immutable per-lot fixed catastrophe stop $`P_{\text{stop}} = \lfloor 0.95 \cdot P_{\text{fill}} \rfloor_{\text{tick}}`$ (`5.0%` below entry fill, `stop_mode = fixed_pct`), monitored continuously on completed `1m` lows and fresh live bid, executed at `0ms` unconditional market.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_5close_fresh_breakout_reset_plus_200bar_gap_recovery` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `hudson_644_4trigger`, `anchor_lost_1bar`, `max_hold_672_7d`, `2atr_15m_stop`, `2atr_15m_trail`

## 3. Mathematical Formulation

Let $`C_t`$ denote the completed `15m` close at bar $`t`$, with lookback $`N = 200`$, buffer $`\beta = 0.01`$ (`100 bps`), and confirmation count $`K = 5`$.

**Buffered Rolling Channel Bounds (prior 200 completed closes):**

```math
U_t = (1 + \beta) \max_{j=1,\dots,N} C_{t-j} = 1.01 \max_{j=1}^{200} C_{t-j}, \qquad D_t = (1 - \beta) \min_{j=1,\dots,N} C_{t-j} = 0.99 \min_{j=1}^{200} C_{t-j} \tag{1}
```

**Frozen-Anchor 5-Bar Breach Confirmation State Machine:** On the first bar $`t_0`$ where $`C_{t_0} \gt U_{t_0}`$, freeze $`U^* = U_{t_0}`$ and set $`c^{\uparrow}_{t_0} = 1`$. For subsequent bars while $`0 \lt c^{\uparrow}_{t-1} \lt 5`$:

```math
c^{\uparrow}_t = \begin{cases} c^{\uparrow}_{t-1} + 1 & \text{if } C_t > U^* \\ 1 \text{ (re-anchor } U^* \leftarrow U_t\text{)} & \text{if } C_t \le U^* \text{ and } C_t > U_t \\ 0 & \text{otherwise} \end{cases} \tag{2}
```

Symmetrically define $`c^{\downarrow}_t`$ against frozen lower anchor $`D^*`$ for $`C_t \lt D^*`$.

**Entry, Ordinary Exit & Protective Stop:**

```math
\text{Enter}_t = \mathbf{1}\{\text{flat}_t \land \text{reset\_observed}_t \land c^{\uparrow}_t = 5 \land c^{\downarrow}_t \neq 5\} \tag{3}
```

```math
\text{Exit}_t = \mathbf{1}\{\text{held}_t \land c^{\downarrow}_t = 5 \land c^{\uparrow}_t \neq 5\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(0.95 \cdot P_{\text{fill},j}\bigr) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`C_t`$ | Completed `15m` bar close price at index $`t`$ |
| $`U_t, D_t`$ | Upper ($`+1\%`$) and lower ($`-1\%`$) buffered 200-bar channel bounds |
| $`U^*, D^*`$ | Frozen confirmation anchor levels locked on the first breach bar ($`c=1`$) |
| $`c^{\uparrow}_t, c^{\downarrow}_t`$ | Consecutive confirmation counts (trigger at $`K=5`$) |
| $`P_{\text{fill},j}, P_{\text{stop},j}`$ | Lot $`j`$ executed fill price and immutable `5.0%` catastrophe stop price |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hudson & Urquhart (2021) — *Technical Trading and Cryptocurrencies* (origin of the buffered 200-bar 5-close breakout rule)
2. **In-Repo PDF:** Osler (2000) — *Support for Resistance: Technical Analysis and Intraday Exchange Rates*
3. **In-Repo PDF:** Osler (2005) — *Stop-Loss Orders and Price Cascades in Currency Markets*
4. **In-Repo PDF:** Fang et al. (2022) — *Cryptocurrency Trading: A Comprehensive Survey*
5. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§B.1)
6. **In-Repo Bot Doc:** Hudson #644 Replay Analysis
7. **External Citation:** Hudson, R., & Urquhart, A. (2021). Technical trading and cryptocurrencies. *Annals of Operations Research*, 297, 191–220. DOI: `10.1007/s10479-019-03357-1`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026perseus,
  author      = {{Black Candle Research}},
  title       = {Perseus: Hudson V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-033},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/hudson-15m-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-032 Nestor](./fixed-allocation-daily-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-034 Aeolus →](./lazybear-sqzmom-3-2-v2.md)
