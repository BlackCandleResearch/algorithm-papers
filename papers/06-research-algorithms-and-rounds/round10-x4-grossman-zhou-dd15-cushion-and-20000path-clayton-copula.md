[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round10-x4-grossman-zhou-dd15-cushion-and-20000path-clayton-copula.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round10-x4-grossman-zhou-dd15-cushion-and-20000path-clayton-copula/)

# BCR-WP-146 · Epimetheus

**Round 10 Family X4 — Track D Grossman–Zhou Continuous <= 15% Drawdown-Cushion Control & 20,000-Path 10-Regime Clayton Lower-Tail Copula Crisis Stress**

*Epimetheus — The Continuous Cushion Shield Against Twenty-Thousand Cascades*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-146` |
| **Designation** | **Epimetheus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC continuous Grossman–Zhou drawdown-cushion overlay (DD_max=15%, DD_cushion=8%, m_min=0.15, 180d HWM hysteresis) + 20,000-path 910d 12-coin Marshall–Olkin Clayton copula crisis simulator |
| **Universe** | Joint XBTUSD + ETHUSD pre-2025 spot (trial-01/, < 2025-01-01T00:00:00Z) + 12-coin 20,000-path synthetic Clayton/Student-t stress (10 crisis regimes x 2,000 paths) + 3 quarantined retro cells |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round10-x4-grossman-zhou-dd15-cushion-and-20000path-clayton-copula.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round10-x4-grossman-zhou-dd15-cushion-and-20000path-clayton-copula/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Binary hard drawdown stops suffer catastrophic "cash-lock" (Zeno trap) when equity breaches a cliff, whereas unguarded portfolios suffer `15.38%` ruin (`96.02%` P95 DD) under `lambda_L > 0.70` cross-asset crash contagion. **Round 10 Family X4 (Epimetheus)** adapts Grossman & Zhou (1993) continuous drawdown-cushion control with a strictly positive recovery floor (`m_min = 0.15`) and causal `180d` HWM recovery hysteresis, and benchmarks `6` Black Candle contenders across **`20,000` adversarial `12`-coin Clayton lower-tail copula crisis paths**.

> *Does continuous Grossman–Zhou drawdown-cushion control eliminate binary cash-lock, guarantee `>= 99%` survival under `lambda_L = 0.7579` Clayton contagion across `20,000` paths, and hold realized drawdown `<= 15%`?*

## 2. Algorithm Specification

- **Grossman–Zhou Continuous Cushion (`X4_P1`):** Target ceiling `DD_max = 0.15`, linear ramp width `DD_cushion = 0.08` (`1.00x` exposure for `DD <= 7.0%`, ramping smoothly down to `m_min = 0.15`), plus causal `180d` HWM hysteresis preventing permanent cash-lock.
- **`20,000`-Path `10`-Regime Clayton Lower-Tail Copula Stress:** Marshall–Olkin Gamma frailty $V \sim \text{Gamma}(1/\theta, 1)$ with $\theta = 2.50 \implies \lambda_L = 2^{-1/\theta} = 0.7579 > 0.70$ across `10` crisis regimes x `2,000` paths x `910` days x `12` coins (`66` matrix cells across `6` contenders).
- **Unpruned Matrix (`200` cells, `R10-X4-0001..0200`):** `194` pre-2025 verified + `3` quarantined retro + `3` excluded (`0` failed).

## 3. Mathematical Formulation

### 3.1 Grossman–Zhou Continuous Drawdown-Cushion Multiplier with Positive Floor

$$
\text{DD}_t = 1 - \frac{E_t}{H_t}, \qquad m_{\text{DD}}(t) = \operatorname{clip}\!\left(\frac{\text{DD}_{\max} - \text{DD}_t}{\text{DD}_{\text{cushion}}},\; m_{\min},\; 1.0\right), \qquad (\text{DD}_{\max}=0.15,\; \text{DD}_{\text{cushion}}=0.08,\; m_{\min}=0.15) \tag{1}
$$

### 3.2 Marshall–Olkin Clayton Lower-Tail Dependence (`12`-Coin Crisis Copula)

$$
C_{\theta}(u_1,\dots,u_{12}) = \left(\sum_{j=1}^{12} u_j^{-\theta} - 11\right)^{-1/\theta}, \qquad \lambda_L = 2^{-1/\theta} = 2^{-1/2.50} = 0.7579 > 0.70 \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $E_t,\, H_t,\, \text{DD}_t$ | Portfolio equity, causal effective High-Water Mark (`180d` hysteresis), and realized drawdown at time $t$ |
| $\text{DD}_{\max},\, \text{DD}_{\text{cushion}},\, m_{\min}$ | Target drawdown ceiling (`15%`), linear ramp width (`8%`), and positive non-cash-lock exposure floor (`0.15`) |
| $\theta,\, \lambda_L$ | Clayton copula dependence parameter (`2.50`) and exact pairwise lower-tail dependence coefficient (`0.7579`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (PRE-2025 DOUBLE-THROTTLE) / VERIFIED 100.00% 20K-PATH COPULA SURVIVAL BREAKTHROUGH — Objective-1 FAIL (p_IUT = 0.9290 / 0.9425 / 0.9500, Holm M=6 = 1.0000); Objective-2 FAIL (3/5) (22,728.04, CER_5 = +7.84%, Sharpe = 0.8854, 1m MaxDD = 19.05% due to double-throttling X1_P1). Verified Discovery R10_DISC_2: Achieved 100.00% crisis survival (20,000/20,000 paths, 0.00% ruin across all 10/10 regimes, P05 =7,124.95, P95 MaxDD = 37.74%, Clayton Cascade P95 DD = 28.91%) under Marshall–Olkin Clayton lambda_L = 0.7579 vs NO_GUARD 84.62% (P95 DD = 96.02%), beat Binary DD Stop by standardized notional (+6.65 pp CER_5), and held quarantined 2025–2026 DD to 14.97% <= 15.00%.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (DOI: `10.1007/s10107-017-1172-1`).
2. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* BCR Validation & Microstructure Monograph (`HRP-VALIDATION-LOCAL`).
3. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (DOI: `10.3905/jpm.2004.110`).
4. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (DOI: `10.1093/rfs/hhm075`).
5. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (DOI: `10.1016/S0378-4266(02)00283-2`).
6. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (DOI: `10.1142/S0219024905002767`).
7. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (DOI: `10.1016/j.insmatheco.2013.10.006`).
8. **Dissmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* Comput. Stat. Data Anal., 59, 52–69 (DOI: `10.1016/j.csda.2012.08.010`).
9. **Tadi, M., & Witzany, J. (2023).** *Copula-Based Trading of Cointegrated Cryptocurrency Pairs.* Preprint (`arXiv:2305.06961`).
10. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII, LNM 986, 227–239 (DOI: `10.1007/BFb0068318`).
11. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (DOI: `10.1093/jjfinec/nbh001`).
12. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in Volatility.* Rev. Econ. Stat., 89(4), 701–720 (DOI: `10.1162/rest.89.4.701`).
13. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (DOI: `10.1111/jofi.12513`).
14. **Gatheral, J., Jaisson, T., & Rosenbaum, M. (2018).** *Volatility is rough.* Quant. Finance, 18(6), 933–949 (DOI: `10.1080/14697688.2017.1393551`).
15. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* NeurIPS 2021 (`arXiv:2106.00170`).
16. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* Ann. Stat., 51(2), 816–845 (DOI: `10.1214/23-AOS2276`).
17. **Zarei et al. (2026).** *Conformal Risk Certificates for Portfolio Optimization.* Preprint (`arXiv:2611.14699`).
18. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (DOI: `10.1080/1350486X.2018.1434009`).
19. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (DOI: `10.1214/23-STS894`).
20. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
21. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
22. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
23. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
24. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Math. Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).
25. **Clayton, D. G. (1978); Marshall, A. W., & Olkin, I. (1988).** *A Model for Association in Bivariate Life Tables / Families of Multivariate Distributions.* Biometrika, 65(1), 141–151; J. Am. Stat. Assoc., 83(403), 834–841.
26. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (DOI: `10.1017/9781108883658`, SSRN `3469961`).
27. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (DOI: `10.21314/JOR.2000.038`).
28. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (DOI: `10.1086/296071`).
29. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
30. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026epimetheus,
  author      = {{Black Candle Research}},
  title       = {Epimetheus: Round 10 Family X4 — Track D Grossman–Zhou Continuous <= 15% Drawdown-Cushion Control \& 20,000-Path 10-Regime Clayton Lower-Tail Copula Crisis Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-146},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round10-x4-grossman-zhou-dd15-cushion-and-20000path-clayton-copula/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-145 Dioscuri](./round10-x3-ethbtc-relstrength-core-and-12coin-dispersion.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-147 Galatea →](./round10-x5-l2-queue-impact-and-kraken-vip-aum-capacity.md)
