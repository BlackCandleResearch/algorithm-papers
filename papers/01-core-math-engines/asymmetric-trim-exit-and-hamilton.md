[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Atropos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/asymmetric-trim-exit-and-hamilton/)

# BCR-WP-001 · Atropos

**AsymmetricTrimExitPolicy + Hamilton Pro-Rata Ledger & Black Candle M100 Dust Sweep**

*Atropos — The Inflexible Cutter of Risk*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-001` |
| **Designation** | **Atropos** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | Intraday/1s tick or 1m low protective stops (0 ms market) + completed decision bar (4h or 1d) trims/trailing |
| **Universe** | Single-asset spot with arbitrary tick mantissa & base-unit precision (BTC/USD 10^8 sats, ETH/USD, Kraken & Hyperliquid minimums) |
| **Formal Equations** | 6 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Atropos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/asymmetric-trim-exit-and-hamilton/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`AsymmetricTrimExitPolicy` (Phase 1.5B) implements Black Candle's complete per-lot exit and capital-protection lifecycle with **zero satoshi drift** and **zero collateral stop-outs**:

1. **Isolated Immutable-Origin Lots (`LotRecord`):** Each buy fill creates an independent lot with its own vol-scaled initial stop (`3.25×` effective volatility unit clamped to `[2.5%, 14%]`). Top-up buys **never** ratchet earlier core lots (`C3` defect eliminated; saved `standardized notional` on `SMA100` 2019–24 replay).
2. **Exact Hamilton Largest-Remainder Pro-Rata Allocator (`allocate_hamilton_pro_rata_sats`):** Distributes integer satoshi partial sells across open lots so $`\sum_i a_i = Q`$ exactly, eliminating rounding drift.
3. **Split Profit-Lock Chandelier Trail:** Once a lot clears `+6.0 × vol_24h` above breakeven+fees, moves the hard stop to breakeven+fees (`+25 bps`) while tracking a monotonic `5.5×ATR` Chandelier trim (`50%` trim, keeping a `50%` uncapped runner).
4. **Defensive 50% Trend-Break Trim, BTC-Only Shock Trim & Stale Time-Decay Stop:** Evaluated in strict precedence (`protective_stop` > `ordinary_full_exit` > `stale_time_stop` > `chandelier_trim` > `defensive_trend_break_trim` > `btc_shock_trim` > optional `scale_out_tp`).
5. **Black Candle `M100` Dust-Residual Sweep (`resolve_m100_dust_safe_sell_sats`):** Automatically sweeps any post-sell residual below exchange `max(ordermin, costmin/(P(1-f)))` into a clean full liquidation, preventing stranded unexecutable dust.

## 2. Algorithm Specification

### Inputs

- `InstrumentSpec` (tick, lot quantum, `ordermin_units`, `costmin_usd` — `standardized notional` floor on Hyperliquid).
- Buy fills (`fill_ts`, `elig_stop_ts`, `entry_price_usd`, `net_sats_acquired`, `atr14_usd`, optional `downside_atr14_usd`, `har_rv_bar_pct`, `stop_width_mult`).
- Intraday probe (`bar_open_usd`, `bar_low_usd`) and completed bar updates (`bar_high_usd`, `bar_close_usd`, `current_atr14_usd`, fee rates, optional `defensive_trend_break_active`, `btc_downside_z_24h`, `btc_downside_Var_share`).

### Step-by-Step Rules

1. **Initial Vol-Scaled Stop:** Compute `vol_unit = max(ATR14, sqrt(2) * downside_ATR14, entry * har_rv_bar_pct)`, scale by `3.25 * max(1, stop_width_mult)`, clamp distance to `[2.5%, 14%]` of entry price, and tick-quantize downward (`ROUND_FLOOR`).
2. **Selective Intraday Protective Stop (`check_intraday_protective_stops`):** Trigger **only** lots with `bar_open_ts >= elig_stop_ts` and `probe_px <= lot.current_stop_usd`. If triggered subset is below exchange minimum while total open inventory is executable, escalate to `M100` full liquidation (R41 P1-22 fix).
3. **Post-Partial-Stop Anti-Whipsaw Cooldown (`D_LOT_05`):** After a partial stop-out, block refills for `partial_stop_cooldown_bars = 1` whole bar and require a rising close (`C_t > C_{t-1}`) or reclaim of `_last_partial_stop_price`.
4. **Completed-Bar Precedence (`on_completed_decision_bar`):** Update `bars_held`, `MFE`, `high_water_close`, and monotonic Chandelier floors; then emit at most one `ExitIntent` in strict priority order: `ORDINARY_SIGNAL_FULL_EXIT` → `STALE_TIME_DECAY_STOP` → `PROFIT_LOCK_TRAIL_STOP` (50% trim) → `TREND_BREAK_PARTIAL_TRIM` (cap to 50% equity) → `SHOCK_CRASH_PARTIAL_TRIM` (BTC/XBT only, 25% of profitable lots) → `SCALE_OUT_TP2 / TP1` (disabled on right-skewed breakouts).

### Invariants

- **Exact Satoshi Conservation:** `ExitIntent.__post_init__` raises `ValueError` if `sum(lot_allocations_sats.values) != total_sell_sats`.
- **Monotonic Stops:** `LotRecord.enforce_monotonic_stop` guarantees $`S_j(t) = \max(S_j(t-1), S_{\text{cand}})`$ — stops never widen downward.
- **Arbitrary-Mantissa Tick Parity:** `quantize_to_tick(p, tick) = round(p / tick) * tick` preserves exact `1000x` quote-scale invariance.

## 3. Mathematical Formulation

**Initial Vol-Scaled Stop & Monotonic Chandelier Floor:**

```math
u_j = \max\!\left(\text{ATR}_{14,t_0},\; \sqrt{2}\,\text{ATR}^{-}_{14,t_0},\; P_j \cdot \hat{\sigma}_{\text{HAR},t_0}\right) \tag{1}
```

```math
d_j = \operatorname{clip}\!\left(3.25 \cdot m_{\text{stop}} \cdot u_j,\;\; 0.025 P_j,\;\; 0.14 P_j\right), \qquad S_j(t_0) = \left\lfloor \frac{P_j - d_j}{\Delta_{\text{tick}}} \right\rfloor \Delta_{\text{tick}} \tag{2}
```

With 24h normalization factor $`\tau_{24} = \sqrt{\max(1, 86400 / \Delta t_{\text{bar}})}`$, breakeven floor $`B_j = P_j (1 + f_{\text{buy}} + f_{\text{sell}} + 0.0025)`$, and $`\text{ATR}_{24,t} = \max(\text{ATR}_{14,t_0}, \text{ATR}_{14,t})\tau_{24}`$:

```math
S^{\text{chand}}_j(t) = \max\!\left(S^{\text{chand}}_j(t-1),\; B_j,\; \text{HWC}_j(t) - 5.5\,\text{ATR}_{24,t}\right) \tag{3}
```

**Hamilton Largest-Remainder Pro-Rata Satoshi Allocation (`allocate_hamilton_pro_rata_sats`):** Given open lot satoshis $`\{n_i\}_{i=1}^m`$ ($`N = \sum_i n_i`$) and target sell satoshis $`0 \le Q \le N`$:

```math
q_i = \left\lfloor \frac{Q\,n_i}{N} \right\rfloor, \qquad r_i = (Q\,n_i) \bmod N, \qquad R = Q - \sum_{i=1}^m q_i \in \{0, \dots, m-1\} \tag{4}
```

```math
a_i = q_i + \mathbf{1}\!\left\{i \text{ is among top } R \text{ lots sorted by } (-r_i,\, \text{lot\_id}_i)\right\}, \qquad \sum_{i=1}^{m} a_i = Q \tag{5}
```

**Black Candle `M100` Minimum Executable Quantity & Dust Sweep:**

```math
s_{\min}(P, f_{\text{sell}}) = \max\!\left(s_{\text{ordermin}},\; \left\lceil \frac{C_{\text{costmin}} \cdot U_{\text{base}}}{P\,(1 - f_{\text{sell}})} \right\rceil\right) \tag{6}
```

If $`0 \lt N - Q \lt s_{\min}`$ and `sweep_submin_residual = True`, escalate $`Q \leftarrow N`$ (`swept_dust = N - Q`).

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`u_j, S_j(t)`$ | Lot $`j`$'s effective volatility unit and monotonic stop price |
| $`n_i, Q, a_i`$ | Open lot satoshis, total sell satoshis, allocated lot deduction |
| $`s_{\min}`$ | Minimum exchange-executable base units clearing `ordermin` & `costmin` |
| $`\Delta_{\text{tick}}`$ | Instrument price tick size (`0.1` USD for Kraken BTC/USD) |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Core Engine (mandatory exit engine for all 5 Phase 2 presets; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005). *Drawdown Measure in Portfolio Optimization*
2. Acerbi, C., & Tasche, D. (2002). *On the Coherence of Expected Shortfall*
3. Balinski, M. L., & Young, H. P. (2001). *Fair Representation: Meeting the Ideal of One Man, One Vote* (2nd ed., Hamilton / Largest-Remainder apportionment). Brookings Institution Press.
4. Le Beau, C. (1999). *Chandelier Exit*. Technical Analysis of Stocks & Commodities.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026atropos,
  author      = {{Black Candle Research}},
  title       = {Atropos: AsymmetricTrimExitPolicy + Hamilton Pro-Rata Ledger \& Black Candle M100 Dust Sweep},
  institution = {Black Candle Research},
  number      = {BCR-WP-001},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/asymmetric-trim-exit-and-hamilton/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-002 Charon →](./bellman-carry-controller.md)
