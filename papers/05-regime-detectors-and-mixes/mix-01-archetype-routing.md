[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Automedon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-01-archetype-routing/)

# BCR-WP-073 · Automedon

**MIX-01 · Master Archetype Router ("Right Horse for the Regime")**

*Automedon — The Master Archetype Charioteer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-073` |
| **Designation** | **Automedon** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h primary ensemble clock (consumes 7-channel OrthogonalRegimeEnsemble posterior + M96 portfolio balances) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Automedon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-01-archetype-routing/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-01` is the canonical **Master Archetype Router** ("Right Horse for the Regime"). Rather than running every strategy archetype indiscriminately across all market environments, it maps the fused 7-channel `RegimePosterior` and `M96NonAbsorbingReserveGate` tradable surplus into explicit per-archetype entry permissions (`ALLOW`, `WAIT`, `SKIP`), sleeve capital budgets, execution order styles, and regime-tailored exit adaptation plans (`ExitAdaptationPlan`). It enforces Black Candle's five non-negotiable routing invariants, including unconditional protective-exit immunity and daily-`EMA200` exemption for 4h directional breakouts.

## 2. Algorithm Specification

### 2.1 Inputs

- `RegimeBar`, optional L2 metrics (`l2_spread_bps`, `l2_depth`, `book_walk_bps`), `r_1h`, `observed_funding_rate`, and optional portfolio balances (`total_equity`, `cash_balance`) for `M96NonAbsorbingReserveGate`.

### 2.2 Regime-to-Archetype Permission & Sleeve Matrix

| Dominant Regime | `DIRECTIONAL_BREAKOUT` | `RANGE_REVERSION` | `DAILY_MACRO` | `DELTA_NEUTRAL_CARRY` | `CRASH_CAPITULATION` | Exit Adaptation Plan |
| --- | --- | --- | --- | --- | --- | --- |
| **`UNKNOWN`** | `SKIP` | `SKIP` | `SKIP` | `SKIP` | `SKIP` | `100%` cash; trail `4.0x` |
| **`CRASH`** (or $`p_{\text{CRASH}}\ge 0.45`$ or Law I crash or L2 `EXHAUSTED`) | `SKIP` | `SKIP` | `SKIP` | `SKIP` | `ALLOW` iff `panic_capitulation_spike` | Trail $`\le 1.75\times`$; `50%` shock trim; early failure guard |
| **`BULL`** | `ema200_ctx` (`EMA200`-exempt!) | `ALLOW` only if `non_bear_ema200` & $`\text{VR} \le 0.95`$ | `ALLOW` | `ALLOW` | `SKIP` | Wide `F4` trail; extend hold if $`p_{\text{BULL}} \gt 0.55`$; `50%` trim on BTC `Q99` hazard |
| **`RANGE`** | `ema200_ctx` (`EMA200`-exempt!) | `non_bear_ema200` (`ALLOW`/`WAIT`/`SKIP`) | `ALLOW` ($`\le 0.50`$) | `ALLOW` (if funding $`\gt 2`$ bps) | `SKIP` | Stop `1.10x`; trail $`\le 2.50\times`$; early breakout failure guard |
| **`BEAR`** | `ema200_ctx` (`EMA200`-exempt!) | `SKIP` | `ALLOW` (`50%` cap) | `ALLOW` (if funding $`\gt 1`$ bp) | `SKIP` | Trail $`\le 2.00\times`$; `50%` SMA100 trim + carry recycle |

### 2.3 Protective-Exit Priority

- `authorize_protective_exit` and `route_for_archetype(..., is_protective_exit=True)` **unconditionally return `ContextPermission.ALLOW`** with `recommended_order_type = "market"` (`0ms` immediate execution) across every regime, warmup state, or L2 exhaustion condition.

## 3. Mathematical Formulation

### 3.1 Black Candle `M96` Non-Absorbing Realized-Cash-Funded Reserve Gate

Replacing naive MTM drawdown halts $`V_t \le (1-\delta)H_t^{\text{MTM}}`$ (which permanently trap portfolios at $`w_t = 0`$ once stopped to cash), `M96` ratchets a monotonic reserve $`R_t`$ strictly from **realized cash** $`C_t`$ ($`\delta = 0.06`$):

```math
H_{\text{cash},t} = \max(H_{\text{cash},t-1}, C_t), \qquad R_t = \max\!\Big(R_{t-1},\; \min\big((1 - \delta)H_{\text{cash},t},\; C_t\big)\Big), \tag{1}
```

```math
\text{Tradable}_t = \max(0, V_t - R_t), \qquad s_{M96,t} = \mathbf{1}(\text{Tradable}_t > 0) \in \{0, 1\}. \tag{2}
```

### 3.2 Baseline Sleeve Allocation Equations

With ensemble multipliers $`(m_{\text{size},t}, \text{cap}_t)`$ and `M96` liveness $`s_{M96,t}`$:

- **`BULL`**: $`w_{\text{brk}} = \min(1, m_{\text{size},t}\,\text{cap}_t\,s_{M96,t}) \cdot \mathbf{1}(\text{perm}_{\text{brk}} = \text{ALLOW})`$, $`w_{\text{cash}} = 1 - w_{\text{brk}}`$.
- **`RANGE`**: $`w_{\text{rng}} = 0.75\,m_{\text{size},t}\,s_{M96,t} \cdot \mathbf{1}(\text{non\_bear} \land \text{perm}_{\text{rng}} \neq \text{SKIP})`$, $`w_{\text{carry}} = 0.50(1 - w_{\text{rng}})\,\mathbf{1}(f_t \gt 0.0002)`$, $`w_{\text{cash}} = 1 - w_{\text{rng}} - w_{\text{carry}}`$.
- **`BEAR`**: $`w_{\text{macro}} = 0.50\,s_{M96,t}`$, $`w_{\text{carry}} = 0.50\,s_{M96,t}\,\mathbf{1}(f_t \gt 0.0002)`$, $`w_{\text{cash}} = 1 - w_{\text{macro}} - w_{\text{carry}}`$.
- **`CRASH` / `UNKNOWN`**: $`w_{\text{cash}} = 1.0`$, all risk sleeves exact-zero.0$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`V_t, C_t, R_t`$ | `total_equity`, `cash_balance`, `_funded_reserve` | Portfolio equity, realized cash, and monotonic M96 funded reserve |
| $`s_{M96,t}`$ | `m96_scale` | Non-absorbing liveness gate (`1.0` if tradable surplus $`\gt 0`$) |
| $`f_t`$ | `observed_funding_rate` | Observed perp funding rate enabling carry recycle |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Chekhlov, Uryasev & Zabarankin (2005) — *Drawdown Measure in Portfolio Optimization* (`IJTAF`, DOI: `10.1142/S0219024905002767`)
2. Zhang, Leung & Hadjiliadis (2013) — *Stochastic Modeling and Fair Valuation of Drawdown Insurance* (`IME`, DOI: `10.1016/j.insmatheco.2013.10.006`)
3. Leung & Zhou (2019) — *Optimal Dynamic Futures Portfolio in a Regime-Switching Market Framework*
4. Grossman, S. J., & Zhou, Z. (1993). "Optimal investment strategies for controlling drawdowns." *Mathematical Finance*, 3(3), 241–276. DOI: `10.1111/j.1467-9965.1993.tb00044.x`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026automedon,
  author      = {{Black Candle Research}},
  title       = {Automedon: MIX-01 · Master Archetype Router ("Right Horse for the Regime")},
  institution = {Black Candle Research},
  number      = {BCR-WP-073},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-01-archetype-routing/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-072 Selene](./m60-complex-4state-phase-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-074 Steropes →](./mix-02-coil-breakout.md)
