[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round13-l2-charon-81node-bellman-funding-carry.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l2-charon-81node-bellman-funding-carry/)

# BCR-WP-162 · Pactolus

**Round 13 Family L2 — 81-Node Tauchen AR(1) Charon Bellman Funding-Carry Controller & Hawkes Liquidation-Cascade Brake**

*Pactolus — The Gold-Bearing River of Zero-Beta Funding Carry*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-162` |
| **Designation** | **Pactolus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Exact 9×9 = 81-node Tauchen AR(1) Bellman DP policy + daily delta-neutral Spot-Long / Perp-Short rebalance & Hawkes cascade brake across wf_2019_2024 7-schedule mean |
| **Universe** | Real pre-2025 Hyperliquid 1h funding (BTC, ETH, SOL, AVAX, LINK, 8,783 hrs/coin, holdout_rows_parsed == 0) + 12-coin pre-2025 Kraken vaults |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round13-l2-charon-81node-bellman-funding-carry.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l2-charon-81node-bellman-funding-carry/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 12 `HL3` revealed that real pre-2025 Hyperliquid `1h` funding averaged **`18.57%–28.16%` APR** (`79.7%–96.1%` positive hours). Rather than paying that funding on directional Perp longs, **Round 13 Family L2 (Pactolus)** monetizes it via a strictly delta-neutral Spot-Long / Perp-Short carry pod (`net_beta == 0.0`) governed by an `81`-node (`9×9`) Tauchen (1986) AR(1) Bellman DP hysteresis controller and protected against basis blowouts by a Hawkes liquidation-cascade brake.

> *Can a Bellman-optimal delta-neutral Spot-Long / Perp-Short funding-carry pod net of both legs' Spot + Perp execution friction generate uncorrelated positive yield and lift the multi-pod `HYDRA-APEX` portfolio?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `min_entry_funding_apr = 0.08`, `max_carry_weight = 0.30`, `hawkes_brake_threshold = 1.65`.
- **`81`-Node Tauchen Bellman DP:** Discretizes joint funding APR ($\rho_f = 0.88$) and Spot-Perp basis dislocation ($\rho_b = 0.72$) onto a `9 × 9 = 81`-node grid with Kronecker transition matrix $P_{81} = P_f \otimes P_b$, solving exact infinite-horizon value iteration (`370` iterations) over carry actions $a \in \{0, 0.25, 0.50, 0.75, 1.00\}$ net of Spot `4/7 bp` + Perp `1.5/4.5 bp` round-trip switching costs.
- **Strict Zero-Beta & Hawkes Brake:** Enforces exact `net_beta == 0.0` on every step and throttles carry to zero when Hawkes cascade intensity exceeds `1.65` (`768` brake days, `mean_carry_weight = 0.1757`).
- **Unpruned Matrix Coverage (`88` cells):** `86 VERIFIED` (`81` pre-2025 + `5` retro) + `2 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 `81`-Node Tauchen Kronecker Bellman Equation & Delta-Neutral Invariant

$$
P_{81} = P_f(\rho_f = 0.88) \otimes P_b(\rho_b = 0.72) \in \mathbb{R}^{81 \times 81} \tag{1}
$$

$$
V(s, a_{\text{prev}}) = \max_{a \in \mathcal{A}} \left\{ a \cdot \left(r_{\text{fund}}(s) + \Delta b(s)\right) - c_{\text{RT}} \lvert a - a_{\text{prev}} \rvert - \kappa_{\text{neg}} \max(0, -r_{\text{fund}}(s)) a + \gamma \sum_{s'=1}^{81} P_{81}(s, s') V(s', a) \right\} \tag{2}
$$

$$
w_{\text{spot},t} = +w_{\text{carry},t}, \qquad w_{\text{perp},t} = -w_{\text{carry},t}, \qquad \beta_{\text{net},t} = w_{\text{spot},t} + w_{\text{perp},t} \equiv 0 \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $s = (i_f, i_b) \in \{0..8\}^2$ | `81`-node joint discretized funding APR and Spot-Perp basis state |
| $c_{\text{RT}}$ | Combined Spot (`4/7 bp`) + Perp (`1.5/4.5 bp`) switching cost generating optimal hysteresis bands |
| $\lambda^{\text{Hawkes}}_t \ge 1.65$ | Self-exciting liquidation-cascade intensity brake threshold (`768` brake days) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9741, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9871); Objective-2 NOT_QUALIFIED (1/5). Top Round 13 Primary Wealth & Sharpe Performer: Led all 8 Lucky 13 primaries in ending USD and Sharpe (0.7187 / 0.723 HL); converged 81-node Bellman DP in 370 iterations with strict net_beta == 0.0 and delivered standardized notional LOO pod lift inside HYDRA-APEX (L6).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
2. **He, S., Manela, A., Ross, O., & von Wachter, V.** *Fundamentals of Perpetual Futures.*
3. **Schmeling, M., Schrimpf, A., & Todorov, K. (2023).** *Crypto Carry (BIS Working Paper).*
4. **Kuang, K., Lu, Y., Luo, R., & Ran, C. (2026).** *Trading Cryptocurrency Perpetual Futures with Machine Learning: A Systematic Review.* (DOI: `10.5281/zenodo.19132841`)
5. **Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015).** *Hawkes Processes in Finance.* (DOI: `10.1142/s2382626615500057`)
6. **Morariu-Patrichi, M., & Pakkanen, M. S. (2021).** *State-Dependent Hawkes Processes and Their Application to Limit Order Book Modelling.* (DOI: `10.1080/14697688.2021.1983199`)
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Tauchen, G. (1986).** *Finite State Markov-Chain Approximations to Univariate and Vector Autoregressions.* Economics Letters, 20(2), 177–181 (DOI: `10.1016/0165-1765(86)90168-0`).
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
12. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pactolus,
  author      = {{Black Candle Research}},
  title       = {Pactolus: Round 13 Family L2 — 81-Node Tauchen AR(1) Charon Bellman Funding-Carry Controller \& Hawkes Liquidation-Cascade Brake},
  institution = {Black Candle Research},
  number      = {BCR-WP-162},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l2-charon-81node-bellman-funding-carry/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-161 Orthrus](./round13-l1-rvine-contagion-dy-spillover-chop-gate.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-163 Patroclus →](./round13-l3-moving-band-kalman-statarb-pod.md)
