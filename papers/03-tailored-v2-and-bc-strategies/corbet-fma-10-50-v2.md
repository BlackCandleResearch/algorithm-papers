[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Odysseus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/corbet-fma-10-50-v2/)

# BCR-WP-028 · Odysseus

**Corbet FMA 10/50 V2**

*Odysseus — The Twenty-Bar Disciplined Voyager*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-028` |
| **Designation** | **Odysseus** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 51) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Odysseus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/corbet-fma-10-50-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Corbet FMA 10/50 V2 is a 4-hour BTC/USD Fixed Moving Average crossover-and-hold rule inspired by Corbet et al. (2019). V1 suffered from same-bar exit-and-rebuy rollover (`:159–161`), `stop_price = None` when un-transitioned, and `standardized notional` of 80 bp chop fees (`-41.53%` net). Corbet V2 enforces a fee-aware upper band (`SMA10/SMA50 - 1 > 0.01 + kappa_rt`), rising `SMA50` + Kaufman `ER36 >= 0.20` chop filter, a strict post-fill 20-bar hold timer banning same-bar rollover, an entry-frozen `2.0×ATR14_4h` stop (`standardized notional`/entry, `-5.01 pp` MaxDD cut), and a `C2c` flat-cross reset.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` reset observing `SMA10 <= 1.01×SMA50`), enter long on a fresh upper-band crossing $`\text{SMA}_{10}/\text{SMA}_{50} - 1 \gt 0.01 + \kappa_{\text{rt}}`$ confirmed by rising $`\text{SMA}_{50,t} \gt \text{SMA}_{50,t-1}`$ and Kaufman efficiency $`\text{ER}_{36,t} \ge 0.20`$.
- **Ordinary Exit Rule (`post_fill_20_completed_4h_bars_no_same_bar_rollover`):** 100% ordinary exit (`post_fill_20_completed_4h_bars_no_same_bar_rollover`) after exactly `20` completed post-fill `4h` bars (`80h`). Same-bar exit-and-rebuy rollover is strictly prohibited.
- **Protective Stop (`entry_frozen_2p0_atr14_4h_stop_1m_and_bid`):** Entry-frozen protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\cdot\text{ATR}_{14,4\text{h}})`$ (`stop_mode = atr_entry_frozen`) monitored on `1m` lows and fresh live bid. `native_trail2`, `native_stop5`, and lower-band `0.99×SMA50` exits are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_flat_at_or_below_1p01_sma50_before_fresh_upper_cross` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `same_bar_exit_and_rebuy_rollover`, `lower_band_sma10_below_0p99_sma50`, `2atr_4h_trail`, `5pct_fixed_stop`

## 3. Mathematical Formulation

On completed `4h` closes ($`N \ge 51`$), with $`\text{SMA}_{10,t}`$, $`\text{SMA}_{50,t}`$, and 36-bar Kaufman Efficiency Ratio $`\text{ER}_{36,t} = \frac{\vert C_t - C_{t-36}\vert }{\sum_{j=0}^{35} \vert C_{t-j} - C_{t-j-1}\vert }`$:

**Fee-Aware Fresh Upper-Band Cross & Trend/Efficiency Gate:**

```math
\text{FreshCross}_t = \mathbf{1}\!\left\{\frac{\text{SMA}_{10,t-1}}{\text{SMA}_{50,t-1}} - 1 \le 0.01 + \kappa_{\text{rt}} \;<\; \frac{\text{SMA}_{10,t}}{\text{SMA}_{50,t}} - 1\right\} \tag{1}
```

```math
\text{Enter}_t = \mathbf{1}\!\left\{\text{flat}_t \land \text{reset}_t \land \text{FreshCross}_t \land (\text{SMA}_{50,t} > \text{SMA}_{50,t-1}) \land (\text{ER}_{36,t} \ge 0.20)\right\} \tag{2}
```

**Post-Fill Fixed Horizon Exit & Entry-Frozen ATR Stop:**

```math
\text{Exit}_t = \mathbf{1}\{\text{held}_t \land h_t \ge 20\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}}\bigr) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\text{SMA}_{10,t}, \text{SMA}_{50,t}`$ | 10-bar and 50-bar simple moving averages of `4h` closes |
| $`\text{ER}_{36,t}`$ | 36-bar Kaufman Efficiency Ratio (chop filter requiring $`\ge 0.20`$) |
| $`\kappa_{\text{rt}}`$ | Effective round-trip fee fraction added to the `1%` upper band |
| $`h_t`$ | Whole completed `4h` bars elapsed since entry fill (exit at `20` bars) |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Profitability of Technical Trading Rules in the Bitcoin Market (`reading-B03`)
2. **In-Repo PDF:** Akyıldırım, Corbet et al. (2019) — *The Relationship Between Implied Volatility and Cryptocurrency Returns*
3. **In-Repo PDF:** Technical Trading Rules in Cryptocurrency Markets (`b04`)
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§D.1)
5. **External Citation:** Corbet, S., Eraslan, V., Lucey, B., & Sensoy, A. (2019). The effectiveness of technical trading rules in cryptocurrency markets. *Finance Research Letters*, 31, 32–37. DOI: `10.1016/j.frl.2019.04.027`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026odysseus,
  author      = {{Black Candle Research}},
  title       = {Odysseus: Corbet FMA 10/50 V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-028},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/corbet-fma-10-50-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-027 Antaeus](./btc-range-reversion-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-029 Poseidon →](./donat-vpt200-v2.md)
