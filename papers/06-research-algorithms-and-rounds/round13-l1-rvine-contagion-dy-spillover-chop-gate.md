[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round13-l1-rvine-contagion-dy-spillover-chop-gate.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l1-rvine-contagion-dy-spillover-chop-gate/)

# BCR-WP-161 · Orthrus

**Round 13 Family L1 — Causal R-Vine Contagion MST, Diebold–Yilmaz GFEVD Spillover Network & Sideways-Chop Bear-Perp Gate**

*Orthrus — The Two-Headed Watchdog of Contagion Vines and Chop Gates*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-161` |
| **Designation** | **Orthrus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Causal rolling 12-coin R-Vine Tree-1 MST + ridge-VAR(1) Diebold–Yilmaz GFEVD + Efficiency-Ratio chop gate across wf_2019_2024 7-schedule mean |
| **Universe** | 12-coin point-in-time eligible pre-2025 Kraken universe (< 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round13-l1-rvine-contagion-dy-spillover-chop-gate.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l1-rvine-contagion-dy-spillover-chop-gate/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 12's `20,000`-path Clayton copula audit exposed a sharp structural flaw in unconditioned bear hedging: during `SIDEWAYS_CHOP_24M_WHIPSAW`, `HL6_P1` fell to `50.85%` survival vs Spot-Only `68.20%`. **Round 13 Family L1 (Orthrus)** builds a strictly causal `R-Vine` Tree-1 lower-tail Maximum Spanning Tree paired with Diebold–Yilmaz (2012) Generalized Forecast Error Variance Decomposition (`GFEVD`) spillover tracking across all 12 coins to trim ONLY downstream contagion receivers and lock bear-perp shorting OFF whenever chop Efficiency Ratio falls below `0.28`.

> *Does pairing causal `R-Vine` lower-tail contagion topology and Diebold–Yilmaz directional spillover epicenters with a strict `SIDEWAYS_CHOP` bear-perp gate cure whipsaw losses while improving risk-adjusted utility?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `spillover_haircut_thresh = 0.52`, `chop_er_gate_min = 0.28`, `max_cluster_haircut = 0.45`.
- **Causal Network Topology:** Estimates pairwise lower-tail dependence $\hat{\lambda}_L(i,j)$ and Clayton $\hat{\theta}_{ij}$ strictly on `returns_window[:t]`, extracts the Tree-1 MST maximizing $\sum \hat{\lambda}_L$, and fits a causal ridge-stabilized VAR(1) to compute $H$-step GFEVD net spillover outflow.
- **Chop-Gated Bear Shorting:** Suppresses bear-perp short activation whenever causal Efficiency Ratio falls below `0.28`, slashing active short days from `559` to `161` (`182` chop-blocked steps).
- **Unpruned Matrix Coverage (`85` cells):** `83 VERIFIED` (`78` pre-2025 + `5` retro) + `2 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Causal `R-Vine` Tree-1 MST & Diebold–Yilmaz GFEVD Spillover Index

$$
\hat{\theta}_{ij} = \max\!\left(0.05,\; \frac{-\ln 2}{\ln \max(\hat{\lambda}_L(i,j), 10^{-4})}\right), \qquad T_1^\star = \arg\max_{T \in \mathcal{T}_{12}} \sum_{(i,j) \in T} \hat{\lambda}_L(i, j) \tag{1}
$$

$$
\theta_{ij}^g(H) = \frac{\sigma_{jj}^{-1} \sum_{h=0}^{H-1} (e_i^\top A_h \Sigma e_j)^2}{\sum_{h=0}^{H-1} (e_i^\top A_h \Sigma A_h^\top e_i)}, \qquad \tilde{\theta}_{ij}^g(H) = \frac{\theta_{ij}^g(H)}{\sum_{k=1}^{12} \theta_{ik}^g(H)} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\hat{\lambda}_L(i,j), \hat{\theta}_{ij}$ | Causal empirical lower-tail dependence (`mean MST = 0.8142`) and implied Clayton parameter |
| $A_h, \Sigma$ | $h$-step moving-average matrices and residual covariance of ridge-stabilized VAR(1) |
| $\tilde{\theta}_{ij}^g(H)$ | Normalized $H$-step GFEVD spillover from coin $j$ to coin $i$ (mean Total Spillover Index `0.8146`) |
| $\text{ER}_t < 0.28$ | Causal Kaufman Efficiency Ratio threshold blocking bear-perp shorting during sideways chop |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9840, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9925); Objective-2 NOT_QUALIFIED (1/5). Verified Network-Risk Mechanism: Measured strong crypto crash interconnectedness (mean R-Vine MST lambda_L = 0.8142, Diebold–Yilmaz Total Spillover Index 0.8146, top epicenter ETH/USD), executed 309 selective downstream contagion haircuts, and cut active bear-short days from 559 -> 161 (182 chop-blocked steps) while preserving liquidation immunity.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
2. **Diebold, F. X., & Yılmaz, K. (2012).** *Better to Give than to Receive: Predictive Directional Measurement of Volatility Spillovers.* (DOI: `10.1016/j.ijforecast.2011.02.006`)
3. **Diebold, F. X., & Yılmaz, K. (2011).** *On the Network Topology of Variance Decompositions: Measuring the Connectedness of Financial Firms.* (DOI: `10.21799/frbp.wp.2011.45`)
4. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
5. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
7. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
8. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
9. **Kritzman, M., Li, Y., Page, S., & Rigobon, R. (2011).** *Principal Components as a Measure of Systemic Risk.* Journal of Portfolio Management, 37(4), 112–126 (DOI: `10.3905/jpm.2011.37.4.112`).
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
12. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026orthrus,
  author      = {{Black Candle Research}},
  title       = {Orthrus: Round 13 Family L1 — Causal R-Vine Contagion MST, Diebold–Yilmaz GFEVD Spillover Network \& Sideways-Chop Bear-Perp Gate},
  institution = {Black Candle Research},
  number      = {BCR-WP-161},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l1-rvine-contagion-dy-spillover-chop-gate/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-160 Orion](./round12-hl6-hydra-hl-prime-shadow-router-copula20k.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-162 Pactolus →](./round13-l2-charon-81node-bellman-funding-carry.md)
