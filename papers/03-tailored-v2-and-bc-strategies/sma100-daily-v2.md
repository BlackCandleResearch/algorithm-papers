[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hector.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/sma100-daily-v2/)

# BCR-WP-038 · Hector

**SMA100 V2**

*Hector — The Hundred-Day Defensive Bulwark*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-038` |
| **Designation** | **Hector** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 1d (86400s bar, 14400s release delay, 60s stop resolution, minimum_bars = 100) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hector.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/sma100-daily-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

SMA100 V2 is a daily BTC/USD macro trend-overlay strategy with `±2%` hysteresis bands around the 100-day simple moving average. Across 2019–2024 walk-forward validation, a two-stage defensive exit (50% partial trim below `0.98×SMA100`, 0% deep-bear exit below `0.90×SMA100` with falling SMA100) outperformed binary 100% exit by `standardized notional` (`standardized notional` vs `standardized notional`) and beat passive BTC buy-and-hold (`standardized notional`) with significantly lower drawdown (`62.41%` vs `76.67%`; `51.95%` with `P_lot` + `D_LOT_05`). It explicitly bans R39's tight `2×ATR14_1d` stop, `C3` shared-account stop ratcheting (`standardized notional`), and `drawdown_pressure` (`P_t`).

## 2. Algorithm Specification

- **Entry Rule:** Target full exposure $`w^* = 1.00`$ when $`C_t \gt 1.02 \cdot \text{SMA}_{100,t}`$ (subject to `±5%` minimum no-trade deadband, `C2c` recovery above `1.02×SMA100`, and the `D_LOT_05` `T+1` rising-close refill guard after any partial stop-out). Routed maker-first.
- **Ordinary Exit Rule (`sma100_50pct_defensive_trim_0p98_and_0pct_deep_bear_0p90`):** Two-stage ordinary SELL (`sma100_50pct_defensive_trim_0p98_and_0pct_deep_bear_0p90`): (1) **Stage-1 `50%` Partial Defensive Trim** ($`w^* = 0.50`$) when $`C_t \lt 0.98 \cdot \text{SMA}_{100,t}`$; (2) **Stage-2 `0%` Deep-Bear Full Exit** ($`w^* = 0.00`$, `M100` dust sweep) when $`C_t \lt 0.90 \cdot \text{SMA}_{100,t}`$ AND $`\text{SMA}_{100,t} \lt \text{SMA}_{100,t-5}`$.
- **Protective Stop (`immutable_per_lot_p_lot_3atr14_1d_or_12pct_floor_1m_and_bid`):** Independent immutable per-lot protective stop (`P_lot`) $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.0\cdot\text{ATR}_{14,1\text{d}},\; 0.88\,P_{\text{fill},j})\bigr)`$ on `1m` lows and fresh live bid (`0ms` market), never ratcheting older core lots (`forbid_c3_shared_stop_ratchet = True`), paired with `D_LOT_05` `T+1` rising-close refill guard.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_above_1p02_sma100_plus_d_lot_05_t_plus_1_rising_close_refill` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `c3_shared_stop_ratchet`, `2atr_1d_trailing_ratchet`, `2atr_1d_tight_binary_stop`, `binary_100pct_dump_at_0p98_sma100`, `drawdown_pressure_exit`

## 3. Mathematical Formulation

Let $`\text{SMA}_{100,t} = \frac{1}{100}\sum_{j=0}^{99} C_{t-j}`$ and $`x_t = C_t / \text{SMA}_{100,t}`$ on completed daily closes (`Timing Contract v2.3`).

**Two-Stage Hysteresis Target Weight $`w^*_t`$:**

```math
w^*_t = \begin{cases} 0.00 & \text{if } x_t < 0.90 \land \text{SMA}_{100,t} < \text{SMA}_{100,t-5} \quad (\text{Stage-2 Deep-Bear Exit}) \\ 0.50 & \text{else if } x_t < 0.98 \quad (\text{Stage-1 Defensive Trim}) \\ 1.00 & \text{else if } x_t > 1.02 \quad (\text{Bull Restore / Entry}) \\ w_{t-1} & \text{otherwise (hysteresis band } [0.98, 1.02]\text{)} \end{cases} \tag{1}
```

**No-Trade Deadband, Per-Lot Stop (`P_lot`) & `D_LOT_05` Refill Guard:**

```math
\text{Trade only if } |w^*_t - u_t| \ge 0.05 \text{ (or } w^*_t \in \{0, 1\}\text{)} \tag{2}
```

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.0\,\text{ATR}_{14,1\text{d}},\; 0.88\,P_{\text{fill},j})\bigr) \tag{3}
```

```math
\text{RefillPermitted}_t = \mathbf{1}\{\text{no partial stop on } t\} \land \mathbf{1}\{C_t > C_{t-1}\} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`x_t`$ | Price-to-SMA100 ratio $`C_t / \text{SMA}_{100,t}`$ |
| $`w^*_t, u_t`$ | Target BTC portfolio fraction and current held BTC fraction |
| $`P_{\text{stop},j}`$ | Lot-specific immutable protective stop (never ratcheted across lots) |
| $`\text{RefillPermitted}_t`$ | `D_LOT_05` `T+1` rising-close guard preventing same-day post-partial-stop double-stops |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Moskowitz, Ooi & Pedersen (2012) — *Time Series Momentum*
2. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
3. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?*
4. **In-Repo PDF:** Daniel & Moskowitz (2016) — *Momentum Crashes*
5. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§C.2)
6. **In-Repo Bot Doc:** Target Replay #644
7. **External Citation:** Faber, M. T. (2007). A quantitative approach to tactical asset allocation. *The Journal of Wealth Management*, 9(4), 69–79. DOI: `10.3905/jwm.2007.674809`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hector,
  author      = {{Black Candle Research}},
  title       = {Hector: SMA100 V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-038},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/sma100-daily-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-037 Oceanus](./obv-4h-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-039 Orpheus →](./tan-5m-v2.md)
