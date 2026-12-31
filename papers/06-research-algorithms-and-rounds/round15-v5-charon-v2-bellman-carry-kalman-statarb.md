[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round15-v5-charon-v2-bellman-carry-kalman-statarb.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round15-v5-charon-v2-bellman-carry-kalman-statarb/)

# BCR-WP-173 · Midas

**Round 15 Family V5 — L2 Charon v2 (81-Node Bellman + Hawkes) + L3 Kalman Moving-Band Stat-Arb v2**

*Midas — The Zero-Beta Alchemist of Funding Carry and Kalman Spreads*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-173` |
| **Designation** | **Midas** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC strictly causal funding-carry & pairs-spread rebalance (schedule-invariant across Mon–Sun; net_beta = 0.0, G4 delta = 0.0) |
| **Universe** | Delta-neutral BTC Spot-Long / Perp-Short carry + dollar-neutral ETH/BTC and SOL/ETH perpetual pairs on pre-2025 sealed vaults; quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round15-v5-charon-v2-bellman-carry-kalman-statarb.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round15-v5-charon-v2-bellman-carry-kalman-statarb/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Directional trend strategies inevitably sit flat or draw down during multi-year crypto winters. Round 13's `L2` (`Pactolus`) proved that `81`-node Tauchen AR(1) Charon Bellman funding carry adds orthogonal lift, while `L3` (`Patroclus`) exposed two-leg fee drag at high retail fees. **Round 15 Family V5 (Midas)** blends `60%` **L2 Charon v2** (delta-neutral Spot-Long / Perp-Short carry with Hawkes cascade brake and `min_entry_funding_apr = 0.07`) with `40%` **L3 Kalman Moving-Band Stat-Arb v2** (`ETH/BTC` and `SOL/ETH`, `z_entry = 1.60`, `z_exit = 0.35`, `z_stop = 3.80`) priced across all four fee schedules.

> *Does a zero-beta 60/40 blend of Bellman funding carry and Kalman moving-band stat-arb unlock positive Sharpe on Hyperliquid (`1.5–4 bp`) while acting as an uncorrelated drawdown stabilizer during severe bear markets?*

## 2. Algorithm Specification

- **60% Sleeve — L2 Charon v2 (`net_beta = 0.0`):** Solves the 81-node Bellman DP funding-carry controller (`min_entry_funding_apr = 0.07`, `max_carry_weight = 0.55`, `hawkes_brake_threshold = 1.65`, `round_trip_cost_bps = max(3.0, 2 * fee_bps)`) over strictly causal daily funding rates (`carry_final_usd = standardized notional` at `4 bp`, `standardized notional` at `1.5 bp`).
- **40% Sleeve — L3 Kalman Moving-Band Stat-Arb v2:** Runs causal online Kalman hedge-ratio tracking and moving-band thresholds (`z_entry = 1.60`, `z_exit = 0.35`, `z_stop = 3.80`, `max_gross_pair_weight = 0.30`, `max_total_gross_weight = 0.50`) on `ETH/BTC` and `SOL/ETH` (`statarb_final_usd = standardized notional` at `4 bp`, `standardized notional` in quarantined 2025–2026).
- **Sharp Fee-Schedule Threshold Proof:** Under `kraken_80bp` taker fees, two-leg turnover destroys the pod (`standardized notional`, `Sharpe = -3.2050`, `23.74%` DD), whereas Hyperliquid `4 bp` (`Sharpe = 1.1367`, `1.77%` DD) and `1.5 bp` (`Sharpe = 1.2907`, `1.71%` DD) unlock institutional market-neutral performance.

## 3. Mathematical Formulation

### 3.1 Zero-Beta 60/40 Charon Bellman Carry + Kalman Moving-Band Stat-Arb Return Law

$$
r_t^{\text{V5}} = 0.60 \cdot r_t^{\text{Charon}}(f_t, w_t^{\text{carry}}, c_{\text{rt}}) + 0.40 \cdot r_t^{\text{Kalman-SA}}(z_t, \beta_t^{\text{KF}}, c_{\text{1w}}), \qquad \beta_{\text{net}}^{\text{V5}} \equiv 0 \tag{1}
$$

$$
V(s, f) = \max_{a \in \{0, 1\}} \left\{ a \cdot (f - \text{hold\_cost}) - c_{\text{rt}} |a - s| + \gamma \sum_{f'} P(f' \mid f) V(a, f') \right\} \cdot \mathbf{1}\{\lambda_t^{\text{Hawkes}} < 1.65\} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $r_t^{\text{Charon}}, r_t^{\text{Kalman-SA}}$ | Daily net returns of the `81`-node Bellman carry sleeve (`60%`) and `ETH/BTC`+`SOL/ETH` Kalman moving-band stat-arb sleeve (`40%`) |
| $\lambda_t^{\text{Hawkes}} < 1.65$ | Self-exciting crash-cascade intensity brake preventing carry liquidation squeezes |
| $c_{\text{rt}} = \max(3.0, 2 \cdot \text{fee\_bps})$ | Fee-schedule-sensitive round-trip carry cost exposing the `80 bp` vs `1.5–4 bp` viability boundary |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — ZERO-BETA CRISIS STABILIZER & POD 3 ANCHOR OF V8 (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0735, Romano–Wolf p_adj = 0.0735, Holm (M=8) p_Holm = 0.0810. Achieved Round 15's lowest drawdown and #1 quarantined 2025–2026 crash Sharpe — anchoring V8 HYDRA-META v2 at 43.47% mean weight (49.36% during the 2025–2026 crash).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Schmeling, M., Schrimpf, A., & Todorov, K. (2023).** *Crypto Carry (BIS Working Paper).*
2. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
3. **He, S., Manela, A., Ross, O., & von Wachter, V.** *Fundamentals of Perpetual Futures.*
4. **Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015).** *Hawkes Processes in Finance.* Mark. Microstruct. Liq., 1(1), 1550005
5. **Johansson, K., Schmelzer, T., & Boyd, S.** *Finding Moving-Band Statistical Arbitrages via Convex-Concave Optimization.*
6. **Johansson, K., Schmelzer, T., & Boyd, S.** *A Markowitz Approach to Managing a Dynamic Basket of Moving-Band Statistical Arbitrages.*
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
12. **Tauchen, G. (1986).** *Finite State Markov-Chain Approximations to Univariate and Vector Autoregressions.* Economics Letters, 20(2), 177–181.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026midas,
  author      = {{Black Candle Research}},
  title       = {Midas: Round 15 Family V5 — L2 Charon v2 (81-Node Bellman + Hawkes) + L3 Kalman Moving-Band Stat-Arb v2},
  institution = {Black Candle Research},
  number      = {BCR-WP-173},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round15-v5-charon-v2-bellman-carry-kalman-statarb/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-172 Tydeus](./round15-v4-h2-v2-multitf-trend-h3-stops-l7-hwm.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-174 Bellona →](./round15-v6-hl4-bear-perp-hedge-l1-chop-m4-vol-skew.md)
