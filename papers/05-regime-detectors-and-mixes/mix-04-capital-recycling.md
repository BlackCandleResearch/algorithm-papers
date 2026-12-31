[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Ouroboros.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-04-capital-recycling/)

# BCR-WP-076 · Ouroboros

**MIX-04 · Bear/Sideways Capital Recycler (SMA100 50% Trim → Delta-Neutral Carry)**

*Ouroboros — The Closed-Loop Capital Recycler*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-076` |
| **Designation** | **Ouroboros** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (sma100_hysteresis_v1 + BellmanCarryController fee hurdle) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Ouroboros.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-04-capital-recycling/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-04` transforms idle cash freed by `SMA100` defensive trimming during `BEAR` or `RANGE` regimes into productive **delta-neutral spot-long / perp-short funding carry** (`BellmanCarryController`), strictly gated by both a crash circuit breaker ($`p_{\text{CRASH}} \lt 0.35`$) and a Bellman round-trip switching-cost hurdle ($`f_t \gt \max(0.00015, \kappa_{\text{rt}}/4)`$). When funding does not clear switching costs or a crash hits, freed capital stays safely in `cash_reserve`.

## 2. Algorithm Specification

### 2.1 Inputs

- Base `RouterDecision` + `sma100_defensive_trim` flag, `observed_funding_rate`, ensemble round-trip log cost `self.ensemble._kappa_rt`, and `M96` liveness scale `m96_scale`.

### 2.2 Capital Recycling Rules

- **Crash Circuit Breaker**: If `dominant_regime == CRASH` or $`p_{\text{CRASH}} \ge 0.35`$, sets `w_dir = 0.0`, `w_carry = 0.0`, `DELTA_NEUTRAL_CARRY = SKIP`, `cash_reserve = 1.0`.
- **Non-Crash Allocation**:
- `w_dir = 0.50 * m96_scale` if `sma100_defensive_trim == TRUE` or `dominant_regime in {BEAR, RANGE}`, else `0.90 * m96_scale`.
- `carry_clears = observed_funding_rate > max(0.00015, kappa_rt * 0.25)`.
- `w_carry = max(0.0, 1.0 - w_dir)` if `carry_clears`, else `0.0`.
- `directional_breakout = 0.0` if `sma100_defensive_trim` else `w_dir`; `daily_macro_allocation = w_dir`; `cash_reserve = max(0.0, 1.0 - w_dir - w_carry)`.
- **Exit Plan**: `recommended_partial_trim_frac = 0.50` when `sma_def` is active; `extend_fixed_hold_bars = not sma_def`.
- **Protective-exit priority**: Unconditional `ContextPermission.ALLOW`.

## 3. Mathematical Formulation

With round-trip log fee+impact cost $`\kappa_{\text{rt}}`$ and observed perp funding rate $`f_t`$:

```math
w_{\text{dir},t} = \begin{cases} 0 & \text{if } r_t = \text{CRASH} \lor p_{\text{CRASH},t} \ge 0.35,\\ 0.50\,s_{M96,t} & \text{if } D_{\text{SMA100},t} = 1 \lor r_t \in \{\text{BEAR}, \text{RANGE}\},\\ 0.90\,s_{M96,t} & \text{otherwise (BULL),}\end{cases} \tag{1}
```

```math
w_{\text{carry},t} = \begin{cases} \max(0, 1 - w_{\text{dir},t}) & \text{if } r_t \neq \text{CRASH} \land p_{\text{CRASH},t} < 0.35 \land f_t > \max\!\big(1.5\times 10^{-4},\; \tfrac{1}{4}\kappa_{\text{rt}}\big),\\ 0 & \text{otherwise,}\end{cases} \tag{2}
```

```math
w_{\text{cash},t} = \max(0,\; 1 - w_{\text{dir},t} - w_{\text{carry},t}). \tag{3}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`D_{\text{SMA100},t}`$ | `sma_def` | `SMA100HysteresisRegime` defensive trim flag |
| $`\kappa_{\text{rt}}`$ | `self.ensemble._kappa_rt` | Round-trip log switching cost (fees + impact) |
| $`f_t`$ | `funding` | Observed perpetual funding rate per settlement interval |

## 5. Governance & Research Firewall

- **Status:** Active (Shadow / Venue-Comparison Only — disabled in V1 spot-only Meta-Bot; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Schmeling, Schrimpf & Todorov (2023) — *Crypto Carry* (`BIS Working Papers`)
2. He, Manela, Ross & von Wachter (2022) — *Fundamentals of Perpetual Futures*
3. Ackerer, Hugonnier & Jermann (2024) — *Perpetual Futures Pricing*
4. Koijen, Moskowitz, Pedersen & Vrugt (2018) — *Carry* (`JFE`)
5. Gârleanu & Pedersen (2013) — *Dynamic Trading with Predictable Returns and Transaction Costs*
6. Soska, K., Dong, J.-D., Khodaverdian, A., Zetlin-Jones, A., Routledge, B., & Christin, N. (2021). "Towards understanding cryptocurrency derivatives: A case study of BitMEX." *WWW 2021*. DOI: `10.1145/3442381.3450059`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026ouroboros,
  author      = {{Black Candle Research}},
  title       = {Ouroboros: MIX-04 · Bear/Sideways Capital Recycler (SMA100 50% Trim → Delta-Neutral Carry)},
  institution = {Black Candle Research},
  number      = {BCR-WP-076},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-04-capital-recycling/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-075 Harmonia](./mix-03-complex-phase.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-077 Pollux →](./mix-05-cross-asset-rotation.md)
