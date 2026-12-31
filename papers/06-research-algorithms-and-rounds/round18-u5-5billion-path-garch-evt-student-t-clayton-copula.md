[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round18-u5-5billion-path-garch-evt-student-t-clayton-copula.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round18-u5-5billion-path-garch-evt-student-t-clayton-copula/)

# BCR-WP-197 · Eurybia

**Round 18 Stage 7 — 5.02-Billion-Path Adaptive Multi-Horizon GARCH(1,1)-EVT + Multivariate Student-t & Clayton Lower-Tail Crash Copula Engine**

*Eurybia — The Sovereign Sea-Goddess of Five-Billion-Path Storm Extremes and Lower-Tail Copulas*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-197` |
| **Designation** | **Eurybia** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily GARCH(1,1) volatility recursion across multi-horizon stress windows (365d, 730d, 1095d, 1825d) |
| **Universe** | 4 target portfolios calibrated to pre-2025 empirical moments: HYDRA_ULTRA_12H_META (2-pod composite), C7_12H_3PHASE_ENSEMBLE, C7_4h, and C7_ALL_12_12h_p0 |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round18-u5-5billion-path-garch-evt-student-t-clayton-copula.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round18-u5-5billion-path-garch-evt-student-t-clayton-copula/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 18 Stage 7 (`U5`, Eurybia)** replaces 100k-path stress tests with an adaptive, RAM-bounded **`5,020,000,000`-path (`5.02` billion) multi-horizon GARCH(1,1)-EVT + Multivariate Student-$t$ & Clayton lower-tail crash copula Monte Carlo engine** spanning 14 CPU workers across `23.54` hours (`4` base `5,000,000`-path runs + `500` progressive `10,000,000`-path waves across `1Y`, `2Y`, `3Y`, and `5Y` horizons with `df_t in {3.5, 4.0, 4.5, 5.5}` and Clayton `theta in {1.5, 2.0, 2.5, 3.5}`).

> *At the `99.9th` extreme-tail percentile across five billion volatility-clustered, heavy-tailed co-crash paths, which Black Candle architectures remain structurally ruin-proof (`DD < 35%` and `DD < 50%`) over 1-to-5-year horizons?*

## 2. Algorithm Specification

- **Cholesky Student-$t$ + Clayton Lower-Tail Co-Crash Mixture (`_mc_copula_worker`):** Draws unit-variance multivariate Student-$t$ shocks via $\chi^2_{\nu}$ scaling (`scale_t = sqrt(max(df - 2, 0.5) / chi)`), overlays shared Clayton gamma lower-tail co-crash clustering (`u_shared ~ Gamma(1/theta, 1)`, triggering bounded `-0.35|eps|` downside amplification on ~`0.5%` crisis days), and propagates conditional portfolio variance via conservative `GARCH(1,1)` (`alpha = 0.08`, `beta = 0.88`, `omega = p_var * 0.04`, clipped to `[0.25 p_var, 6.0 p_var]`).
- **Exact Counters + Reservoir Extreme Quantiles:** Processes `10,000`-path vectorized batches per worker across `4 x workers = 56` chunks per call, maintaining exact integer counters for `DD < 50%`, `DD < 35%`, `DD < 25%`, `Eq > 1.0`, and `worst_max_dd`, plus a reservoir subsample (`~250k` draws per `10M` wave) for stable `P99` and `P99.9` drawdown estimates.
- **Honest Multi-Horizon Divergence:** `C7_12H_3PHASE_ENSEMBLE` remains virtually impenetrable even over 2-year `df = 4.0` waves (`100.0000%` `<35%` DD, `P99.9 DD ~ 15.1%`), and `HYDRA_ULTRA_12H_META` holds `99.997%` `<35%` DD over 1-year `df = 3.5` waves (`P(1Y>0) = 96.94%`). Conversely, unblended `C7_4h` over 3-year horizons degrades to `78.23%` `<35%` DD (`P99.9 DD ~ 68.2%`), and 5-year `C7_ALL_12_12h_p0` exhibits `25.07%` `P(5Y>0)` due to higher volatility drag — confirming the protective necessity of phase-averaged multi-clock blending.

## 3. Mathematical Formulation

### 3.1 Multivariate Student-$t$ / Clayton Co-Crash GARCH(1,1) Recursion

$$
\boldsymbol{\varepsilon}_t = \sqrt{\frac{\nu - 2}{\chi_t}}\mathbf{L}\mathbf{z}_t - \mathbf{1}(u_t < 0.005)\min\!\left(0.35|\tilde{\boldsymbol{\varepsilon}}_t|,\,1.5\sigma_0\right), \qquad \chi_t \sim \chi^2_\nu,\; u_t \sim \operatorname{Gamma}(\theta^{-1}, 1) \tag{1}
$$

$$
r_t = \operatorname{clip}\!\left(\mu_p + \frac{\mathbf{w}^\top \boldsymbol{\varepsilon}_t}{\sigma_0}\sqrt{h_t},\, -0.45,\, 0.80\right), \qquad h_{t+1} = \operatorname{clip}\!\left(\omega + 0.08(r_t - \mu_p)^2 + 0.88\,h_t,\, 0.25\sigma_0^2,\, 6.0\sigma_0^2\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathbf{L}, \sigma_0^2$ | Cholesky factor of empirical pre-2025 covariance $\hat{\Sigma} + 10^{-10}\mathbf{I}$ and baseline portfolio variance $\mathbf{w}^\top\hat{\Sigma}\mathbf{w}$ |
| $\nu, \theta$ | Student-$t$ tail degrees of freedom (`3.5..5.5`) and Clayton lower-tail dependence parameter (`1.5..3.5`) |
| $h_t, \omega$ | GARCH(1,1) conditional daily variance with $\omega = \max(0.04\,\sigma_0^2, 10^{-8})$ |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — 5.02 BILLION EXTREME-TAIL STRESS PATHS COMPLETED (LIVE_ENABLED = False, ORDER_ROUTING_MODE = SHADOW_PAPER_ONLY) — C7_12H_3PHASE_ENSEMBLE achieves 100.0000% survival (DD<50%, DD<35%, DD<25% on 5M 1Y; 100.0000% DD<35% across 125 x 10M 2Y waves, P99.9 DD 13.63% / 15.17%); HYDRA_ULTRA_12H_META achieves 99.99984% 1Y survival (DD<50%, 99.956% DD<35%, P99.9 DD 32.58% base & ~25.6% at df=3.5); honest multi-year stress exposes 3Y C7_4h P99.9 DD ~68.0% and 5Y C7_ALL_12_12h_p0 P(5Y>0) ~25.1%.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
2. **Chen, Y., et al. (2024).** *Price Dynamics, Volatility, and Jumps in Bitcoin Options.*
3. **Barndorff-Nielsen, O. E., Hansen, P. R., Lunde, A., & Shephard, N. (2011).** *Multivariate Realised Kernels: Consistent Positive Semi-Definite Estimators of the Covariation of Equity Prices with Noise and Non-Synchronous Trading.*
4. **Oliveira, D. C., Guzman, G., & Firoozye, N. (2025).** *(Non-Parametric) Bootstrap Robust Optimization for Portfolios and Trading Strategies.* (DOI: `10.48550/arXiv.2510.12725`)
5. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Statistical Science (DOI: `10.1214/23-STS894`)
6. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
7. **Bollerslev, T. (1986).** *Generalized Autoregressive Conditional Heteroskedasticity.* Journal of Econometrics, 31(3), 307–327 (DOI: `10.1016/0304-4076(86)90063-1`).
8. **McNeil, A. J., & Frey, R. (2000).** *Estimation of Tail-Related Risk Measures for Heteroscedastic Financial Time Series: An Extreme Value Approach.* Journal of Empirical Finance, 7(3–4), 271–300.
9. **Clayton, D. G. (1978).** *A Model for Association in Bivariate Life Tables and Its Application in Epidemiological Studies of Familial Tendency in Chronic Disease Incidence.* Biometrika, 65(1), 141–151.
10. **McNeil, A. J., Frey, R., & Embrechts, P. (2015).** *Quantitative Risk Management: Concepts, Techniques and Tools.* Revised ed., Princeton University Press.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026eurybia,
  author      = {{Black Candle Research}},
  title       = {Eurybia: Round 18 Stage 7 — 5.02-Billion-Path Adaptive Multi-Horizon GARCH(1,1)-EVT + Multivariate Student-t \& Clayton Lower-Tail Crash Copula Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-197},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round18-u5-5billion-path-garch-evt-student-t-clayton-copula/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-196 Astraea](./round18-u4-exhaustive-cpcv-6221-and-romano-wolf-spa-5000.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-198 Vesta →](./round18-u6-9m-1m-intraday-stopgap-audit-and-hydra-ultra-12h-stdlib.md)
