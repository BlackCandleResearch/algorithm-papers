[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Steropes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-02-coil-breakout/)

# BCR-WP-074 · Steropes

**MIX-02 · Coil-Cup Convexity Launch (F3) + Dual-Speed Chandelier Rider (F4)**

*Steropes — The Coil-Launch and Dual-Speed Rider*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-074` |
| **Designation** | **Steropes** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h primary ensemble clock (fusing f3_quiet_coil_v1 + f4_dual_speed_stress_v1 + ema200_context_v1) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Steropes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-02-coil-breakout/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-02` pairs **Discovery v2 `F3` quiet-compression coil detection** with the **`F4` dual-speed Chandelier profit-lock trailing stop**. When the ensemble confirms a non-crash environment with an armed quiet coil (`coil_armed == TRUE`) and baseline `DIRECTIONAL_BREAKOUT` permission (`ALLOW`), `MIX-02` allocates full modulated breakout sizing and grants a wide `4.25x` ATR trailing stop (`extend_fixed_hold_bars = True`) during calm expansion — then snaps the profit-lock stop to `1.75x` ATR immediately upon `F4` `stress_flag == TRUE`.

## 2. Algorithm Specification

### 2.1 Inputs

- Base `RouterDecision` from `OrthogonalRegimeEnsemble` + active flags `coil_armed` (from `F3QuietCoilRegime`) and `stress_flag` (from `F4DualSpeedStressFlag`).

## 3. Mathematical Formulation

Given `F3` compression arming $`\text{coil\_armed}_t = \bigvee_{k=1}^{8}\mathbf{1}(\text{ATR}_{14}/\text{ATR}_{60} \lt 0.80 \land \text{BBW}_{20} \lt Q_{0.40}^{\text{prior}})`$ and `F4` composite stress $`\text{stress}_t = \mathbf{1}(\text{ATR}_{14}/\text{ATR}_{60} \gt 1.35 \lor \text{skew}_{36} \lt -0.50 \lor \sigma_{36}^- \gt Q_{0.80}^{\text{prior}})`$:

```math
w_{\text{brk},t} = \begin{cases} \min(1.0,\; m_{\text{size},t}\,s_{M96,t}) & \text{if } r_t \neq \text{CRASH} \land \text{coil\_armed}_t \land \text{perm}_{\text{brk}}^{\text{base}} = \text{ALLOW},\\ w_{\text{brk},t}^{\text{base}} & \text{otherwise,}\end{cases} \tag{1}
```

```math
m_{\text{trail},t} = 1.75\,\text{stress}_t + 4.25\,(1 - \text{stress}_t), \qquad m_{\text{init-stop},t} = 1.15. \tag{2}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\text{coil\_armed}_t`$ | `coil_armed` | `F3` quiet volatility compression armed in prior 8 bars |
| $`\text{stress}_t`$ | `stressed` | `F4` composite ATR/skew/semivolatility stress trigger |
| $`m_{\text{trail},t}`$ | `profit_lock_trail_atr_mult` | Dual-speed Chandelier stop distance (`4.25` calm / `1.75` stress) |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. Osler (2005) — *Stop-Loss Orders and Price Cascades in Currency Markets*
3. Bollinger, J. (2001). *Bollinger on Bollinger Bands*. McGraw-Hill.
4. Kaminski, K. M., & Lo, A. W. (2014). "When do stop-loss rules stop losses?" *Journal of Financial Markets*, 18, 234–254. DOI: `10.1016/j.finmar.2013.07.001`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026steropes,
  author      = {{Black Candle Research}},
  title       = {Steropes: MIX-02 · Coil-Cup Convexity Launch (F3) + Dual-Speed Chandelier Rider (F4)},
  institution = {Black Candle Research},
  number      = {BCR-WP-074},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-02-coil-breakout/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-073 Automedon](./mix-01-archetype-routing.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-075 Harmonia →](./mix-03-complex-phase.md)
