[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/preset-bellman-spot-perp-carry.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/preset-bellman-spot-perp-carry/)

# BCR-WP-015 · Plutus

**Phase 2 Preset · Bellman Spot Perp Carry**

*Plutus — The Shadow Harvester of Neutral Yield*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-015` |
| **Designation** | **Plutus** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | 4h funding/basis snapshot (14,400 s bar width) |
| **Universe** | Cross-venue BTC/USD Spot-Long (hl_spot_7bps / kraken_pro) + Perpetual-Short (hl_perp_4p5bps) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/preset-bellman-spot-perp-carry.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/preset-bellman-spot-perp-carry/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`bellman_spot_perp_carry` packages `BellmanCarryController` (81-node Tauchen AR(1) discrete clipped-wedge optimal switching) into a strictly `shadow_only = True` Phase 2 strategy preset evaluated via `Phase2StrategyEngine.evaluate_spot_perp_carry`.

Unlike directional spot sleeves, this preset is designed to harvest positive perpetual funding rates delta-neutrally (long spot + equal-notional short perpetual) during bull and range regimes—and is the sole blueprint sleeve **exempt from BEAR/CRASH vetoes** in Gate 2 because its directional beta is hedged. However, because the Phase 4 V1 Meta-Bot wallet has spot-only accounting, `bellman_spot_perp_carry` remains **explicitly disabled in V1** (`V1_LIVE_SOURCES` `disabled_reason`: spot-only wallet cannot execute the perp short leg).

## 2. Algorithm Specification

### Composition Rule 5 (`assert_mandatory_exit_policy`)

1. `spec.shadow_only` must be `True`.
2. `spec.carry_config` must be non-null.
3. `0.0 < emergency_margin_ratio < (1.0 - spot_collateral_share)` (`0 < 0.12 < 0.35`), guaranteeing the emergency deleverage breaker triggers strictly before perpetual liquidation.

## 3. Mathematical Formulation

Binding `fee_tier.taker_rate` ($f_{\text{spot}}$) and `perp_fee_tier.taker_rate` ($f_{\text{perp}}$) at engine construction:

$$
\kappa_{\text{carry,rt}} = \bigl(\kappa_{\text{buy,spot}} + \kappa_{\text{sell,perp}}\bigr) + \bigl(\kappa_{\text{sell,spot}} + \kappa_{\text{buy,perp}}\bigr) \tag{1}
$$

$$
\tilde{D} = \operatorname{clip}\!\bigl(m + \beta P \tilde{D},\; 0,\; \kappa_{\text{carry,rt}}\bigr), \qquad S(z_t) = \operatorname{interp}\!\bigl(z_t;\; \text{grid},\; m + \beta P \tilde{D}\bigr) \tag{2}
$$

$$
w_{\text{carry},t} = \begin{cases} 0, & w_{t-1} > 0 \;\wedge\; \text{MR}_t \le 0.12 \quad (\text{EMERGENCY\_DELEVERAGE}) \\ w_{\max}^{\text{carry}}, & w_{t-1} = 0 \;\wedge\; S(z_t) > \kappa_{\text{carry,rt}} \quad (\text{OPEN\_CARRY}) \\ 0, & w_{t-1} > 0 \;\wedge\; S(z_t) < 0 \quad (\text{CLOSE\_CARRY}) \\ w_{t-1}, & \text{otherwise} \quad (\text{WAIT\_FLAT / HOLD\_CARRY\_IN\_WEDGE}) \end{cases} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $z_t$ | Observed 4h perpetual funding rate |
| $\text{MR}_t$ | Observed perpetual margin ratio |
| $S(z_t), \kappa_{\text{carry,rt}}$ | Interpolated continuation score & four-leg log switching cost |

## 5. Governance & Research Firewall

- **Status:** Shadow-Only (shadow_only = True; Venue-Comparison-Only; Explicitly Disabled in Phase 4 V1 Spot Meta-Bot; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Ackerer, D., Hugonnier, J., & Jermann, U. (2024). *Perpetual Futures Pricing*
2. He, S., et al. (2022). *Fundamentals of Perpetual Futures*
3. Cheng, I.-H., et al. (2021). *Liquidation, Leverage and Optimal Margin in Bitcoin Futures Markets*
4. Core engine: `bellman-carry-controller` · []

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026plutus,
  author      = {{Black Candle Research}},
  title       = {Plutus: Phase 2 Preset · Bellman Spot Perp Carry},
  institution = {Black Candle Research},
  number      = {BCR-WP-015},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/preset-bellman-spot-perp-carry/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-014 Athena](./meta-rotation-31-selector.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-016 Apollo →](./preset-bellman-wedge-multi-asset.md)
