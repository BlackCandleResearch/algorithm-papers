[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round11-h4-hydra-alloc-tyler-tailherc-wdro-adv-singlethrottle.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round11-h4-hydra-alloc-tyler-tailherc-wdro-adv-singlethrottle/)

# BCR-WP-152 · Machaon

**Round 11 Head H4 (HYDRA-ALLOC) — Chen–Wiesel–Hero Shrinkage-Tyler M-Estimator, Prior-Anchored Schur/Tail-HERC (CDaR), l2-WDRO SOCP, <= 1% ADV_20 Cap, Single-Throttle Conservation Law & 20k-Path Clayton Stress**

*Machaon — The Robust Allocator of Shrinkage-Tyler, Tail-HERC, and Single-Throttle Law*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-152` |
| **Designation** | **Machaon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 126d Shrinkage-Tyler -> Schur/Tail-HERC -> l2-WDRO SOCP (<= 1% ADV_20 cap, 7-weekday mean) + daily 20:00 UTC Single-Throttle Conservation Law + 20,000-path Clayton copula benchmark |
| **Universe** | Canonical 12-coin Kraken spot (trial-01/ + PIT-eligible trial-02/, < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + 20,000-path 12-coin Clayton copula + quarantined retro diagnostic |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round11-h4-hydra-alloc-tyler-tailherc-wdro-adv-singlethrottle.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round11-h4-hydra-alloc-tyler-tailherc-wdro-adv-singlethrottle/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Sample Pearson and Ledoit–Wolf covariances break down under heavy-tailed crypto jumps, multiplicative stacking of risk throttles over-delevers normal trends (`X4_P1`), and naive static HWM stops risk cash-lock. **Round 11 Head H4 (`HYDRA-ALLOC` / Machaon)** replaces sample covariance with a Chen–Wiesel–Hero Regularized Shrinkage-Tyler M-Estimator anchored to the BTC factor (`F_BTC`), unifies Prior-Anchored Schur/Tail-HERC (`CDaR`) with `l2`-WDRO SOCP under an ex-ante `<= 1% ADV_20` liquidity cap, enforces the **Single-Throttle Conservation Law**, and directly tests a `75d` exponential HWM recovery ratchet against static HWM on both real `2019–2024` data and `20,000` Clayton crisis paths.

> *Does Shrinkage-Tyler + Schur/Tail-HERC + Single-Throttle Conservation + `75d` decaying HWM outperform static HWM on both `2019–2024` compounding and `20,000`-path Clayton crisis survival?*

## 2. Algorithm Specification

- **Frozen New Parameters (`<= 3`):** `dd_max = 0.18`, `hwm_half_life_days = 75.0`, `gamma_schur = 0.50`.
- **Shrinkage-Tyler -> Schur/Tail-HERC -> `l2`-WDRO SOCP:** Heavy-tail-robust Tyler fixed-point covariance shrunk toward `F_BTC` factor prior, feeding Schur-complement Tail-HERC (`CDaR`) unified with `l2`-WDRO SOCP, `#41` zero-null guard, and ex-ante `w_i * AUM <= 0.01 * ADV_20,i`.
- **Single-Throttle Conservation Law:** Replaces multiplicative double-throttling with $m_{\text{tot}}(t) = \min(m_{\text{vol}}(t), m_{\text{GZ}}(t)) \cdot (1 - \kappa P_{\text{crisis}}(t))$.
- **Unpruned Matrix (`143` cells, `R11-H4-0001..0143`):** Largest R11 matrix including full `20,000`-path Clayton copula suite (`0` failed).

## 3. Mathematical Formulation

### 3.1 Regularized Shrinkage-Tyler M-Estimator & Single-Throttle Conservation Law

$$
\hat{\Sigma}^{(k+1)} = (1 - \alpha_{\text{sh}})\,\frac{d}{W}\sum_{\tau=1}^{W}\frac{r_\tau r_\tau^\top}{r_\tau^\top (\hat{\Sigma}^{(k)})^{-1} r_\tau} + \alpha_{\text{sh}}\,F_{\text{BTC}}, \qquad m_{\text{tot}}(t) = \min\!\left(m_{\text{vol}}(t),\; m_{\text{GZ}}(t)\right)\cdot\left(1 - \kappa\,P_{\text{crisis}}(t)\right) \tag{1}
$$

### 3.2 Exponential HWM Ratchet (Falsified in Bear Markets) & Ex-Ante Liquidity Cap

$$
H_t = \max\!\left(E_t,\; E_t + (H_{t-1} - E_t)\,2^{-1/75}\right), \qquad w_{i,t} \le \min\!\left(w_{\max},\; \frac{0.01\,\text{ADV}_{20,i,t}}{\text{AUM}_t}\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\hat{\Sigma}^{(k)},\, F_{\text{BTC}}$ | Chen–Wiesel–Hero Shrinkage-Tyler iterate and BTC-anchored target covariance prior |
| $m_{\text{vol}},\, m_{\text{GZ}},\, P_{\text{crisis}}$ | Volatility-target scalar, Grossman–Zhou cushion scalar, and `H1` crisis probability in Single-Throttle Law |
| $H_t,\, \text{ADV}_{20,i,t}$ | `75d` half-life decaying HWM (vs static HWM in `H4_S3`) and `20d` average daily USD volume cap (`<= 1%`) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — 99.69%–100.00% COPULA SURVIVAL & HWM-DECAY FALSIFICATION (0/6 R11 OBJ-1/OBJ-2) — Objective-1 FAIL (Holm 60d = 1.0000, RW 60d = 0.9987); Objective-2 FAIL (1/5) (52,425.09, CER_5 = -4.49%, Sharpe = 0.878, MaxDD_1m = 65.21%). Critical Scientific Discovery (Feeding Round 13 L7): On 20,000 Clayton paths (lambda_L = 0.7579), H4_P1 achieved 99.69% survival (p05 =3,735.62) vs unthrottled 88.91%, while Static HWM H4_S3 reached 100.00% copula survival (p05 = 5,508.99) AND beat 75d decaying HWM H4_P1 on real 2019–2024 by +7,519.84 (+12.56 pp CER_5, -27.40 pp DD) because fast HWM decay re-risked prematurely into 2022's prolonged bear.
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
10. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (DOI: `10.1111/jofi.12513`).
11. **Horvath, B., Issa, Z., & Muguruza, A. (2024).** *Clustering Market Regimes Using the Wasserstein Distance.* J. Comput. Finance (DOI: `10.21314/jcf.2024.005`).
12. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
13. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
14. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
15. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
16. **Chen, Y., Wiesel, A., & Hero, A. O. (2011).** *Robust Shrinkage Estimation of High-Dimensional Covariance Matrices.* IEEE Trans. Signal Process., 59(9), 4097–4107 (DOI: `10.1109/TSP.2011.2138698`).
17. **Raffinot, T. (2018).** *The Hierarchical Equal Risk Contribution Portfolio (HERC).* SSRN `3237540` (DOI: `10.2139/ssrn.3237540`).
18. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Math. Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).
19. **Clayton, D. G. (1978); Marshall, A. W., & Olkin, I. (1988).** *A Model for Association in Bivariate Life Tables / Families of Multivariate Distributions.* Biometrika, 65(1), 141–151; J. Am. Stat. Assoc., 83(403), 834–841.
20. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (DOI: `10.1017/9781108883658`, SSRN `3469961`).
21. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (DOI: `10.21314/JOR.2000.038`).
22. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026machaon,
  author      = {{Black Candle Research}},
  title       = {Machaon: Round 11 Head H4 (HYDRA-ALLOC) — Chen–Wiesel–Hero Shrinkage-Tyler M-Estimator, Prior-Anchored Schur/Tail-HERC (CDaR), l2-WDRO SOCP, <= 1% ADV_20 Cap, Single-Throttle Conservation Law \& 20k-Path Clayton Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-152},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round11-h4-hydra-alloc-tyler-tailherc-wdro-adv-singlethrottle/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-151 Ladon](./round11-h3-hydra-exit-gapfill-leungli-atropos-phoenix-quarantine.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-153 Melicertes →](./round11-h5-hydra-exec-ridgemlofi-hawkes-cj-laggedvip-capacity.md)
