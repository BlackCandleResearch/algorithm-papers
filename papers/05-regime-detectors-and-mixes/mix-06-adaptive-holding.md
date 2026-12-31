[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Penelope.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-06-adaptive-holding/)

# BCR-WP-078 · Penelope

**MIX-06 · M106 Retained-Shock BOCPD + M18 HSMM Spell-Age Adaptive Holding**

*Penelope — The Spell-Aware Patient Holder*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-078` |
| **Designation** | **Penelope** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (m106_retained_shock_bocpd_v1 + m18_hsmm_spell_hazard_v1) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Penelope.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-06-adaptive-holding/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-06` solves the classic stop-loss dilemma between getting wicked out of healthy bull trends by 1-bar stop-hunts versus giving back weeks of gains when an aged trend genuinely breaks. It fuses **`M106` retained-vs-isolated shock probabilities** with **`M18` semi-Markov bull spell-age excess hazard**:

- On an **isolated 1-bar flash wick** ($`p_{\text{iso}} \gt 0.40`$ and $`p_{\text{iso}} \gt p_{\text{cp,ret}}`$), it widens breathing room (`trail = 4.50x` ATR, `initial_stop_width_mult = 1.20`) so winners survive liquidation wicks intact.
- On an **aging structural break** ($`\Delta h_{\text{bull}} \gt 0.025`$ and $`p_{\text{cp,ret}} \gt 0.35`$), it snaps the profit-lock stop tight (`trail = 1.60x` ATR) and recommends a `50%` profit-harvest trim.
- Under normal conditions, it preserves the standard `4.00x` ATR trail.

## 2. Algorithm Specification

### 2.1 Inputs

- Base `RouterDecision` + `post.isolated_spike_prob`, `post.retained_cp_prob`, `post.spell_age_excess_hazard`.

### 2.2 Adaptive Exit Plan Rules

- **`is_flash_wick`**: $`p_{\text{iso}} \gt 0.40 \land p_{\text{iso}} \gt p_{\text{cp,ret}}`$ $`\Rightarrow`$ `trail = 4.50`, `initial_stop_width_mult = 1.20`, `trim = 0.0`, `extend_fixed_hold_bars = True`.
- **`aging_break`**: $`\Delta h_{\text{bull}} \gt 0.025 \land p_{\text{cp,ret}} \gt 0.35`$ (and not flash wick) $`\Rightarrow`$ `trail = 1.60`, `initial_stop_width_mult = 1.00`, `trim = 0.50`, `extend_fixed_hold_bars = False`, `early_breakout_failure_guard = True`.
- **Standard**: `trail = 4.00`, `initial_stop_width_mult = 1.00`, `trim = 0.0`, `extend_fixed_hold_bars = True`.
- **Protective-exit priority**: Unconditional `ContextPermission.ALLOW` (`0ms` market execution).

## 3. Mathematical Formulation

```math
I_{\text{wick},t} = \mathbf{1}\!\big(p_{\text{iso},t} > 0.40 \;\land\; p_{\text{iso},t} > p_{\text{cp,ret},t}\big), \qquad I_{\text{age-brk},t} = \mathbf{1}\!\big(\Delta h_{\text{bull},t} > 0.025 \;\land\; p_{\text{cp,ret},t} > 0.35\big), \tag{1}
```

```math
m_{\text{trail},t} = \begin{cases} 4.50 & \text{if } I_{\text{wick},t} = 1,\\ 1.60 & \text{if } I_{\text{wick},t} = 0 \land I_{\text{age-brk},t} = 1,\\ 4.00 & \text{otherwise,}\end{cases} \qquad m_{\text{init},t} = \begin{cases}1.20 & I_{\text{wick},t} = 1,\\ 1.00 & \text{otherwise,}\end{cases} \qquad f_{\text{trim},t} = 0.50\,I_{\text{age-brk},t}. \tag{2}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`p_{\text{iso},t}, p_{\text{cp,ret},t}`$ | `post.isolated_spike_prob`, `post.retained_cp_prob` | `M106` isolated 1-bar spike vs. retained structural break mass |
| $`\Delta h_{\text{bull},t}`$ | `post.spell_age_excess_hazard` | `M18` Weibull excess ending hazard of the bull spell |
| $`m_{\text{trail},t}`$ | `trail_m` | Adaptive Chandelier ATR multiplier (`4.50` / `4.00` / `1.60`) |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Adams & MacKay (2007) — *Bayesian Online Changepoint Detection*
2. Fodra & Pham (2015) — *Semi-Markov Model for Market Microstructure*
3. Wood, Roberts & Zohren (2021) — *Slow Momentum with Fast Reversion*
4. Yu, S.-Z. (2010). "Hidden semi-Markov models." *Artificial Intelligence*, 174(2), 215–243. DOI: `10.1016/j.artint.2009.11.011`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026penelope,
  author      = {{Black Candle Research}},
  title       = {Penelope: MIX-06 · M106 Retained-Shock BOCPD + M18 HSMM Spell-Age Adaptive Holding},
  institution = {Black Candle Research},
  number      = {BCR-WP-078},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-06-adaptive-holding/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-077 Pollux](./mix-05-cross-asset-rotation.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-079 Geryon →](./mix-07-multiple-timeframes.md)
