[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Harmonia.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-03-complex-phase/)

# BCR-WP-075 · Harmonia

**MIX-03 · Black Candle M60 Complex 4-State Phase Momentum & Inverse-Square Climax Engine**

*Harmonia — The Complex-Phase Climax Modulator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-075` |
| **Designation** | **Harmonia** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h primary ensemble clock (fusing m60_complex_4state_phase_v1 + m111_chord_orientation_v1 + ema200_context_v1) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Harmonia.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-03-complex-phase/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-03` couples **Black Candle `M60` complex 4-state market phase geometry** with **Black Candle `M111` closed-chord path orientation**. During `LARGE_UP_IMPULSE` ($`z_t = -i`$) in non-crash regimes, it routes full breakout momentum sizing and extends holding bars; during `LARGE_DOWN_PANIC` ($`z_t = +1`$) inside a non-bear macro trend with contained crash probability ($`p_{\text{CRASH}} \lt 0.45`$), it engages `WAIT` pullback timing and scales contrarian range-reversion exposure via the **inverse-square climax factor** $`\min(1, (m_{\vert r\vert }/\vert r_t\vert )^2)`$. Simultaneously, whenever `M111` detects hollow-wick distribution ($`J_{\text{norm}} \lt -0.25`$), it tightens the trailing stop to `1.75x` ATR and recommends a `35%` partial profit trim.

## 2. Algorithm Specification

### 2.1 Inputs

- Base `RouterDecision` + `m60_phase`, `m60_climax_size_mult`, `non_bear_ema200`, and `m111_chord_orientation_v1.flags["distribution_hollow_wicks"]`.

### 2.2 Routing & Exit Rules

- **Impulse Momentum Branch**: `m60_phase == "LARGE_UP_IMPULSE"` AND `dominant_regime != CRASH` AND `base_brk_ok` $`\Rightarrow`$ `directional_breakout = min(1.0, size_mult * m96_scale)`.
- **Inverse-Square Climax Pullback Branch**: `m60_phase == "LARGE_DOWN_PANIC"` AND `non_bear_ema200` AND $`p_{\text{CRASH}} \lt 0.45`$ $`\Rightarrow`$ `TREND_PULLBACK = WAIT`, `range_reversion = min(0.65, climax_mult * size_mult * m96_scale)`.
- **M111 Distribution Exit Guard**: If `distribution_hollow_wicks == TRUE`, sets `profit_lock_trail_atr_mult = 1.75`, `recommended_partial_trim_frac = 0.35`, and `early_breakout_failure_guard = True`; otherwise retains ensemble trail and `0.0` trim.
- **Protective-exit priority**: Unconditional `ContextPermission.ALLOW`.

## 3. Mathematical Formulation

With `M60` phase $`z_t \in \{1, i, -1, -i\}`$, inverse-square damping factor $`m_{\text{climax},t} = \min\!\big(1, (m_{\vert r\vert ,t}/\vert r_t\vert )^2\big)`$, and `M111` distribution predicate $`D_{\text{wick},t} = \mathbf{1}(J_{\text{norm},t} \lt -0.25)`$:

```math
w_{\text{rng},t} = \min\!\big(0.65,\; m_{\text{climax},t}\,m_{\text{size},t}\,s_{M96,t}\big) \quad \text{when } z_t = +1 \land \text{non\_bear}_t \land p_{\text{CRASH},t} < 0.45, \tag{1}
```

```math
m_{\text{trail},t} = \begin{cases} 1.75 & \text{if } D_{\text{wick},t} = 1,\\ m_{\text{trail},t}^{\text{ens}} & \text{otherwise,}\end{cases} \qquad f_{\text{trim},t} = 0.35\,D_{\text{wick},t}. \tag{2}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`z_t`$ | `m60_phase` | `M60` fourth-root-of-unity phase label |
| $`m_{\text{climax},t}`$ | `climax_mult` | Inverse-square pullback size damper |
| $`D_{\text{wick},t}`$ | `distrib_flag` | `M111` hollow-wick distribution indicator ($`J_{\text{norm}} \lt -0.25`$) |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Ardia, Guidotti & Kroencke (2024) — *Efficient Estimation of Bid–Ask Spreads from OHLC Prices*
2. Abdi, F., & Ranaldo, A. (2017). "A simple estimation of bid-ask spreads from daily close, high, and low prices." *RFS*, 30(12), 4437–4480. DOI: `10.1093/rfs/hhx084`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026harmonia,
  author      = {{Black Candle Research}},
  title       = {Harmonia: MIX-03 · Black Candle M60 Complex 4-State Phase Momentum \& Inverse-Square Climax Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-075},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-03-complex-phase/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-074 Steropes](./mix-02-coil-breakout.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-076 Ouroboros →](./mix-04-capital-recycling.md)
