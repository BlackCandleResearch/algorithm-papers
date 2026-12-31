[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Echo.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/eth-range-reversion-v2/)

# BCR-WP-031 · Echo

**ETH Range Reversion V2**

*Echo — The Rapid-Rebound ETH Range Mirror*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-031` |
| **Designation** | **Echo** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 0s release delay, 60s stop resolution, minimum_bars = 28) |
| **Universe** | ETH/USD spot (paper-only) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Echo.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/eth-range-reversion-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

ETH Range Reversion V2 is a 4-hour ETH/USD sideways-channel mean-reversion strategy (`ADX14 <= 20`, 20-bar close channel, `24`-bar expiry). It repairs the same three exit bugs as BTC Range Reversion V2 plus V1's coarse `60m` ETH stop interval and missing macro gate. Adding the mandatory causal `ETH Daily Close > EMA200_1d` BUY gate produced the **largest single Law I rescue in the archive**: `+48.49 pp` net lift, slashing MaxDD from `-85.69%` to `-37.12%` (`-70%` trades). It also enforces `1m`/live-bid stops and the `M100` `0.001 ETH` minimum-lot dust sweep.

## 2. Algorithm Specification

- **Entry Rule:** While flat (after `C2c` fresh channel reclaim reset and `6`-bar post-stop cooldown), enter long ETH/USD when: (1) `ADX14 <= 20.0`, (2) mandatory causal `ETH Daily Close > EMA200_1d`, (3) bottom-15% 20-bar channel reclaim $`C_{t-1} \le L_{20} + 0.15(H_{20} - L_{20})`$ and $`C_t \gt \max(L_{20}, C_{t-1})`$, and (4) Bellman fee-sufficiency $`\mu_{20} - C_t \gt 1.5\,\kappa_{\text{rt}}\,C_t`$.
- **Ordinary Exit Rule (`adx_ungated_prev20_mean_recovery_or_close_invalidation_2atr_or_post_fill_24bar_expiry`):** 100% ordinary exit (`adx_ungated_prev20_mean_recovery_or_close_invalidation_2atr_or_post_fill_24bar_expiry`, **never gated by ADX**): first of (1) $`C_t \ge \mu_{20}`$, (2) close invalidation $`C_t \lt L_{20} - 2.0\,\text{ATR}_{14,4\text{h}}`$, or (3) `24` completed post-fill `4h` bars (`4` days). Full `M100` dust sweep at `0.001 ETH`.
- **Protective Stop (`entry_frozen_2p0_atr14_4h_stop_1m_and_bid`):** Entry-frozen protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}})`$ (`stop_mode = atr_entry_frozen`) on `1m` lows and fresh live bid (replacing V1's coarse `60m` interval) + `6`-bar cooldown.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_fresh_channel_reclaim_plus_6bar_post_stop_cooldown` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `v1_adx_gated_mean_recovery_suppression`, `signal_anchored_expiry_timer`, `unfiltered_bear_market_range_buying`, `5pct_fixed_stop_in_low_vol_range`

## 3. Mathematical Formulation

Over the prior $`N = 20`$ completed `4h` ETH/USD closes ($`C_{t-20}, \dots, C_{t-1}`$):

```math
L_{20,t} = \min_{j=1}^{20} C_{t-j}, \qquad H_{20,t} = \max_{j=1}^{20} C_{t-j}, \qquad \mu_{20,t} = \frac{1}{20}\sum_{j=1}^{20} C_{t-j} \tag{1}
```

**Entry Condition (ADX <= 20 + ETH Daily EMA200 + Reclaim + Fee Gap):**

```math
\text{Enter}_t = \mathbf{1}\Bigl\{\text{flat}_t \land \text{reset}_t \land (\text{cd}_t \ge 6) \land (\text{ADX}_{14,t} \le 20) \land (C^{\text{1d,ETH}}_{\tau(t)} > \text{EMA}_{200}^{\text{1d,ETH}}) \land \text{Reclaim}_{20,t} \land (\mu_{20,t} - C_t > 1.5\kappa_{\text{rt}} C_t)\Bigr\} \tag{2}
```

**ADX-Ungated Ordinary Exit & Entry-Frozen Stop:**

```math
\text{Exit}_t = \mathbf{1}\Bigl\{\text{held}_t \land \bigl(C_t \ge \mu_{20,t} \;\lor\; C_t < L_{20,t} - 2.0\,\text{ATR}_{14,4\text{h}} \;\lor\; h_t \ge 24\bigr)\Bigr\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}}) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`L_{20,t}, H_{20,t}, \mu_{20,t}`$ | Min, max, and arithmetic mean of the 20 prior completed `4h` ETH/USD closes |
| $`\text{ADX}_{14,t}`$ | Causal 14-bar Wilder ADX (entry ceiling `20.0`; exits ungated) |
| $`C^{\text{1d,ETH}}_{\tau(t)} \gt \text{EMA}_{200}^{\text{1d,ETH}}`$ | Mandatory ETH daily trend gate (`+48.49 pp` rescue) |
| $`h_t`$ | Post-fill completed `4h` bars held (expiry at `24` bars) |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Wood, Roberts & Zohren (2021) — *Slow Momentum with Fast Reversion*
2. **In-Repo PDF:** Technical Trading Rules in Cryptocurrency Markets (`b04`)
3. **In-Repo PDF:** Liu, Tsyvinski & Wu (2022) — *Common Risk Factors in Cryptocurrency*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§D.5)
5. **In-Repo Bot Doc:** Recipe Study #644
6. **External Citation:** Wilder, J. W. (1978). *New Concepts in Technical Trading Systems*. Trend Research.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026echo,
  author      = {{Black Candle Research}},
  title       = {Echo: ETH Range Reversion V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-031},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/eth-range-reversion-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-030 Ariadne](./eth-mama-pullback-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-032 Nestor →](./fixed-allocation-daily-v2.md)
