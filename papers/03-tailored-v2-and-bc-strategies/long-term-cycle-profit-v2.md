[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Demeter.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/long-term-cycle-profit-v2/)

# BCR-WP-035 · Demeter

**Long-Term Cycle Profit-Take V2**

*Demeter — The Seasonal Harvester of Macro Cycles*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-035` |
| **Designation** | **Demeter** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 1d (86400s bar, 60s release delay, 60s stop resolution, minimum_bars = 205) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Demeter.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/long-term-cycle-profit-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Long-Term Cycle Profit-Take V2 is a new active daily BTC/USD macro bull-cycle strategy with staged parabolic profit-taking, cycle-top rollover harvesting, and macro-bear breakdown exits. It has **no V1 counterpart** — it runs *alongside* (never replacing) the passive zero-exit `control_costed_buy_and_hold_v1` / `hold` benchmark on both Primary (`decision_history = 230`) and the 4-venue comparison roster (`V2_COMPARISON_RULES`). It requires 205 contiguous completed daily bars for warmup and enforces an ultra-wide `3.5×ATR14_1d` catastrophe floor clamped to `15%–20%`.

## 2. Algorithm Specification

- **Entry Rule:** Flat only (`target_weight = 1.0`, `cycle_v2_macro_bull_cycle_entry`), requiring `>= 205` contiguous daily bars and all five conditions: (1) $`C_t \gt \text{EMA}_{200,t}`$, (2) $`\text{SMA}_{50,t} \gt \text{EMA}_{200,t}`$, (3) rising $`\text{EMA}_{200,t} \ge \text{EMA}_{200,t-5}`$, (4) anti-chase ceiling $`C_t / \text{EMA}_{200,t} \lt 1.65`$, and (5) `C2c` post-sale reset (`open_ts >= sold_epoch` and a post-sale reset bar with bull condition off or $`C \le \text{SMA}_{50}`$).
- **Ordinary Exit Rule (`cycle_parabolic_blowoff_50pct_profit_trim_plus_cycle_top_harvest_rollover_and_macro_bear_ema200_exit`):** Evaluated in strict precedence order whenever held (never blocked by entry filters): (1) **Macro-bear `0%` exit** (`(C < 0.94×EMA200 and SMA50 < EMA200) or C < 0.90×EMA200`); (2) **Cycle-top profit harvest `0%` exit** (`C > entry*(1 + kappa_rt + 0.05)` AND `cycle_peak_close >= 1.35×EMA200` AND `C < SMA50` AND `C < 0.85×cycle_peak_close`); (3) **One-time `50%` parabolic blow-off trim** (`cur_w > 0.65`, not yet trimmed, `C > entry*(1 + kappa_rt + 0.15)` AND `(C/EMA200 >= 1.85 or C >= 2.0×SMA200)`).
- **Protective Stop (`ultra_wide_3p5_atr14_1d_clamped_15pct_to_20pct_catastrophe_floor_1m_and_bid`):** Immutable per-lot ultra-wide catastrophe floor (`stop_mode = ultra_wide_catastrophe`): $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(0.80\,P_{\text{fill},j},\; \min(P_{\text{fill},j} - 3.5\,\text{ATR}_{14,1\text{d}},\; 0.85\,P_{\text{fill},j}))\bigr)`$ (`15%–20%` stop distance), checked on `1m` lows and live bid. Tight `2×ATR`, `5%`, `10%`, trailing stops, and `C3` shared ratchets are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_post_sale_macro_pullback_or_fresh_bull_reclaim_no_same_bar_reentry` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `2atr_1d_tight_stop`, `2atr_1d_trailing_ratchet`, `5pct_fixed_stop`, `10pct_tight_cap`, `universal_blanket_exit`, `c3_shared_stop_ratchet`, `same_bar_exit_and_rebuy_rollover`

## 3. Mathematical Formulation

On completed daily bars ($`N \ge 205`$), let $`E_t = \text{EMA}_{200}(C)_t`$, $`S_{50,t} = \text{SMA}_{50}(C)_t`$, $`S_{200,t} = \text{SMA}_{200}(C)_t`$, and $`C^{\max}_t = \max_{\tau \in [t_{\text{entry}}, t]} C_\tau`$.

**Macro Bull Entry (`target_weight = 1.0`):**

```math
\text{Enter}_t = \mathbf{1}\!\left\{\text{flat}_t \land \text{reset}_t \land 1 < \frac{C_t}{E_t} < 1.65 \land S_{50,t} > E_t \land E_t \ge E_{t-5}\right\} \tag{1}
```

**Three-Tier Precedence Exits (while held):**

1. **Macro-Bear Full Exit ($`w^* = 0`$):**

```math
\bigl(C_t < 0.94\,E_t \land S_{50,t} < E_t\bigr) \;\lor\; \bigl(C_t < 0.90\,E_t\bigr) \tag{2}
```

1. **Cycle-Top Profit Harvest ($`w^* = 0`$):**

```math
C_t > P_{\text{entry}}(1 + \kappa_{\text{rt}} + 0.05) \;\land\; C^{\max}_t \ge 1.35\,E_t \;\land\; C_t < S_{50,t} \;\land\; C_t < 0.85\,C^{\max}_t \tag{3}
```

1. **One-Time Parabolic Blow-Off Trim ($`w^* = 0.50`$):**

```math
u_t > 0.65 \land \neg\text{trimmed} \land C_t > P_{\text{entry}}(1 + \kappa_{\text{rt}} + 0.15) \land \left(\frac{C_t}{E_t} \ge 1.85 \;\lor\; C_t \ge 2.0\,S_{200,t}\right) \tag{4}
```

**Ultra-Wide Per-Lot Catastrophe Stop (`15%–20%`):**

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\!\Bigl(\max\bigl(0.80\,P_{\text{fill},j},\; \min(P_{\text{fill},j} - 3.5\,\text{ATR}_{14,1\text{d}},\; 0.85\,P_{\text{fill},j})\bigr)\Bigr) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`E_t, S_{50,t}, S_{200,t}`$ | 200-day EMA, 50-day SMA, and 200-day SMA of completed daily closes |
| $`C^{\max}_t`$ | Running maximum daily close tracked since position entry (`cycle_peak_close`) |
| $`\kappa_{\text{rt}}`$ | Effective round-trip transaction cost fraction |
| $`P_{\text{stop},j}`$ | Immutable per-lot `3.5×ATR14_1d` stop clamped strictly inside `[15%, 20%]` below fill |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. **In-Repo PDF:** Daniel & Moskowitz (2016) — *Momentum Crashes*
3. **In-Repo PDF:** Liu, Tsyvinski & Wu (2022) — *Common Risk Factors in Cryptocurrency*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§C.5)
5. **In-Repo Bot Doc:** Kronos Lab Review
6. **External Citation:** Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012). Time series momentum. *Journal of Financial Economics*, 104(2), 228–250.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026demeter,
  author      = {{Black Candle Research}},
  title       = {Demeter: Long-Term Cycle Profit-Take V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-035},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/long-term-cycle-profit-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-034 Aeolus](./lazybear-sqzmom-3-2-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-036 Metis →](./net-pnl-daily-v2.md)
