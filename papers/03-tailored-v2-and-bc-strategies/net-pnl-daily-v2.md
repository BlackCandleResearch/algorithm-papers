[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Metis.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/net-pnl-daily-v2/)

# BCR-WP-036 · Metis

**Net PnL V2**

*Metis — The Five-Feature Sigmoid Strategist*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-036` |
| **Designation** | **Metis** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 1d (86400s bar, 14400s release delay, 60s stop resolution, minimum_bars = 100) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 6 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Metis.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/net-pnl-daily-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Net PnL V2 upgrades the frozen 5-feature daily sigmoid allocator (`daily_research_model.json`). Because V1's intercept (`+3.206568`) dominates its five bounded feature weights (`sum |c_i| = 0.1681`), V1 was mathematically trapped inside `[86.6941%, 93.4581%]` (unable to exit to cash) and churned `545` micro-rebalances in `2023–24`. Net PnL V2 wraps the raw sigmoid weight in the `±5%` / Bellman cube-root deadband (cutting `545 -> 2` trades, `+17.86 pp` to `+401.55%`), adds two-stage defensive exits (`50%` trim `< 0.98×SMA100`; `0%` bear-score exit `< 0.92×SMA100` AND lagged momentum z-score $`z_{t-1} \lt -1.0`$), and enforces `P_lot` per-lot `3.5×ATR14_1d`/`15%` stops + `D_LOT_05` `T+1` refill guard.

## 2. Algorithm Specification

- **Entry Rule:** Raw fractional allocation $`w_{\text{raw},t} = \sigma(3\tanh((3.206568 + \beta^\top \tilde{x}_{t-1})/3))`$ computed strictly on the 21-bar lagged window `closes[-22:-1]` (excluding the decision bar's own return), gated by the `±5%` / Bellman cube-root deadband and `D_LOT_05` `T+1` rising-close refill guard.
- **Ordinary Exit Rule (`bellman_5pct_deadband_plus_50pct_sma100_0p98_trim_and_0pct_bear_score_exit_m100`):** Two-stage ordinary SELL (`bellman_5pct_deadband_plus_50pct_sma100_0p98_trim_and_0pct_bear_score_exit_m100`): (1) **Stage-1 `50%` Trim** ($`w_{\text{eff}}^* = 0.50\,w_{\text{raw},t} \in [43.35\%, 46.73\%]`$) when $`C_t \lt 0.98\cdot\text{SMA}_{100,t}`$; (2) **Stage-2 `0%` Bear-Score Exit** ($`w_{\text{eff}}^* = 0.00`$, `M100` dust sweep) when $`C_t \lt 0.92\cdot\text{SMA}_{100,t}`$ AND lagged momentum z-score $`z_{t-1} \lt -1.0`$.
- **Protective Stop (`immutable_per_lot_p_lot_3p5_atr14_1d_or_15pct_floor_1m_and_bid`):** Independent immutable per-lot protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.5\cdot\text{ATR}_{14,1\text{d}},\; 0.85\,P_{\text{fill},j})\bigr)`$ (`15%` floor) on `1m` lows and fresh live bid. `2×ATR14_1d` trailing ratchets and `C3` shared ratchets are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `d_lot_05_t_plus_1_rising_close_refill_guard_and_sma100_1p02_recovery` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `zero_deadband_daily_micro_rebalance`, `2atr_1d_trailing_ratchet`, `c3_shared_stop_ratchet`, `drawdown_pressure_exit`

## 3. Mathematical Formulation

From the lagged 21-close window $`C_{t-21}, \dots, C_{t-1}`$ (20 daily log returns $`r_{t-20}, \dots, r_{t-1}`$), compute the 5 raw features:

```math
x_{t-1} = \Bigl(r_{t-1},\; \sum_{j=1}^{5} r_{t-j},\; \sum_{j=1}^{20} r_{t-j},\; \operatorname{sd}(r_{t-5:t-1}),\; \operatorname{sd}(r_{t-20:t-1})\Bigr) \tag{1}
```

Standardize each component using frozen training means $`\mu_k`$ and standard deviations $`s_k`$, clipped to $`[-6, 6]`$:

```math
\tilde{x}_{k,t-1} = \operatorname{clip}\!\left(\frac{x_{k,t-1} - \mu_k}{s_k},\; -6,\; 6\right) \tag{2}
```

**Raw Sigmoid Target Weight & Lagged Momentum Bear Score $`z_{t-1}`$:**

```math
w_{\text{raw},t} = \frac{1}{1 + \exp\!\left(-3 \tanh\!\left(\frac{3.20656838 + \sum_{k=1}^{5} \beta_k \tilde{x}_{k,t-1}}{3}\right)\right)} \tag{3}
```

```math
z_{t-1} = \frac{\beta_2 \tilde{x}_{2,t-1} + \beta_3 \tilde{x}_{3,t-1}}{\sqrt{\beta_2^2 + \beta_3^2}}, \qquad (\beta_2 = 0.03160643,\; \beta_3 = 0.06010703) \tag{4}
```

**Two-Stage Defensive Weight & Per-Lot Stop:**

```math
w^*_t = \begin{cases} 0.00 & \text{if } C_t < 0.92\,\text{SMA}_{100,t} \land z_{t-1} < -1.0 \\ 0.50\,w_{\text{raw},t} & \text{else if } C_t < 0.98\,\text{SMA}_{100,t} \\ w_{\text{raw},t} & \text{else if } C_t > 1.02\,\text{SMA}_{100,t} \text{ (or not trimmed)} \end{cases} \tag{5}
```

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.5\,\text{ATR}_{14,1\text{d}},\; 0.85\,P_{\text{fill},j})\bigr) \tag{6}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\tilde{x}_{k,t-1}`$ | Standardized, `±6`-clipped lagged daily return/volatility features (`1d, 5d, 20d` returns; `5d, 20d` sample SDs) |
| $`\beta_1, \dots, \beta_5`$ | Frozen daily paper linear coefficients (`[-0.007554, 0.031606, 0.060107, -0.010875, 0.057926]`) with intercept `+3.20656838` |
| $`z_{t-1}`$ | Unit-variance lagged 5d/20d momentum z-score without the `+3.2066` sigmoid intercept (never uses decision bar's return) |
| $`P_{\text{stop},j}`$ | Immutable per-lot `3.5×ATR14_1d` / `15%` protective stop |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Technical & Quantitative Crypto Rules (`b04`)
2. **In-Repo PDF:** Liu, Tsyvinski & Wu (2022) — *Common Risk Factors in Cryptocurrency*
3. **In-Repo PDF:** Moreira & Muir (2017) — *Volatility-Managed Portfolios*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§C.3–C.4)
5. **In-Repo Bot Doc:** Target Replay #644
6. **External Citation:** Shreve, S. E., & Soner, H. M. (1994). Optimal investment and consumption with transaction costs. *Annals of Applied Probability*, 4(3), 609–692.
7. **External Citation:** Frozen daily research model `paper/daily_research_model.json` (2,921 fit rows, SHA-256 `02ee9748...`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026metis,
  author      = {{Black Candle Research}},
  title       = {Metis: Net PnL V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-036},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/net-pnl-daily-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-035 Demeter](./long-term-cycle-profit-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-037 Oceanus →](./obv-4h-v2.md)
