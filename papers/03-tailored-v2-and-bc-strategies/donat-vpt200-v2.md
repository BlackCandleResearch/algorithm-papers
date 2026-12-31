[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Poseidon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/donat-vpt200-v2/)

# BCR-WP-029 · Poseidon

**Donat VPT200 V2**

*Poseidon — The Two-Hundred-Bar Volume-Price Surge*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-029` |
| **Designation** | **Poseidon** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 202) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Poseidon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/donat-vpt200-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Donat VPT200 V2 is a 4-hour BTC/USD 200-bar rolling Volume-Price Trend crossover strategy derived from Donat (2017). It resolves two V1/R39 failures: (1) a single `volume == 0` 4h bar blinded V1 `VPT200` for 200 bars (`33.3` days); and (2) R39's `2×ATR14_4h` stop (`policy_v2`) collapsed `2023–24` return from `+98.12%` to `+28.79%` (`standardized notional`/entry) and `2015–22` dev from `+1,284.96%` down to `-4.55%`! Donat V2 enforces Timing Contract `v2.3` (`volume >= 0`), pairs the held `VPT200 < 0` ordinary exit with a wide fixed `5.0%` stop (`native_stop5`: `+100.67%` retro, `+264.53%` dev), and adds `C2c` zero-cross reset.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` reset observing `VPT200 <= 0`), enter long via `HarTiltM3Sizer` + `MicrostructureExecutionRouter` when $`\text{VPT}_{200,t} \gt 0`$ (`v2.3` nonnegative volume handling: `V_i = 0` contributes `0` without poisoning the 200-bar sum).
- **Ordinary Exit Rule (`held_vpt200_below_zero_v23_nonneg_volume`):** 100% ordinary exit (`held_vpt200_below_zero_v23_nonneg_volume`) whenever held and $`\text{VPT}_{200,t} \lt 0`$ on a completed 4h close.
- **Protective Stop (`fixed_5pct_catastrophe_stop_1m_and_bid`):** Immutable per-lot wide fixed catastrophe stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(0.95\cdot P_{\text{fill},j})`$ (`5.0%`, `stop_mode = fixed_pct`), monitored on `1m` lows and live bid. `2×ATR14_4h` fixed stops, `2×ATR14_4h` trails, time expiries, and `+5%/+10%` gain caps are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_vpt200_at_or_below_zero_then_positive_cross` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `2atr_4h_tight_stop`, `2atr_4h_trail`

## 3. Mathematical Formulation

Over the trailing $`N = 200`$ completed `4h` bars ($`V_i \ge 0`$ under Timing Contract `v2.3`):

**200-Bar Rolling Log-Volume-Price Trend:**

```math
\text{VPT}_{200,t} = \sum_{i=t-199}^{t} V_i \ln\!\left(\frac{C_i}{C_{i-1}}\right) \tag{1}
```

**Entry, Held-Level Ordinary Exit & Fixed 5% Catastrophe Stop:**

```math
\text{Enter}_t = \mathbf{1}\{\text{flat}_t \land \text{reset}_t \land \text{VPT}_{200,t-1} \le 0 < \text{VPT}_{200,t}\} \tag{2}
```

```math
\text{Exit}_t = \mathbf{1}\{\text{held}_t \land \text{VPT}_{200,t} < 0\}, \qquad P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(0.95\,P_{\text{fill},j}\bigr) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\text{VPT}_{200,t}`$ | 200-bar rolling sum of volume-weighted log returns |
| $`V_i`$ | Completed `4h` base volume ($`V_i \ge 0`$ valid under `v2.3`) |
| $`P_{\text{stop},j}`$ | Immutable `5.0%` fixed catastrophe stop (`native_stop5`) |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Donat (2017) — *Development and Examination of Trading Strategies Using Technical Analysis* (origin of VPT200)
2. **In-Repo PDF:** Goyenko, Kelly & Zhang (2024) — *Trading Volume Alpha*
3. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§D.2)
5. **External Citation:** Donat, N. (2017). Development and examination of trading strategies using technical analysis (in-repo PDF linked above).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026poseidon,
  author      = {{Black Candle Research}},
  title       = {Poseidon: Donat VPT200 V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-029},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/donat-vpt200-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-028 Odysseus](./corbet-fma-10-50-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-030 Ariadne →](./eth-mama-pullback-v2.md)
