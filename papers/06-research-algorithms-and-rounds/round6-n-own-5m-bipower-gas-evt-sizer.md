[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Brontes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round6-n-own-5m-bipower-gas-evt-sizer/)

# BCR-WP-118 · Brontes

**Round 6 Family N — Own-Market 5m Bipower-Variation + Student-t GAS + EVT GPD Volatility Sizer**

*Brontes — The High-Frequency Storm-Tail Gauge*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-118` |
| **Designation** | **Brontes** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 5m (300 s) own-market intraday jump features & 1h Student-t GAS(1,1) evaluated on 4h decision origins; Stage-2 volatility sizing over 4h/weekly netted sleeves |
| **Universe** | Strictly own-market XBTUSD (primary Stage-1 gate; zero ETH → BTC cross-asset predictors) and frozen ETHUSD replication |
| **Formal Equations** | 8 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Brontes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round6-n-own-5m-bipower-gas-evt-sizer/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 5 Family G (`R5_DISC_3`) discovered that cross-asset `ETH -> BTC` jump predictors degraded out-of-sample variance forecasts relative to a strictly **own-market** `5m` Bipower + Student-$`t`$ GAS specification (`G_M0D`, QLIKE `0.392014` vs `G_M1` `0.393450`). Round 6 Family N formally pre-registered that strictly own-market architecture, stripped out all cross-asset predictors, added a Hosking–Wallis PWM Generalized Pareto (EVT GPD) extreme-tail shock uplift, and bound Stage-2 economic deployment behind an unforgiving Stage-1 forecast gate (`GATE_N_OWN_TAIL_VOL`):

> *Does a strictly own-market `5m` Bipower-Variation + Heavy-Tail Student-$`t`$ `GAS(1,1)` + EVT GPD variance model (`N_M1`) decisively beat P150's native `RV60`, own-market `EWMA94`, AND linear `5m` `HAR-CJ` on both overall QLIKE and top-10% crash-tail QLIKE — and if so, does replacing lagging `RV60` with `N_M1` improve net `CER_5` across the 4-sleeve netted book?*

## 2. Algorithm Specification

- **Stage-1 Own-Market `5m` Intraday Jump Decomposition (Zero Cross-Asset Terms):**
- On strictly adjacent `300 s` own-market log-returns $`r_j`$ over rolling windows $`W \in \{1\text{d}, 7\text{d}, 30\text{d}\}`$ (`288`, `2,016`, `8,640` 5m slots), compute realized variance $`RV_t`$, Barndorff-Nielsen & Shephard Bipower variation $`BV_t`$, negative realized semivariance $`RS_t^-`$, signed negative jump $`J_t^- = \max(RS_t^- - 0.5\,BV_t, 0)`$, signed positive jump $`J_t^+`$, and total jump $`J_t = \max(RV_t - BV_t, 0)`$.
- **Heavy-Tail Student-$`t`$ `GAS(1,1)` (`1h` Grid, Strictly `< fold_start` MLE):**
- Fit $`(\omega, \phi, \kappa, \nu)`$ strictly before each expanding walk-forward fold boundary (`nu in [3, 30]`, `phi in [0.85, 0.9995]`, `kappa in [0.005, 0.25]`), recursively filter log-variance $`f_k`$ using bounded Student-$`t`$ score $`u_k`$, and integrate closed-form 24h ahead variance $`\hat{V}_{\text{GAS}, 24\text{h}, t}`$ plus trailing 24h downside score $`U_{\text{GAS}, 24\text{h}, t}^-`$.
- **Tail-Weighted Positive QLIKE Ridge + Hosking–Wallis PWM EVT GPD Uplift:**
- Fit an expanding maturity-purged (`maturity_ts < fold_start`) exponential-link QLIKE ridge ($`\lambda = 0.02`$, tail upweight $`\tau = 0.12`$ above empirical $`Q_{0.90}`$ of $`y_{\text{train}}`$) with unbiased multiplicative intercept recalibration.
- Fit a Hosking–Wallis (1987) Probability-Weighted Moments (PWM) Generalized Pareto Distribution ($`\hat{\xi} \in [0, 0.45]`$) to upper-tail shock ratios $`y_{\text{tr}} / \hat{h}_{\text{base, tr}}`$ above $`Q_{0.90}`$, applying a smooth bounded stress gate $`g(z_{s,t}) = \tanh(0.5\max(0, z_{s,t} - 1))`$ with uplift coefficient $`\delta_{\text{EVT}} \in [0, 0.35]`$ selected on training QLIKE (`90%` overall + `10%` top-10% tail).
- **Hard Precommitted Stage-1 Gate (`GATE_N_OWN_TAIL_VOL`, `R6-N-0053`):**
- Must beat ALL THREE benchmarks (`N_M0_NATIVE_RV60`, `N_M0B_OWN_HAR_CJ`, `N_M0C_OWN_EWMA94`) on overall QLIKE (`p_30d <= 0.05`, `p_60d <= 0.10`, `>= +1.50%` gain vs `RV60`), top-10% crash-tail QLIKE (`delta_tail10_qlike > 0`), AND beat the `24h`-stale placebo (`N_P1_STALE24H_OWN_BIPOWER_GAS`) on `XBTUSD`.
- **Stage-2 Economic Volatility Sizing (Strictly Gated):**
- Exact `exact-zero` parity with native `RV60` when $`\hat{\sigma}_{M,t} \equiv \hat{\sigma}_{\text{RV60},t}`$: converts $`\hat{\sigma}_{M,t} = \sqrt{365.25\,\hat{V}_{24\text{h}, t}}`$ into P150 weight $`w_{\text{P150},t} = \operatorname{clip}(0.20 / \hat{\sigma}_{M,t}, 0.01, 1.00)`$ and weekly-linear scaled weight $`w_{\text{wklin},t} = \operatorname{clip}(w_{\text{raw},t} \cdot \operatorname{clip}(\hat{\sigma}_{\text{RV60},t}/\hat{\sigma}_{M,t}, 0.25, 1.50), 0.01, 1.00)`$.

## 3. Mathematical Formulation

### 3.1 Own-Market `5m` Bipower-Variation & Signed Jump Decomposition

For strictly adjacent `300 s` own-market log-returns $`r_j`$:

```math
RV_t = \frac{288}{M_{\text{obs}}} \sum_{j \in W} r_j^2, \qquad BV_t = \frac{\pi}{2}\frac{288}{M_{\text{adj}}} \sum_{j \in W_{\text{adj}}} |r_j|\,|r_{j-1}| \tag{1}
```

```math
RS_t^- = \frac{288}{M_{\text{obs}}} \sum_{j \in W} r_j^2\,\mathbf{1}_{\{r_j < 0\}}, \qquad J_t^- = \max\!\left(RS_t^- - \frac{1}{2}BV_t,\; 0\right), \qquad J_t = \max(RV_t - BV_t,\; 0) \tag{2}
```

### 3.2 Heavy-Tail Student-$`t`$ `GAS(1,1)` Bounded Score Recursion (`1h` Grid)

With $`z_k^2 = r_{1\text{h}, k}^2 / \exp(f_k)`$ and degrees of freedom $`\nu \in [3, 30]`$:

```math
u_k = \frac{\nu + 3}{\nu}\left(\frac{(\nu + 1)\,z_k^2}{(\nu - 2) + z_k^2} - 1\right), \qquad f_{k+1} = \omega + \phi(f_k - \omega) + \kappa\,u_k \tag{3}
```

```math
\hat{V}_{\text{GAS}, 24\text{h}, t} = \sum_{m=0}^{23} \exp\!\left(\omega + \phi^m (f_{t+1} - \omega)\right), \qquad U_{\text{GAS}, 24\text{h}, t}^- = \sum_{j=0}^{23} \max(u_{t-j}, 0)\,\mathbf{1}_{\{r_{1\text{h}, t-j} < 0\}} \tag{4}
```

### 3.3 Tail-Calibrated QLIKE Ridge + Hosking–Wallis PWM EVT GPD Uplift

Under Patton (2011) QLIKE loss $`\mathcal{L}_{\text{QLIKE}}(y, h) = \frac{y}{h} - 1 - \ln\!\left(\frac{y}{h}\right)`$, the base forecast $`\hat{h}_{\text{base}, t} = \exp(\hat{\beta}_0 + \tilde{x}_t^\top \hat{\beta})`$ minimizes tail-weighted ridge QLIKE ($`\tau = 0.12, \lambda = 0.02`$). On upper-tail shock ratios $`e_i = y_i / \hat{h}_{\text{base}, i} \gt u_{0.90}`$ sorted in ascending order ($`m`$ exceedances $`d_{(1)} \le \dots \le d_{(m)}`$):

```math
a_0 = \frac{1}{m}\sum_{i=1}^{m} d_{(i)}, \qquad a_1 = \frac{1}{m}\sum_{i=1}^{m} \frac{m - i}{m - 1}\,d_{(i)}, \qquad \hat{\xi}_{\text{GPD}} = \operatorname{clip}\!\left(2 - \frac{a_0}{a_0 - 2 a_1},\; 0,\; 0.45\right) \tag{5}
```

```math
\hat{\sigma}_{\text{GPD}} = a_0 (1 - \hat{\xi}_{\text{GPD}}), \qquad \mu_{\text{EVT}} = u_{0.90} + \frac{\hat{\sigma}_{\text{GPD}}}{1 - \hat{\xi}_{\text{GPD}}}, \qquad g(z_{s,t}) = \tanh\!\left(0.5\,\max(0, z_{s,t} - 1)\right) \tag{6}
```

```math
\hat{V}_{24\text{h}, t} = \hat{h}_{\text{base}, t} \cdot \left(1 + \delta_{\text{EVT}}\,(\mu_{\text{EVT}} - 1)\,g(z_{s,t})\right), \qquad \hat{\sigma}_{M,t} = \sqrt{365.25\,\hat{V}_{24\text{h}, t}} \tag{7}
```

### 3.4 Stage-2 Volatility-Managed Sleeve Sizing

```math
w_{\text{P150}, t} = \operatorname{clip}\!\left(\frac{0.20}{\hat{\sigma}_{M,t}},\; 0.01,\; 1.00\right), \qquad w_{\text{wklin}, t} = \operatorname{clip}\!\left(w_{\text{raw}, t} \cdot \operatorname{clip}\!\left(\frac{\hat{\sigma}_{\text{RV60}, t}}{\hat{\sigma}_{M,t}},\; 0.25,\; 1.50\right),\; 0.01,\; 1.00\right) \tag{8}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`RV_t, BV_t, RS_t^-`$ | Own-market `5m` realized variance, Bipower variation, and negative semivariance |
| $`J_t^-, J_t`$ | Signed negative jump variance $`\max(RS_t^- - 0.5 BV_t, 0)`$ and total jump variance |
| $`f_k, u_k, \nu`$ | Hourly Student-$`t`$ `GAS(1,1)` log-variance state, bounded score, and tail degrees of freedom |
| $`\hat{V}_{\text{GAS}, 24\text{h}, t}, U_{\text{GAS}, 24\text{h}, t}^-`$ | Integrated 24h GAS variance forecast and trailing 24h downside score intensity |
| $`\hat{\xi}_{\text{GPD}}, \hat{\sigma}_{\text{GPD}}, \mu_{\text{EVT}}`$ | Hosking–Wallis PWM Generalized Pareto tail shape ($`\le 0.45`$), scale, and conditional tail mean |
| $`g(z_{s,t}), \delta_{\text{EVT}}`$ | Smooth stress gate $`\tanh(0.5\max(0, z_{s,t} - 1))`$ and tuned EVT uplift weight ($`\le 0.35`$) |
| $`\hat{\sigma}_{M,t}, \hat{\sigma}_{\text{RV60},t}`$ | Forecast annualized volatility and native P150 60-bar `4h` realized volatility |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D, Stage-1 Gated Off) — Stage-1 N_M1 QLIKE 0.482397 crushed RV60 (0.631479, +23.61%, p_30d = 0.0013) & EWMA94 (0.504843, +4.45%, p_30d = 0.0111) & all 3 refs in top-10% crash tail (min Δ = +0.001343), but trailed simpler linear 5m HAR-CJ (0.476771, -1.18%, p_30d = 0.8264) → GATE_N_OWN_TAIL_VOL == FAIL, all 194 Stage-2 cells cleanly emitted GATED_OFF_FORECAST_FAIL (p_IUT = p_Holm = p_RW = 1.0000)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* Journal of Financial Econometrics, 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
2. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility.* Review of Economics and Statistics, 89(4), 701–720 (`ABD-2007-HARCJ`, DOI: `10.1162/rest.89.4.701`).
3. **Sévi, B. (2014).** *Forecasting the Volatility of Crude Oil Futures Using Intraday Data.* European Journal of Operational Research, 235(3), 643–659 (`SEVI-2014-SJV`, DOI: `10.1016/j.ejor.2014.01.019`).
4. **Patton, A. J. (2011).** *Volatility Forecast Comparison Using Imperfect Volatility Proxies.* Journal of Econometrics, 160(1), 246–256 (`PATTON-2011-QLIKE`, DOI: `10.1016/j.jeconom.2010.03.034`).
5. **Scaillet, O., Treccani, A., & Trevisan, C. (2018/2020).** *High-Frequency Jump Analysis of the Bitcoin Market.* Journal of Financial Econometrics, 18(2), 209–232 (`R668-0071`, DOI: `10.1093/jjfinec/nby013`).
6. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* Journal of Portfolio Management, 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
8. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Review of Economics and Statistics, 97(3), 683–697 (`R668-0227`, explicitly logged `MISSING_LOCAL_FILE` in Round 6). DOI: `10.1162/REST_a_00503`.
9. **Creal, D., Koopman, S. J., & Lucas, A. (2013).** *Generalized Autoregressive Score Models with Applications.* Journal of Applied Econometrics, 28(5), 777–795. DOI: `10.1002/jae.1279`.
10. **McNeil, A. J., & Frey, R. (2000).** *Estimation of Tail-Related Risk Measures for Heteroscedastic Financial Time Series: An Extreme Value Approach.* Journal of Empirical Finance, 7(3–4), 271–300. DOI: `10.1016/S0927-5398(00)00012-8`.
11. **Hosking, J. R. M., & Wallis, J. R. (1987).** *Parameter and Quantile Estimation for the Generalized Pareto Distribution.* Technometrics, 29(3), 339–349. DOI: `10.1080/00401706.1987.10488243`.
12. **Pickands, J. (1975).** *Statistical Inference Using Extreme Order Statistics.* Annals of Statistics, 3(1), 119–131 (`10.1214/aos/1176343003`). · **Balkema, A. A., & de Haan, L. (1974).** *Residual Life Time at Great Age.* Annals of Probability, 2(5), 792–804 (`10.1214/aop/1176996548`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026brontes,
  author      = {{Black Candle Research}},
  title       = {Brontes: Round 6 Family N — Own-Market 5m Bipower-Variation + Student-t GAS + EVT GPD Volatility Sizer},
  institution = {Black Candle Research},
  number      = {BCR-WP-118},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round6-n-own-5m-bipower-gas-evt-sizer/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-117 Ajax](./round6-m-netted-4sleeve-tail-cusum-sprt.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-119 Tiphys →](./round6-o-urgency-hybrid-maker-router.md)
