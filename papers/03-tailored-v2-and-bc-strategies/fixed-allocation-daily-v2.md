[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Nestor.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/fixed-allocation-daily-v2/)

# BCR-WP-032 · Nestor

**Fixed Allocation V2**

*Nestor — The Steadfast Constant-Weight Anchor*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-032` |
| **Designation** | **Nestor** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 1d (86400s bar, 14400s release delay, 60s stop resolution, minimum_bars = 100) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Nestor.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/fixed-allocation-daily-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Fixed Allocation V2 upgrades the frozen daily `91.42%` constant-weight control (`w* = 0.91419527`). V1 could never emit a `0%` ordinary exit and churned `518` micro-rebalances in `2023–24`, while R39's `v2.0/v2.1` daily `2×ATR14_1d` trailing ratchet collapsed return from `+384.39%` to `-9.93%` (`35` stop-outs). Fixed Allocation V2 gates rebalancing behind a `±5.0%` / Bellman cube-root no-trade deadband (slashing `518 -> 2` trades and lifting `2023–24` return by `+17.81 pp` to `+402.43%`), unblocks two-stage defensive exits (`50%` trim `< 0.98×SMA100`, `0%` deep-bear exit `< 0.88×SMA100 & p_stress > 0.85`), and applies independent per-lot `3.5×ATR14_1d`/`15%` stops (`P_lot`) + `D_LOT_05` `T+1` refill guard.

## 2. Algorithm Specification

- **Entry Rule:** Base target weight $`w_{\text{base}} = 0.9141952670761717`$ gated by the Bellman/minimum no-trade deadband $`\Delta w_{\text{band},t} = \max(0.05,\; \delta_{\text{Bellman},t})`$. Full-weight recovery after defensive trim requires $`C_t \gt 1.02\cdot\text{SMA}_{100,t}`$ plus the `D_LOT_05` `T+1` rising-close refill guard.
- **Ordinary Exit Rule (`bellman_5pct_deadband_plus_50pct_sma100_0p98_trim_and_0pct_deep_bear_0p88_p_stress_m100`):** Two-stage ordinary SELL (`bellman_5pct_deadband_plus_50pct_sma100_0p98_trim_and_0pct_deep_bear_0p88_p_stress_m100`): (1) **Stage-1 `50%` Trim** ($`w_{\text{eff}}^* = 0.50\,w_{\text{base}} \approx 0.4571`$) when $`C_t \lt 0.98\cdot\text{SMA}_{100,t}`$; (2) **Stage-2 `0%` Crash Exit** ($`w_{\text{eff}}^* = 0.00`$, `M100` dust sweep) when $`C_t \lt 0.88\cdot\text{SMA}_{100,t}`$ AND causal stress posterior $`p_{\text{stress},t} \gt 0.85`$.
- **Protective Stop (`immutable_per_lot_p_lot_3p5_atr14_1d_or_15pct_floor_1m_and_bid`):** Independent immutable per-lot Hamilton-ledger protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.5\cdot\text{ATR}_{14,1\text{d}},\; 0.85\,P_{\text{fill},j})\bigr)`$ (`15%` floor) on `1m` lows and fresh live bid. Profit-lock trails, BTC shock trims, and `C3` shared ratchets are explicitly disabled.
- **Post-Sale `C2c` Re-Entry Reset:** `d_lot_05_t_plus_1_rising_close_refill_guard_and_sma100_1p02_recovery` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `zero_deadband_daily_micro_rebalance`, `2atr_1d_trailing_ratchet`, `c3_shared_stop_ratchet`, `drawdown_pressure_exit`

## 3. Mathematical Formulation

With frozen base weight $`w_{\text{base}} = 0.9141952670761717`$ and causal stress posterior $`p_{\text{stress},t} \in [0,1]`$:

**Two-Stage Regime-Adjusted Target Weight:**

```math
w^*_t = \begin{cases} 0.00 & \text{if } C_t < 0.88\,\text{SMA}_{100,t} \land p_{\text{stress},t} > 0.85 \\ 0.50\,w_{\text{base}} \approx 0.4571 & \text{else if } C_t < 0.98\,\text{SMA}_{100,t} \\ w_{\text{base}} & \text{else if } C_t > 1.02\,\text{SMA}_{100,t} \text{ (or not trimmed)} \\ w_{\text{held\_tier}} & \text{otherwise} \end{cases} \tag{1}
```

**Bellman Cube-Root No-Trade Deadband & Per-Lot Stop:**

```math
\Delta w_{\text{band},t} = \max\!\left(0.05,\; \min\!\left(0.45,\; \left[\frac{3\kappa_{\text{rt}}\bigl(w^*_t(1-w^*_t)\sigma_t\bigr)^2}{4\gamma\sigma_t^2}\right]^{1/3}\right)\right) \tag{2}
```

```math
\text{Rebalance only if } |w^*_t - u_t| > \Delta w_{\text{band},t} \text{ or } w^*_t = 0 \tag{3}
```

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.5\,\text{ATR}_{14,1\text{d}},\; 0.85\,P_{\text{fill},j})\bigr) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`w_{\text{base}}`$ | Frozen daily paper training-mean weight (`0.9141952670761717`) |
| $`p_{\text{stress},t}`$ | Causal daily stress posterior from `_compute_causal_p_stress` (threshold `0.85`) |
| $`\Delta w_{\text{band},t}`$ | Minimum `5%` / Bellman cube-root no-trade wedge half-width |
| $`\kappa_{\text{rt}}, \gamma, \sigma_t`$ | Round-trip proportional cost, risk aversion, and causal annualized daily volatility |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Moreira & Muir (2017) — *Volatility-Managed Portfolios*
2. **In-Repo PDF:** Liu, Tsyvinski & Wu (2022) — *Common Risk Factors in Cryptocurrency*
3. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§C.3–C.4)
4. **In-Repo Bot Doc:** Target Replay #644
5. **External Citation:** Shreve, S. E., & Soner, H. M. (1994). Optimal investment and consumption with transaction costs. *Annals of Applied Probability*, 4(3), 609–692. DOI: `10.1214/aoap/1177004966`.
6. **External Citation:** Frozen model artifact `paper/daily_research_model.json` (SHA-256 `02ee9748...`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026nestor,
  author      = {{Black Candle Research}},
  title       = {Nestor: Fixed Allocation V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-032},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/fixed-allocation-daily-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-031 Echo](./eth-range-reversion-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-033 Perseus →](./hudson-15m-v2.md)
