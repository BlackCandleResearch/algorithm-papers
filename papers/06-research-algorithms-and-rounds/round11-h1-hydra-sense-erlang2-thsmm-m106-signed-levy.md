[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round11-h1-hydra-sense-erlang2-thsmm-m106-signed-levy.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round11-h1-hydra-sense-erlang2-thsmm-m106-signed-levy/)

# BCR-WP-149 · Iapetus

**Round 11 Head H1 (HYDRA-SENSE) — Erlang-2 Phase-Type Student-t HSMM, M106 Retained-Shock BOCPD, 1h RS^-/RV, Direction-Signed Level-2 Lévy Area & Gneiting Calibration**

*Iapetus — The Piercing Regime Titan of Phase-Type Sensing and Signed Levy Area*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-149` |
| **Designation** | **Iapetus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Native 4-clock 1m/1h/4h/1d MultiClockPanel (bar.close_ts <= t, Future-Poison exact-zero invariant) + 168h Hansen intraday/weekly periodicity + daily 20:00 UTC 7-weekday schedule mean |
| **Universe** | Canonical 12-coin Kraken spot (trial-01/ + PIT-eligible trial-02/, strictly < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + quarantined 2025–2026 retro diagnostic |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round11-h1-hydra-sense-erlang2-thsmm-m106-signed-levy.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round11-h1-hydra-sense-erlang2-thsmm-m106-signed-levy/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Memoryless Gaussian HMMs underestimate crypto regime persistence and fat tails, while raw Level-2 Lévy Area suffers exact parity blindness ($A(-X, -Y) = +A(X, Y)$), making synchronized crashes look identical to synchronized rallies. **Round 11 Head H1 (`HYDRA-SENSE` / Iapetus)** replaces both with an $O(K^2)$ Erlang-2 Phase-Type Student-t HSMM (`Early -> Mature` sub-phases with hard `Crisis < Bear < Chop < Bull` ordering), M106 Retained-Shock BOCPD, `1h` downside semivariance (`RS^-/RV`) and Parkinson `VoV`, Direction-Signed Level-2 Lévy Area, `168h` Hansen periodicity, and Correlation-Tempered Log-Odds Pooling validated under Gneiting strictly proper scoring rules.

> *Does replacing memoryless Gaussian HMMs and unsigned Lévy Area with an Erlang-2 Student-t HSMM + M106 BOCPD + Direction-Signed Lévy Area improve strictly proper crisis calibration (`Brier`, `Log-Loss`, `ECE`) and cure mirror-path sign blindness?*

## 2. Algorithm Specification

- **Frozen New Parameters (`<= 3`):** `nu_student_t = 4.0`, `levy_decay_lambda = 0.08`, `m106_shock_z = 2.5`.
- **Erlang-2 Phase-Type Student-t HSMM (`O(K^2)`):** Splits each regime (`Crisis, Bear, Chop, Bull`) into `Early -> Mature` sub-phases for non-geometric dwell times with heavy-tailed Student-t (`nu=4.0`) emissions and enforced monotone ordering.
- **M106 Retained-Shock BOCPD & Signed-LA:** Retained-shock run-length recursion ($\theta \in \{0, 0.5, 1\}$) paired with Direction-Signed Level-2 Lévy Area curing $A(-X,-Y)=+A(X,Y)$ parity blindness.
- **Correlation-Tempered Log-Odds Pooling & Gneiting Validation:** Scales pooled sensor log-odds by $1/T_{\text{eff}}(t)$ (discounted by cross-sensor correlation) and evaluates Brier, Log-Loss, and ECE.
- **Unpruned Matrix (`87` cells, `R11-H1-0001..0087`):** `611/611` global R11 reconciliation (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Direction-Signed Level-2 Lévy Area (Curing Parity Blindness)

$$
A_t(X, Y) = \frac{1}{2} \sum_{\tau \le t} e^{-\lambda(t-\tau)}\!\left(X_{\tau-1}\,\Delta Y_\tau - Y_{\tau-1}\,\Delta X_\tau\right), \qquad \text{SignedLA}_t = \operatorname{sign}\!\left(\Delta X_t + \Delta Y_t\right) \cdot A_t(X, Y) \tag{1}
$$

### 3.2 Correlation-Tempered Log-Odds Regime Pooling

$$
\text{logit}\, P_{\text{crisis}}(t) = \frac{1}{T_{\text{eff}}(t)} \sum_{m=1}^{M_s} \omega_m\,\text{logit}\, p_{m,\text{crisis}}(t), \qquad T_{\text{eff}}(t) = 1 + (M_s - 1)\,\bar{\rho}_{\text{sensors},t} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\lambda,\, \text{SignedLA}_t$ | Exponential Lévy decay (`0.08`) and direction-signed lead-lag area distinguishing crash vs rally cascades |
| $\nu,\, \theta$ | Student-t degrees of freedom (`4.0`) in Erlang-2 HSMM and M106 retained-shock weight ($\{0, 0.5, 1\}$) |
| $T_{\text{eff}}(t),\, \bar{\rho}_{\text{sensors},t}$ | Effective correlation-tempering temperature preventing double-counting across correlated crisis sensors |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — PROPER-SCORING & SIGNED-LEVY VERIFIED (0/6 R11 OBJ-1/OBJ-2) — Objective-1 FAIL (Holm 60d = 1.0000, RW 60d = 0.9987); Objective-2 FAIL (3/5). Verified Mechanism Proof: Beat Gaussian HMM H1_S4 on BOTH Gneiting strictly proper scoring rules (Brier 0.0746 vs 0.0811, +0.00645; LogLoss 0.2620 vs 0.2913, +0.02925; ECE = 0.0235) and cured unsigned Lévy Area parity blindness (Signed-LA mirror-path gap 7.2168 vs 0.00e+00).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Adams, R. P., & MacKay, D. J. C. (2007).** *Bayesian Online Changepoint Detection.* Preprint (`arXiv:0710.3742`).
2. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.* J. R. Stat. Soc. B, 69(2), 243–268 (DOI: `10.1111/j.1467-9868.2007.00587.x`).
3. **Dimitriadis, T., Gneiting, T., & Jordan, A. I. (2021).** *Stable Reliability Diagrams for Probabilistic Classifiers.* PNAS (`arXiv:2008.03033`).
4. **Hansen, P. R., Kim, C., & Kimbrough, W. (2022).** *Periodicity in Cryptocurrency Volatility and Liquidity.* J. Financ. Econom., 22(1), 224–251 (DOI: `10.1093/jjfinec/nbac034`).
5. **Fodra, P., & Pham, H. (2015).** *Semi-Markov Model for Market Microstructure.* Appl. Math. Finance, 22(3), 261–295 (DOI: `10.1080/1350486x.2015.1037963`).
6. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (DOI: `10.1093/jjfinec/nbh001`).
7. **Wood, K., Roberts, S., & Zohren, S. (2021).** *Slow Momentum with Fast Reversion: A Trading Strategy Using Deep Learning and Changepoint Detection.* J. Financ. Data Sci. (`arXiv:2105.13727`).
8. **Morbelli, G., Karbach, S., & Derk, M. (2026).** *Signature-Based Optimal Execution for Statistical Arbitrage.* Preprint (`arXiv:2606.31387`).
9. **Horvath, B., Issa, Z., & Muguruza, A. (2024).** *Clustering Market Regimes Using the Wasserstein Distance.* J. Comput. Finance (DOI: `10.21314/jcf.2024.005`).
10. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
11. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
12. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
13. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
14. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Rev. Econ. Stat., 97(3), 683–697 (DOI: `10.1162/REST_a_00503`).
15. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (DOI: `10.1086/296071`).
16. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026iapetus,
  author      = {{Black Candle Research}},
  title       = {Iapetus: Round 11 Head H1 (HYDRA-SENSE) — Erlang-2 Phase-Type Student-t HSMM, M106 Retained-Shock BOCPD, 1h RS^-/RV, Direction-Signed Level-2 Lévy Area \& Gneiting Calibration},
  institution = {Black Candle Research},
  number      = {BCR-WP-149},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round11-h1-hydra-sense-erlang2-thsmm-m106-signed-levy/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-148 Hecatoncheires](./round10-x6-multi-champion-shadow-daemon-parity-and-7blocker-dossier.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-150 Meleager →](./round11-h2-hydra-alpha-asymmetric-1h4h1d-gp-capmr-dualcash.md)
