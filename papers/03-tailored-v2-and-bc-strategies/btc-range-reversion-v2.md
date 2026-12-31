[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Antaeus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/btc-range-reversion-v2/)

# BCR-WP-027 · Antaeus

**BTC Range Reversion V2**

*Antaeus — The Ground-Rebounding BTC Range Engine*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-027` |
| **Designation** | **Antaeus** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 0s release delay, 60s stop resolution, minimum_bars = 57) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Antaeus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/btc-range-reversion-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

BTC Range Reversion V2 is a 4-hour BTC/USD sideways-channel mean-reversion strategy (`ADX14 <= 25`, 55-bar close channel, `36`-bar expiry). It fixes four critical V1 defects in `strategies/`: (1) `if not admitted: continue` suppressed profit exits whenever the bounce pushed `ADX14 > 25`; (2) `invalidated` never set `leave = True`; (3) `36`-bar expiry anchored to raw signal instead of fill; and (4) `daily_filter = False` left entries unshielded in macro bears. Adding the mandatory causal `Daily Close > EMA200_1d` BUY gate delivered a `+28.24 pp` net lift and cut MaxDD from `-50.89%` to `-22.05%` (`-69%` trades).

## 2. Algorithm Specification

- **Entry Rule:** While flat (after `C2c` fresh channel reclaim reset and `6`-bar post-stop cooldown), enter long when all four conditions hold: (1) `ADX14 <= 25.0`, (2) mandatory causal `Daily Close > EMA200_1d`, (3) two-bar bottom-15% channel reclaim $`C_{t-1} \le L_{55} + 0.15(H_{55} - L_{55})`$ and $`C_t \gt \max(L_{55}, C_{t-1})`$, and (4) Bellman fee-sufficiency $`\mu_{55} - C_t \gt 1.5\,\kappa_{\text{rt}}\,C_t`$.
- **Ordinary Exit Rule (`adx_ungated_prev55_mean_recovery_or_close_invalidation_2atr_or_post_fill_36bar_expiry`):** 100% ordinary exit (`adx_ungated_prev55_mean_recovery_or_close_invalidation_2atr_or_post_fill_36bar_expiry`, **never gated by ADX**): first of (1) $`C_t \ge \mu_{55}`$ (`mean(prev 55 closes)`), (2) close invalidation $`C_t \lt L_{55} - 2.0\,\text{ATR}_{14,4\text{h}}`$, or (3) `36` completed post-fill `4h` bars (`6` days).
- **Protective Stop (`entry_frozen_2p0_atr14_4h_stop_1m_and_bid`):** Entry-frozen protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}})`$ (`stop_mode = atr_entry_frozen`) on `1m` lows and live bid + `6`-bar (`24h`) post-stop cooldown + `M100` dust sweep.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_fresh_channel_reclaim_plus_6bar_post_stop_cooldown` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `v1_adx_gated_mean_recovery_suppression`, `signal_anchored_expiry_timer`, `unfiltered_bear_market_range_buying`, `5pct_fixed_stop_in_low_vol_range`

## 3. Mathematical Formulation

Over the prior $`N = 55`$ completed `4h` closes preceding the decision bar ($`C_{t-55}, \dots, C_{t-1}`$):

```math
L_{55,t} = \min_{j=1}^{55} C_{t-j}, \qquad H_{55,t} = \max_{j=1}^{55} C_{t-j}, \qquad \mu_{55,t} = \frac{1}{55}\sum_{j=1}^{55} C_{t-j} \tag{1}
```

**Entry Condition (Sideways ADX + Daily EMA200 + Reclaim + Fee Sufficiency):**

```math
\text{Reclaim}_t = \mathbf{1}\bigl\{C_{t-1} \le L_{55,t} + 0.15(H_{55,t} - L_{55,t}) \;\land\; C_t > \max(L_{55,t}, C_{t-1})\bigr\} \tag{2}
```

```math
\text{Enter}_t = \mathbf{1}\Bigl\{\text{flat}_t \land \text{reset}_t \land (\text{cd}_t \ge 6) \land (\text{ADX}_{14,t} \le 25) \land (C^{\text{1d}}_{\tau(t)} > \text{EMA}_{200}^{\text{1d}}) \land \text{Reclaim}_t \land (\mu_{55,t} - C_t > 1.5\kappa_{\text{rt}} C_t)\Bigr\} \tag{3}
```

**ADX-Ungated Ordinary Exit & Entry-Frozen Stop:**

```math
\text{Exit}_t = \mathbf{1}\Bigl\{\text{held}_t \land \bigl(C_t \ge \mu_{55,t} \;\lor\; C_t < L_{55,t} - 2.0\,\text{ATR}_{14,4\text{h}} \;\lor\; h_t \ge 36\bigr)\Bigr\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}}) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`L_{55,t}, H_{55,t}, \mu_{55,t}`$ | Min, max, and arithmetic mean of the 55 prior completed `4h` closes |
| $`\text{ADX}_{14,t}`$ | Causal 14-bar Wilder Average Directional Index (entry ceiling `25.0`; never gates exits) |
| $`C^{\text{1d}}_{\tau(t)} \gt \text{EMA}_{200}^{\text{1d}}`$ | Mandatory causal daily trend permission gate |
| $`\text{cd}_t, h_t`$ | Post-stop cooldown bars (`6`) and post-fill holding bars (expiry `36`) |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Wood, Roberts & Zohren (2021) — *Slow Momentum with Fast Reversion*
2. **In-Repo PDF:** Osler (2000) — *Support for Resistance*
3. **In-Repo PDF:** A Reality Check on Trading Rule Performance in the Cryptocurrency Market (`b05`)
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§D.4)
5. **In-Repo Bot Doc:** Recipe Study #644
6. **External Citation:** Wilder, J. W. (1978). *New Concepts in Technical Trading Systems*. Trend Research (original ADX14 & ATR14 definitions).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026antaeus,
  author      = {{Black Candle Research}},
  title       = {Antaeus: BTC Range Reversion V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-027},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/btc-range-reversion-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-026 Heracles](./breakout-55-20-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-028 Odysseus →](./corbet-fma-10-50-v2.md)
