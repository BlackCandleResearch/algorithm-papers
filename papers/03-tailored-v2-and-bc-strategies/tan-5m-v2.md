[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Orpheus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/tan-5m-v2/)

# BCR-WP-039 · Orpheus

**Tan V2**

*Orpheus — The Waterfall-Reversion Rescuer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-039` |
| **Designation** | **Orpheus** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 5m (300s bar, 60s release delay, 60s stop resolution, minimum_bars = 5) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Orpheus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/tan-5m-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Tan V2 is a 5-minute BTC/USD waterfall mean-reversion rule derived from the 4-bar consecutive drop cascade (`<= -0.50%` per bar). V1 lacked a macro trend gate and exited only on 4 consecutive `+0.50%` rises (which fired only 1–2 times in two years, stranding losers for months), while R39's `max(fill - 2×ATR14_5m, 0.90×fill)` armed a ~0.7–1.6% stop inside waterfall wicks and stopped out 6/7 trades (`+165.47% -> -11.45%`, `standardized notional`/entry). Tan V2 fixes all three defects via a mandatory `Daily Close > EMA200_1d` macro gate, pre-waterfall anchor / `SMA20_5m` recovery exit + `288`-bar (`24h`) stall expiry, and a wide fixed `-8.0%` catastrophe floor.

## 2. Algorithm Specification

- **Entry Rule:** While flat (after `C2c` fresh 4-drop reset and `12`-bar [`1h`] post-stop cooldown), enter long when 4 consecutive completed `5m` simple returns satisfy $`(C_k - C_{k-1})/C_{k-1} \le -0.005`$ AND the causal completed daily trend gate holds ($`C_{\text{daily}} \gt \text{EMA}_{200,\text{daily}}`$). Routed maker-first via `MicrostructureExecutionRouter` (retreating under Hawkes sell-dump bursts).
- **Ordinary Exit Rule (`tan_4up_reversal_or_pre_waterfall_anchor_after_12bars_or_288bar_expiry`):** 100% ordinary exit (`tan_4up_reversal_or_pre_waterfall_anchor_after_12bars_or_288bar_expiry`) on the first of: (1) 4 consecutive `5m` rises $`\ge +0.50\%`$, (2) after $`\ge 12`$ post-fill `5m` bars (`1h`), close recovers above $`\min(C_{\text{anchor}}, \text{SMA}_{20,5\text{m}})`$ while clearing $`P_{\text{entry}}(1 + \kappa_{\text{rt}} + 0.0025)`$, or (3) `288` completed post-fill `5m` bars (`24h`) stall expiry.
- **Protective Stop (`fixed_8pct_catastrophe_floor_1m_and_bid`):** Immutable per-lot wide fixed floor $`P_{\text{stop}} = \lfloor 0.92 \cdot P_{\text{fill}} \rfloor_{\text{tick}}`$ (`-8.0%`, `stop_mode = fixed_pct`), monitored on `1m` lows and fresh live bid, executed at `0ms` market. `5m` `2×ATR14` stops/trails and Almgren–Chriss 5m sliced exits are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_fresh_4drop_cascade_plus_12bar_post_stop_cooldown` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `2atr_5m_tight_stop`, `2atr_5m_trail`, `almgren_chriss_5m_sliced_exit`

## 3. Mathematical Formulation

Let $`C_t`$ be the completed `5m` close and $`R_k = (C_k - C_{k-1})/C_{k-1}`$ be the simple 1-bar return.

**Entry Condition (4-Bar Waterfall Cascade + Macro Gate):**

```math
\text{Drop4}_t = \bigwedge_{j=0}^{3} \bigl(R_{t-j} \le -0.005\bigr), \qquad \text{MacroOK}_t = \mathbf{1}\bigl\{C^{\text{1d}}_{\tau(t)} > \text{EMA}_{200}\bigl(C^{\text{1d}}\bigr)_{\tau(t)}\bigr\} \tag{1}
```

```math
\text{Enter}_t = \mathbf{1}\bigl\{\text{flat}_t \land \text{reset}_t \land (\text{bars\_since\_stop}_t \ge 12) \land \text{Drop4}_t \land \text{MacroOK}_t\bigr\} \tag{2}
```

**Ordinary Exit Condition (Reversal, Anchor Recovery, or 24h Expiry):**

```math
\text{Rise4}_t = \bigwedge_{j=0}^{3} \bigl(R_{t-j} \ge +0.005\bigr), \qquad \text{AnchorRec}_t = \mathbf{1}\bigl\{h_t \ge 12 \land C_t \ge \min(C_{\text{anchor}}, \text{SMA}_{20,t}) \land C_t \ge P_{\text{entry}}(1 + \kappa_{\text{rt}} + 0.0025)\bigr\} \tag{3}
```

```math
\text{Exit}_t = \mathbf{1}\bigl\{\text{held}_t \land (\text{Rise4}_t \lor \text{AnchorRec}_t \lor h_t \ge 288)\bigr\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(0.92 \cdot P_{\text{fill},j}\bigr) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`R_k`$ | Simple `5m` bar return $`(C_k - C_{k-1})/C_{k-1}`$ |
| $`C^{\text{1d}}_{\tau(t)}`$ | Latest completed daily close at or before `5m` close timestamp $`t`$ |
| $`C_{\text{anchor}}`$ | Pre-waterfall close $`C_{t_{\text{entry}}-4}`$ immediately preceding the 4-bar drop |
| $`h_t`$ | Whole completed `5m` bars elapsed since position fill |
| $`\kappa_{\text{rt}}`$ | Effective round-trip transaction cost fraction |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Tan (2025) — *Optimal Bitcoin Trading Strategy Development Using Quantitative Methods*
2. **In-Repo PDF:** Tan & Lin (2012) — *Momentum and Reversal Effects in the Chinese A-Share Market* (`z11`)
3. **In-Repo PDF:**
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§B.2)
5. **In-Repo Bot Doc:** Target Replay #644
6. **External Citation:** Tan, K. H. (2025). Optimal Bitcoin Trading Strategy Development Using Quantitative Methods (in-repo PDF linked above).
7. **External Citation:** Tan et al. (Black Candle PDF hash `0b2362f03`, evaluated in Black Candle `m87` and `z11-ineligible.csv` for streak-midpoint limits).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026orpheus,
  author      = {{Black Candle Research}},
  title       = {Orpheus: Tan V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-039},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/tan-5m-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-038 Hector](./sma100-daily-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-040 Lynceus →](../04-standalone-series-and-rotation-rules/bc-668-five-portfolios.md)
