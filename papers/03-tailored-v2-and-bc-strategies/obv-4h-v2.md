[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Oceanus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/obv-4h-v2/)

# BCR-WP-037 · Oceanus

**OBV V2**

*Oceanus — The Deep-Current Volume Tracker*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-037` |
| **Designation** | **Oceanus** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 150) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Oceanus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/obv-4h-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

OBV V2 is a 4-hour BTC/USD On-Balance Volume moving-average crossover strategy (`SMA5(OBV) > SMA150(OBV)`). It fixes two V1/R39 failures: (1) V1's `all(v > 0 for v in volumes[-150:])` check froze exits for 150 bars (`25` days) whenever a single quiet 4h candle had zero volume (`:91`); and (2) R39's tight `2.0×ATR14_4h` stop was statistically falsified (`+196.13% -> +79.37%`, worse MaxDD `-31.53% -> -35.37%`, paired delta `standardized notional`/entry, 95% CI `[multi-scale institutional notional]`). OBV V2 enforces Timing Contract `v2.3` (`volume >= 0`) and replaces the tight stop with a volatility-scaled `3.5×ATR14_4h` catastrophe floor clamped to `8%–12%`.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` `off_then_on` OBV spread reset), enter long via `HarTiltM3Sizer` + `MicrostructureExecutionRouter` when $`\text{SMA}_5(B)_t \gt \text{SMA}_{150}(B)_t`$ over a 150-bar window with valid `v2.3` nonnegative volumes ($`V_i \ge 0`$).
- **Ordinary Exit Rule (`obv_sma5_at_or_below_sma150_v23_nonneg_volume`):** 100% ordinary exit (`obv_sma5_at_or_below_sma150_v23_nonneg_volume`) when $`\text{SMA}_5(B)_t \le \text{SMA}_{150}(B)_t`$ on a completed 4h bar close.
- **Protective Stop (`wide_max_3p5_atr14_4h_or_8pct_capped_12pct_1m_and_bid`):** Immutable per-lot wide catastrophe stop $`P_{\text{stop}} = \text{round\_tick}_{\downarrow}\bigl(\operatorname{clip}(P_{\text{fill}} - 3.5\cdot\text{ATR}_{14,4\text{h}},\; 0.88\,P_{\text{fill}},\; 0.92\,P_{\text{fill}})\bigr)`$ (`8%–12%` room, `stop_mode = wide_catastrophe_atr`), monitored on `1m` lows and fresh live bid.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_off_then_on_obv_spread_reset` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `2atr_4h_tight_stop`, `2atr_4h_trail`

## 3. Mathematical Formulation

Over the trailing $`N = 150`$ completed `4h` bars ($`k = 0, \dots, 149`$) with closes $`C_k`$ and nonnegative volumes $`V_k \ge 0`$ (`v2.3`):

**On-Balance Volume Path (translation-invariant seed $`B_0 = 0`$):**

```math
B_0 = 0, \qquad B_k = B_{k-1} + V_k \cdot \operatorname{sign}(C_k - C_{k-1}), \quad k = 1, \dots, 149 \tag{1}
```

(where $`\operatorname{sign}(0) = 0`$ and $`V_k = 0`$ adds exact-zero$ without freezing the window).

**Fast/Slow OBV Crossover Condition:**

```math
\text{Bull}_t = \mathbf{1}\!\left\{\frac{1}{5}\sum_{j=145}^{149} B_j > \frac{1}{150}\sum_{j=0}^{149} B_j\right\} \iff \mathbf{1}\!\left\{30 \sum_{j=145}^{149} B_j > \sum_{j=0}^{149} B_j\right\} \tag{2}
```

**Entry, Ordinary Exit & Clamped Wide Stop:**

```math
\text{Enter}_t = \mathbf{1}\{\text{flat}_t \land \text{reset}_t \land \text{Bull}_t\}, \qquad \text{Exit}_t = \mathbf{1}\{\text{held}_t \land \neg\text{Bull}_t\} \tag{3}
```

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\Bigl(\operatorname{clip}\bigl(P_{\text{fill},j} - 3.5\,\text{ATR}_{14,4\text{h}}, \; 0.88\,P_{\text{fill},j}, \; 0.92\,P_{\text{fill},j}\bigr)\Bigr) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`B_k`$ | Cumulative On-Balance Volume over the trailing 150-bar window (seeded at $`B_0 = 0`$) |
| $`V_k`$ | Completed `4h` bar base volume ($`V_k \ge 0`$ under Timing Contract `v2.3`) |
| $`\text{ATR}_{14,4\text{h}}`$ | 14-bar Wilder Average True Range on completed `4h` bars |
| $`P_{\text{stop},j}`$ | Lot $`j`$ immutable catastrophe stop clamped to `[8%, 12%]` below fill |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Goyenko, Kelly & Zhang (2024) — *Trading Volume Alpha*
2. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?* (evaluates OBV rules on Bitcoin)
3. **In-Repo PDF:** Hudson & Urquhart (2021) — *Technical Trading and Cryptocurrencies*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§B.3)
5. **In-Repo Bot Doc:** Target Replay #644
6. **External Citation:** Granville, J. E. (1963). *Granville's New Key to Stock Market Profits*. Prentice-Hall (original On-Balance Volume definition).
7. **External Citation:** Gerritsen, D. F., Bouri, E., Ramezanifar, E., & Roubaud, D. (2020). The profitability of technical trading rules in the Bitcoin market. *Finance Research Letters*, 34, 101263.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026oceanus,
  author      = {{Black Candle Research}},
  title       = {Oceanus: OBV V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-037},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/obv-4h-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-036 Metis](./net-pnl-daily-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-038 Hector →](./sma100-daily-v2.md)
