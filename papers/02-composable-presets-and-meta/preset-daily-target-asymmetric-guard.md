[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/preset-daily-target-asymmetric-guard.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/preset-daily-target-asymmetric-guard/)

# BCR-WP-017 · Hestia

**Phase 2 Preset · Daily Target Asymmetric Guard**

*Hestia — The Steady Guardian of Daily Targets*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-017` |
| **Designation** | **Hestia** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | 1d completed UTC candles (86,400 s bar width) + intraday/1s selective protective stop watch |
| **Universe** | Single-asset spot (BTC/USD primary; symbol-rebindable via for_symbol(...)) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/preset-daily-target-asymmetric-guard.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/preset-daily-target-asymmetric-guard/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`daily_target_asymmetric_guard` is the Phase 2 daily fractional-allocation overlay designed specifically for rules that already carry an external `50%` defensive trend trim (such as `SMA100`, `Fixed Allocation`, and `Net PnL`).

Phase 1.5B ablations proved that stacking Chandelier profit-lock trailing trims or BTC shock trims on top of a daily fractional rule with an existing `50%` SMA100 defensive trim **double-trims core bull inventory** (`standardized notional` vs. `standardized notional` over `2019–2024`). Consequently, `daily_target_asymmetric_guard` explicitly sets `has_external_50pct_trend_trim = True`, `enable_profit_lock_trail = False`, and `enable_btc_shock_trim = False` (enforced by Composition Rule 1 of `assert_mandatory_exit_policy`), combining an external target weight $w_{\text{ext},t}$ with `HarTiltM3Sizer`, `CausalRegimeModulator`, single-asset Bellman cube-root rebalance deadbands, per-lot vol-scaled stops, `C2c` `decline_then_rise` reset, and `MicrostructureExecutionRouter`.

## 2. Algorithm Specification

### Invariants

- **Composition Rule 1 (`assert_mandatory_exit_policy`):** Any preset with `has_external_50pct_trend_trim = True` that enables either `enable_profit_lock_trail` or `enable_btc_shock_trim` raises `MandatoryExitPolicyError`.
- **Per-Lot Stop Isolation (`P_lot` + `D_LOT_05`):** Rebalance top-ups create isolated lots with independent stops (`never` ratcheting earlier core lots) and obey the `T+1` rising-close post-partial-stop refill guard.

## 3. Mathematical Formulation

Given external daily fractional target $w_{\text{ext},t} \in [0, 1]$, `HarTiltM3Sizer` ceiling $w_{\text{sizer},t}$, Law V multipliers $(m_{\text{size},t}, m_{\text{band},t})$, and drifted spot weight $w_t^{\text{drift}}$:

$$
w_t^* = \min\!\left(w_{\text{ext},t},\; m_{\text{size},t} \cdot w_{\text{sizer},t}\right) \tag{1}
$$

$$
\delta_t = m_{\text{band},t} \cdot \min\!\left(0.45,\; \left(\frac{3\,\kappa_{\text{rt}}\bigl(\nu^2 + (w_t^*(1 - w_t^*)\sigma_t)^2\bigr)}{4\gamma\,\sigma_t^2}\right)^{1/3}\right) \tag{2}
$$

$$
w_t^{\text{new}} = \begin{cases} 0, & w_{\text{ext},t} = 0 \quad (\text{unconditional full exit}) \\ w_t^{\text{drift}}, & |w_t^* - w_t^{\text{drift}}| \le \delta_t \quad (\text{inside Bellman deadband}) \\ \operatorname{clip}\!\bigl(w_t^{\text{drift}},\; w_t^* - \delta_t,\; w_t^* + \delta_t\bigr), & \text{otherwise (reflect to nearest wedge boundary)} \end{cases} \tag{3}
$$

subject to `C2c` `"decline_then_rise"` reset after full liquidation and `M100` dust sweep on sells.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $w_{\text{ext},t}$ | External daily strategy target weight |
| $\delta_t$ | Stress-scaled single-asset Bellman deadband half-width |
| $m_{\text{size},t}, m_{\text{band},t}$ | Law V continuous size and deadband multipliers |

## 5. Governance & Research Firewall

- **Status:** Active Candidate Preset (Primary + 4-Venue Comparison; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Gârleanu, N., & Pedersen, L. H. (2013). *Dynamic Trading with Predictable Returns and Transaction Costs*
2. Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005). *Drawdown Measure in Portfolio Optimization*
3. Component engines: `bellman-no-trade-wedge` · `asymmetric-trim-exit-and-hamilton` · `c2c-reentry-state-machine` · []

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hestia,
  author      = {{Black Candle Research}},
  title       = {Hestia: Phase 2 Preset · Daily Target Asymmetric Guard},
  institution = {Black Candle Research},
  number      = {BCR-WP-017},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/preset-daily-target-asymmetric-guard/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-016 Apollo](./preset-bellman-wedge-multi-asset.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-018 Artemis →](./preset-f104-er-semivol-asymmetric.md)
