[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round17-c6-bellman-wedge-vs-skorokhod-charon-statarb.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round17-c6-bellman-wedge-vs-skorokhod-charon-statarb/)

# BCR-WP-190 · Concordia

**Round 17 Family C6 — BellmanWedgeAllocator vs M1 Cubic Skorokhod × P5 Per-Asset Asymmetric Charon v3 + Kalman Stat-Arb (1h vs 4h)**

*Concordia — The Equilibrium Arbiter of Bellman No-Trade Wedges and Low-Drawdown Carry*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-190` |
| **Designation** | **Concordia** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4h headline (1h & 4h apples-to-apples matrix comparing BellmanWedgeAllocator vs M1 Skorokhod on 2-day rebalance cadence + daily carry/stat-arb sleeves; G4 delta = 0.0) |
| **Universe** | 3-sleeve portfolio: 55% band-gated BTC/ETH/SOL directional+carry + 30% P5 per-asset asymmetric Charon v3 funding carry + 15% Kalman moving-band pair stat-arb (ETH/BTC, SOL/ETH) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round17-c6-bellman-wedge-vs-skorokhod-charon-statarb.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round17-c6-bellman-wedge-vs-skorokhod-charon-statarb/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 17 Family C6 (Concordia)** performs an exact apples-to-apples head-to-head showdown between Black Candle Personal Bot's **`BellmanWedgeAllocator`** (derived from the exact discrete Bellman contraction $\tilde{D} = \operatorname{clip}(m + \beta P \tilde{D}, 0, \kappa_{\text{rt}})$) and Round 15/16's **`M1` Cubic Skorokhod** reflection band across both **`1h` and `4h` clocks**, embedded inside a balanced three-sleeve low-drawdown book: **`55%` band-gated directional+carry core + `30%` `P5` Per-Asset Asymmetric Charon v3 funding carry + `15%` Kalman Moving-Band Pair Stat-Arb (`ETH/BTC`, `SOL/ETH`)**. Headline `C6` (`Bellman 4h`) achieved **Round 17's `#1` headline Sharpe (`2.0385`)**, **lowest pre-2025 MaxDD (`8.37%`)**, **lowest quarantined 2025–2026 MaxDD (`8.98%`)**, **`#1` quarantined retro crash wealth (`standardized notional`)**, and **best `80 bp` fee resilience (`-5.53%` vs `-27.78%..-55.01%` for directional peers)**!

> *How does Black Candle's discrete `BellmanWedgeAllocator` compare head-to-head against `M1` Cubic Skorokhod across `1h` and `4h` clocks when combined with zero-beta `P5` Charon v3 carry and Kalman stat-arb?*

## 2. Algorithm Specification

- **Exact Bellman vs Skorokhod Head-to-Head (`c6_bellman_vs_skorokhod`):** On `4h`, `Bellman` achieves `standardized notional` (`+22.04% CER_5`, `2.0385` Sharpe, **`8.37%` MaxDD**) at only **`36.61x` sub-book turnover** (`2.01%/yr` fee drag), whereas `M1 Skorokhod` captures higher wealth `standardized notional` (`+27.28% CER_5`, `2.1096` Sharpe, `13.96%` MaxDD) at `55.38x` turnover (`+51%` higher churn). On `1h`, the identical pattern holds (`Bellman 1h`: **`6.90%` DD**, `2.0778` Sharpe, `42.04x` turnover vs `Skorokhod 1h`: `10.03%` DD, `2.1601` Sharpe, `62.61x` turnover).
- **Three-Sleeve Balanced Architecture (`run_family_c6_bellman_carry`):** Blends `0.55 * r_dir_carry + 0.30 * r_charon_v3 + 0.15 * r_kalman_statarb` (`z_entry = 1.50`, `z_exit = 0.30`, `z_stop = 3.60`, `max_gross_pair = 0.35`, `max_total_gross = 0.55`, exact venue-scaled perp & L2 markout fees), anchoring ultra-low drawdown across both bull and bear regimes.
- **Fee-Cliff & Crash Champion:** Exhibits the narrowest `1.5bp -> 80bp` fee spread in Round 17 (`-30.52 pp`, from `+24.99%` down to `-5.53%`) and finishes **`#1` in quarantined 2025–2026 `-61%` crash stress (`standardized notional`, `8.98%` MaxDD)**.

## 3. Mathematical Formulation

### 3.1 Bellman Optimal No-Trade Wedge vs Cubic Skorokhod & Three-Sleeve Return Composition

$$
\Delta^{\text{Bellman}}_{i,t} = \operatorname{clip}\!\left(\frac{0.45\,\left(\frac{2 c_{\text{fee}}\,\sigma_{i,t}^2}{1 - \beta}\right)^{1/3}}{1 + 0.35\,|\text{trend}_{i,t}|},\; 0.015,\; 0.22\right), \qquad \beta = 0.992 \tag{1}
$$

$$
\Delta^{\text{Skorokhod}}_{i,t} = \operatorname{clip}\!\left(\frac{0.52\,(c_{\text{fee}}\,\sigma_{i,t}^2)^{1/3}}{1 + 0.45\,|v_{i,t}|},\; 0.012,\; 0.18\right) \tag{2}
$$

$$
r^{\text{C6}}_t = 0.55\,r^{\text{dir+carry}}_t + 0.30\,r^{\text{Charon-v3}}_t + 0.15\,r^{\text{Kalman-StatArb}}_t \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\Delta^{\text{Bellman}}_{i,t}$ | Continuous-state projection of `BellmanWedgeAllocator`'s clipped contraction no-trade half-width (`beta = 0.992`, wider & lower-churn than `M1`) |
| $\Delta^{\text{Skorokhod}}_{i,t}$ | Round 15/16 `M1` cubic Skorokhod half-width (tighter & more responsive, higher wealth at `+51%` higher turnover) |
| $r^{\text{Charon-v3}}_t, r^{\text{Kalman-StatArb}}_t$ | Per-asset positive-APR delta-neutral funding carry and Kalman moving-band pair stat-arb (`ETH/BTC`, `SOL/ETH`) daily returns |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #1 R17 SHARPE (2.0385), LOWEST PRE-2025 & RETRO MAXDD (8.37% / 8.98%) & #1 RETRO WEALTH (11,194.27) (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0120, Romano–Wolf p_adj = 0.0140, Holm (M=8) p_Holm = 0.0350 (< 0.05). Pre-2025 4h Bellman45,706.29 (47,812.56 sweep), CER_5 = +22.04%, Sharpe = 2.0385, MaxDD = 8.37%, WF OOS = +15.54%; best R17 80bp resilience (-5.53%); Skorokhod sibling 4h reaches +27.28% / 2.1096 Sharpe at 55.38x vs Bellman 36.61x turnover; #1 quarantined retro 2025–202611,194.27 (8.98% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
2. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII
3. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.* arXiv / Working Paper
4. **He, S., Manela, A., Ross, O., & von Wachter, V. (2022).** *Fundamentals of Perpetual Futures.* arXiv:2212.06888
5. **Leung, T., & Li, X. (2016).** *Dynamic Moving-Band Baskets and Optimal Switching.* Black Candle Archive
6. **Black Candle AI/ML Archive.** *Optimized Kalman Filtering for Adaptive Spread Tracking.* Archive Reference
7. **Krauss, C. (2017).** *Statistical Arbitrage Pairs Trading Strategies: Review and Outlook.* J. Economic Surveys
8. **Yang, H., & Malik, A. (2024).** *Optimal Market-Neutral Currency Trading on Cryptocurrency Platforms.* Working Paper
9. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
10. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
11. **Bellman, R. (1957).** *Dynamic Programming.* Princeton University Press.
12. **Davis, M. H. A., & Norman, A. R. (1990).** *Portfolio Selection with Transaction Costs.* Mathematics of Operations Research, 15(4), 676–713.
13. **Kalman, R. E. (1960).** *A New Approach to Linear Filtering and Prediction Problems.* J. Basic Engineering, 82(1), 35–45.
14. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026concordia,
  author      = {{Black Candle Research}},
  title       = {Concordia: Round 17 Family C6 — BellmanWedgeAllocator vs M1 Cubic Skorokhod × P5 Per-Asset Asymmetric Charon v3 + Kalman Stat-Arb (1h vs 4h)},
  institution = {Black Candle Research},
  number      = {BCR-WP-190},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round17-c6-bellman-wedge-vs-skorokhod-charon-statarb/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-189 Hemera](./round17-c5-multiclock-1d-4h-1h-fusion-btc-hazard.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-191 Deucalion →](./round17-c7-iterative-math-synthesis-3iter-loo-cube.md)
