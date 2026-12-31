[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/preset-bellman-wedge-multi-asset.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/preset-bellman-wedge-multi-asset/)

# BCR-WP-016 · Apollo

**Phase 2 Preset · Bellman Wedge Multi Asset**

*Apollo — The Six-Stringed Multi-Asset Harmonizer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-016` |
| **Designation** | **Apollo** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | 4h aligned cross-asset completed UTC candles (14,400 s bar width) |
| **Universe** | SIX_MAJOR_UNIVERSE: ("BTC/USD", "ETH/USD", "XRP/USD", "LINK/USD", "ADA/USD", "SOL/USD") |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/preset-bellman-wedge-multi-asset.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/preset-bellman-wedge-multi-asset/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`bellman_wedge_multi_asset` extends single-asset Bitcoin trend following to a six-major liquid crypto portfolio (`BTC, ETH, XRP, LINK, ADA, SOL`) while preventing altcoin bear-market drawdown blowups (`< 40%` MaxDD target) and fee-driven rebalancing churn.

It composes three verified engines in `Phase2StrategyEngine.evaluate_multi_asset_panel`:

1. **`CausalRegimeModulator`** driven by anchor asset 0 (`BTC/USD`) to produce continuous stress multipliers `(size_mult, deadband_mult, stop_width_mult, passive_ttl_mult)`.
2. **`BellmanWedgeAllocator`** computing 30-day ridge-regularized (`lambda = 0.15`) crowding-adjusted risk-parity targets scaled to `target_portfolio_vol = 0.22` (`max_single_weight = 0.45`, `max_total_weight = 1.00 * size_mult`), reflected onto HJB cube-root no-trade bands dilated by `deadband_mult`.
3. **Per-Symbol `MicrostructureExecutionRouter`** routing each surviving asset rebalance (`|dw| >= 1e-6`, clearing per-asset `ordermin` and `costmin`, with `sweep_dust=True` when targeting zero).

## 2. Algorithm Specification

### Composition & Venue Emergency Floor Invariants

- **Composition Rule 4 (`assert_mandatory_exit_policy`):** Rejects `target_portfolio_vol > 0.25` without an active `CausalRegimeModulator`.
- **Nested Venue Emergency Floor (`paper/`):** In multi-venue paper comparison runs, nested Bellman positions carry an independent paper-only emergency floor protecting positions if the panel feed stalls.

## 3. Mathematical Formulation

At completed panel bar $t$ with BTC anchor stress multipliers $(m_{\text{size},t}, m_{\text{band},t})$ and taker log switching cost $\kappa_{\text{rt}}$:

$$
\delta_{a,t}^{\text{eff}} = m_{\text{band},t} \cdot \min\!\left(0.45,\; \left(\frac{3\,\kappa_{\text{rt}}\bigl(\nu_{a,t}^2 + (w_{a,t}^*(1-w_{a,t}^*)\sigma_{a,t})^2\bigr)}{4\gamma\,\sigma_{a,t}^2}\right)^{1/3}\right) \tag{1}
$$

$$
w_{a,t}^{\text{target}} = \operatorname{reflect}\!\left(w_{a,t}^{\text{drift}},\;\; m_{\text{size},t}\,w_{a,t}^{\text{unc},*} \pm \delta_{a,t}^{\text{eff}}\right), \qquad \sum_{a=1}^{6} w_{a,t}^{\text{target}} \le m_{\text{size},t} \cdot 1.00, \qquad w_{a,t}^{\text{target}} \le 0.45 \tag{2}
$$

where $w_{a,t}^*$ satisfies the ridge-shrunk portfolio variance constraint $\sqrt{(w^*)^\top \Sigma_{\text{reg},t} w^*} \le 0.22$.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $m_{\text{size},t}, m_{\text{band},t}$ | BTC-anchored Law V size & deadband multipliers |
| $\delta_{a,t}^{\text{eff}}$ | Stress-dilated Bellman no-trade half-width for asset $a$ |
| $w_{a,t}^{\text{drift}}, w_{a,t}^{\text{target}}$ | Pre-trade drifted weight and post-reflection target weight |

## 5. Governance & Research Firewall

- **Status:** Active Venue-Comparison-Only Preset (30-account Phase 2 venue cohort; NOT enrolled on single-asset Primary; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Gârleanu, N., & Pedersen, L. H. (2013). *Dynamic Trading with Predictable Returns and Transaction Costs*
2. Garlappi, L., Uppal, R., & Wang, T. (2007). *Portfolio Selection with Parameter and Model Uncertainty*
3. Component engines: `bellman-no-trade-wedge` · `causal-regime-modulator` · `microstructure-router-and-hawkes`

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026apollo,
  author      = {{Black Candle Research}},
  title       = {Apollo: Phase 2 Preset · Bellman Wedge Multi Asset},
  institution = {Black Candle Research},
  number      = {BCR-WP-016},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/preset-bellman-wedge-multi-asset/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-015 Plutus](./preset-bellman-spot-perp-carry.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-017 Hestia →](./preset-daily-target-asymmetric-guard.md)
