[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hyperion.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bc-eight-ma-4h/)

# BCR-WP-022 · Hyperion

**Black Candle Eight-MA 4h**

*Hyperion — The Seven-Hundred-Bar Ribbon Sentinel*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-022` |
| **Designation** | **Hyperion** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 701) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hyperion.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bc-eight-ma-4h/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Black Candle Eight-MA 4h (`lb015_eight_ma`) is a slow 4-hour BTC/USD macro trend-overlay strategy trading the extreme pair of the 8-moving-average fan: `SMA_8(C)` vs `SMA_700(C)` (~116.7 days on 4h bars). It achieved `+271.85%` (`-32.88%` MaxDD, `7` trades) in `2023–24` pre-2025 evaluation and is enrolled as an Black Candle Primary winner and whitelisted Phase 4 Meta-Bot sleeve. Critically, it enforces a **`701`-bar contiguous history requirement** (never truncated to `500` bars!) and a `cross_proven` cache so warm-starts never misinterpret an already-positive spread as a fresh crossover.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` `off_then_on` reset with `cross_proven` confirming `SMA_8 <= SMA_700` was genuinely observed), enter long (`minimum_bars = 701`) when $`\text{SMA}_8(C)`$ crosses strictly above $`\text{SMA}_{700}(C)`$ (`use_ema = False`).
- **Ordinary Exit Rule (`held_sma8_below_sma700_line_pair_exit`):** 100% ordinary exit (`held_sma8_below_sma700_line_pair_exit`) whenever held and $`\text{SMA}_8(C)_t \lt \text{SMA}_{700}(C)_t`$ on a completed 4h close.
- **Protective Stop (`entry_frozen_2p0_wilder_atr14_4h_1m_low_and_live_bid_stop`):** Entry-frozen protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}})`$ (`stop_mode = atr_entry_frozen`) on completed `1m` lows and fresh live bid (`0ms` market).
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_off_then_on_sma8_at_or_below_sma700_with_cross_proven` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `500bar_truncated_history_window`, `2atr_4h_trail`

## 3. Mathematical Formulation

Requiring at least $`N = 701`$ contiguous completed `4h` BTC/USD closes ($`C_{t-700}, \dots, C_t`$):

```math
\text{SMA}_{8,t} = \frac{1}{8}\sum_{j=0}^{7} C_{t-j}, \qquad \text{SMA}_{700,t} = \frac{1}{700}\sum_{j=0}^{699} C_{t-j} \tag{1}
```

**Fresh Extreme-Pair Crossover Entry, Held Exit & Entry-Frozen Stop:**

```math
\text{Enter}_t = \mathbf{1}\bigl\{\text{flat}_t \land \text{reset}_t \land \text{cross\_proven}_t \land (\text{SMA}_{8,t-1} \le \text{SMA}_{700,t-1}) \land (\text{SMA}_{8,t} > \text{SMA}_{700,t})\bigr\} \tag{2}
```

```math
\text{Exit}_t = \mathbf{1}\bigl\{\text{held}_t \land (\text{SMA}_{8,t} < \text{SMA}_{700,t})\bigr\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}}\bigr) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\text{SMA}_{8,t}, \text{SMA}_{700,t}`$ | Fast 8-bar (`32h`) and slow 700-bar (`~116.7d`) simple moving averages of `4h` closes |
| $`\text{cross\_proven}_t`$ | Persistent state bit ensuring a genuine `<=` to `>` transition was observed on a full `>= 701`-bar window |
| $`P_{\text{stop},j}`$ | Entry-frozen `2.0×ATR14_4h` protective stop |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?*
3. **In-Repo PDF:** Rink (2023) — *The Predictive Ability of Technical Trading Rules*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§E.2)
5. **External Citation:** Brock, W., Lakonishok, J., & LeBaron, B. (1992). Simple technical trading rules and the stochastic properties of stock returns. *Journal of Finance*, 47(5), 1731–1764. DOI: `10.1111/j.1540-6261.1992.tb04681.x`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hyperion,
  author      = {{Black Candle Research}},
  title       = {Hyperion: Black Candle Eight-MA 4h},
  institution = {Black Candle Research},
  number      = {BCR-WP-022},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bc-eight-ma-4h/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-021 Tiresias](./ar-daily-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-023 Astraeus →](./bc-p150-rv60-4h.md)
