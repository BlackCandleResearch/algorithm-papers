[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Ananke.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/phase-2-stat-arb-kalman-ou-johansen/)

# BCR-WP-201 · Ananke

**Phase 2 — Statistical Arbitrage (Kalman, Ornstein–Uhlenbeck, Johansen, Gregory–Hansen) & 151-Strategy Taxonomy (PATCH356)**

*Ananke — The Cointegration and Stat-Arb Binder*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-201` |
| **Designation** | **Ananke** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Phase 1, Phase 2, Phase 8, Phase 11 |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Ananke.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/phase-2-stat-arb-kalman-ou-johansen/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This engine family pairs the scanner's rigorous **statistical arbitrage econometric stack** with its **151-strategy classification taxonomy (`PATCH356`)**:

1. **Calibrated Dynamic Kalman Hedge Ratio (`calibrated_dynamic_beta`):** Fits observation and process covariances $`(Q, R)`$ strictly on a frozen historical prefix (`warmup >= 24`, default `48`) via Gaussian innovation MLE (`L-BFGS-B`) after column-scaled SVD rank/conditioning checks, then filters forward causally using Student-$`t`$ ($`\nu = 5`$) IRLS outlier downweighting. Trading residuals are strictly one-step pre-update innovations (`signal_eligible = False` on the calibration prefix).
2. **Bias-Corrected Ornstein–Uhlenbeck & Bertram Cost-Optimal Thresholds (`corrected_ou`, `ou_cost_thresholds`):** Fits centered discrete AR(1) on contiguous spread suffixes, applies first-order Kendall correction for $`\hat{\phi} \lt 0.90`$ and conditional parametric indirect-inference median inversion (399 CRN draws) for $`\hat{\phi} \ge 0.90`$, then optimizes the symmetric OU first-passage renewal net return rate using the imaginary error function $`\operatorname{erfi}`$.
3. **Cointegration, Structural Break & Long-Memory Battery (`wild_johansen`, `gregory_hansen`, `long_memory_diagnostics`):** Combines Engle–Granger ADF, rank-restricted VECM Rademacher **wild-bootstrap Johansen** ($`B = 999`$ draws with BIC lag selection, $`I(1)`$ ADF pretests, and companion unit-root verification), **Gregory–Hansen (1996) C/S** regime-shift cointegration, and joint **Robinson local Whittle + DFA-1** long-memory diagnostics.
4. **`PATCH356` 151-Strategy Taxonomy :** Maps every scanner candidate onto a deterministic **151-slot registry (`BCST001`–`BCST151`)** spanning **11 strategy families**, attaching canonical backtest templates, direction/timeframe biases, regime affinities, and literature evidence profiles (`bc_scanner/research_gates/`).

## 2. Algorithm Specification

### Registered Contracts

- **`phase1_signal_stack` Stat-Arb Outputs:** `extras/phase1_advanced_statarb_pairs.csv`, `extras/phase1_advanced_statarb_symbols.csv`, `extras/phase1_johansen_groups.csv`.
- **`phase2_strategy_taxonomy` Outputs:** `extras/phase2_strategy_taxonomy_report.{json,html}`, `extras/phase2_strategy_taxonomy_map.csv`, `extras/phase2_strategy_taxonomy_registry.csv`, `extras/phase2_strategy_taxonomy_family_summary.csv`, `extras/phase2_strategy_taxonomy_archetype_summary.csv`.
- **Evidence Eligibility Gate :** A pair is marked `statarb_evidence_eligible = True` **only if** all six conditions hold simultaneously on `pair.iloc[:-1]` (strictly before the decision bar):
- `kalman_calibration_ok == True` (prefix rank $`= 2`$, scaled $`\kappa(H) \le 10^8`$, MLE converged),
- `johansen_status == 'PASS'` (asymptotic rank agrees with 999-draw wild-bootstrap rank, exact-zero < r < k$, $`I(1)`$ pretest passed),
- `gh_eligible == True` (Gregory–Hansen $`\mathrm{ADF}^* \lt -4.95`$ and no-break BIC preferred),
- `ou_status == 'ESTIMATED'` ($`\hat{\phi}_{\text{corr}} \in (0, 1)`$),
- `ou_cost_eligible == True` (interior renewal optimum $`z^\star \in (c / (2\sigma_\infty), 8)`$),
- Engle–Granger $`p \le \text{engle\_granger\_pvalue\_max}`$.

### 151-Strategy Taxonomy Breakdown (`PATCH356`)

| # | Family Key | Clear Label | Slots | ID Range | Backtest Template |
| --- | --- | --- | --- | --- | --- |
| 1 | `breakout` | Breakout | 18 | `BCST001`–`BCST018` | `bt_breakout_confirmation_v1` |
| 2 | `pullback` | Pullback | 16 | `BCST019`–`BCST034` | `bt_trend_pullback_v1` |
| 3 | `momentum` | Momentum | 18 | `BCST035`–`BCST052` | `bt_momentum_continuation_v1` |
| 4 | `squeeze` | Squeeze | 10 | `BCST053`–`BCST062` | `bt_volatility_expansion_v1` |
| 5 | `mean_reversion` | Mean Reversion | 20 | `BCST063`–`BCST082` | `bt_mean_reversion_v1` |
| 6 | `reversal` | Reversal | 20 | `BCST083`–`BCST102` | `bt_reversal_confirmation_v1` |
| 7 | `trend_following` | Trend Following | 14 | `BCST103`–`BCST116` | `bt_trend_following_v1` |
| 8 | `volatility` | Volatility | 10 | `BCST117`–`BCST126` | `bt_volatility_regime_v1` |
| 9 | `liquidity_microstructure` | Liquidity / Microstructure | 10 | `BCST127`–`BCST136` | `bt_microstructure_execution_v1` |
| 10 | `pairs_relative_value` | Pairs / Relative Value | 10 | `BCST137`–`BCST146` | `bt_relative_value_v1` |
| 11 | `event_macro` | Event / Macro | 5 | `BCST147`–`BCST151` | `bt_event_macro_v1` |
|  | **Total** |  | **151** | `BCST001`–`BCST151` |  |

## 3. Mathematical Formulation

### 3.1 Prefix-Calibrated Student-$`t`$ IRLS Kalman Dynamic Hedge Ratio

For log-price pair $`(y_t, x_t)`$ with state vector $`\theta_t = [\alpha_t, \beta_t]^\top`$ and observation vector $`h_t = [1, x_t]^\top`$:

```math
\theta_t = \theta_{t-1} + \eta_t, \quad \eta_t \sim \mathcal{N}(0, Q), \qquad y_t = h_t^\top \theta_t + \epsilon_t, \quad \operatorname{Var}(\epsilon_t) = R. \tag{1}
```

On the frozen prefix $`t = 1, \dots, W`$ ($`W \ge 24`$), $`(q_0, R)`$ are fitted by minimizing the Gaussian innovation negative log-likelihood with regressor-scaled diagonal $`Q = q_0 \operatorname{diag}(1, 1 / \max(\overline{x^2}, 1))`$:

```math
\mathcal{L}(q_0, R) = \frac{1}{2} \sum_{t=1}^W \left(\ln(2\pi S_t) + \frac{e_t^2}{S_t}\right), \qquad P_{t|t-1} = P_{t-1|t-1} + Q, \quad e_t = y_t - h_t^\top \hat{\theta}_{t|t-1}, \quad S_t = h_t^\top P_{t|t-1} h_t + R. \tag{2}
```

During forward filtering with Student-$`t`$ ($`\nu \gt 2`$, default $`\nu = 5`$) IRLS outlier protection, each innovation receives an observation weight $`w_t`$ and inflated effective variance $`R_{\text{eff},t}`$, followed by the Joseph-form covariance update:

```math
w_t = \min\!\left(1,\; \frac{\nu + 1}{\nu + e_t^2 / S_t}\right), \qquad R_{\text{eff},t} = \frac{R}{w_t}, \qquad S_t^{\text{rob}} = h_t^\top P_{t|t-1} h_t + R_{\text{eff},t}, \tag{3}
```

```math
K_t = \frac{P_{t|t-1} h_t}{S_t^{\text{rob}}}, \qquad \hat{\theta}_{t|t} = \hat{\theta}_{t|t-1} + K_t e_t, \qquad P_{t|t} = (I - K_t h_t^\top) P_{t|t-1} (I - K_t h_t^\top)^\top + R_{\text{eff},t} K_t K_t^\top. \tag{4}
```

Only one-step pre-update innovations $`e_t`$ for $`t \ge W`$ are exposed as `residual` (`signal_eligible = True`).

### 3.2 Finite-Sample Bias-Corrected Ornstein–Uhlenbeck & Bertram Renewal Optimum

For continuous OU spread $`dX_t = \theta(\mu - X_t)\,dt + \sigma\,dW_t`$ sampled at step $`\Delta t`$, the exact discrete transition is $`X_{t+\Delta t} = \mu(1 - \phi) + \phi X_t + \xi_t`$ with $`\phi = e^{-\theta \Delta t}`$. Centered OLS gives $`\hat{\phi}_{\text{raw}} = \frac{\sum \tilde{X}_{t-1} \tilde{X}_t}{\sum \tilde{X}_{t-1}^2}`$ over $`N = T - 1`$ pairs. Finite-sample downward bias correction branches at $`\hat{\phi}_{\text{raw}} = 0.90`$:

```math
\hat{\phi} = \begin{cases} \hat{\phi}_{\text{raw}} + \dfrac{1 + 3\hat{\phi}_{\text{raw}}}{N}, & \hat{\phi}_{\text{raw}} < 0.90 \quad \text{(Kendall 1954 unknown-mean correction)}, \\[8pt] m^{-1}(\hat{\phi}_{\text{raw}}), & \hat{\phi}_{\text{raw}} \ge 0.90 \quad \text{(monotone median inversion over } 399 \text{ CRN paths)}, \end{cases} \tag{5}
```

where $`m(\phi)`$ is the Monte Carlo median of centered OLS estimates across 41 grid points on $`[\max(0.01, \hat{\phi}_{\text{raw}} - 0.15), 0.99999]`$. Continuous OU parameters follow directly:

```math
\hat{\theta} = -\frac{\ln\hat{\phi}}{\Delta t}, \qquad t_{1/2} = \frac{\ln 2}{\hat{\theta}}, \qquad \hat{\mu} = \bar{X}_{\text{lag}} + \frac{\bar{X}_{\text{cur}} - \bar{X}_{\text{lag}}}{1 - \hat{\phi}}, \qquad \hat{\sigma} = \hat{\sigma}_{\xi}\sqrt{\frac{2\hat{\theta}}{1 - \hat{\phi}^2}}. \tag{6}
```

With stationary standard deviation $`\sigma_\infty = \hat{\sigma}/\sqrt{2\hat{\theta}}`$ and gross-hedge round-trip cost $`c = (1 + \vert \hat{\beta}_{t-1}\vert )\,c_{\text{bps}} \times 10^{-4}`$, the symmetric Bertram (2010) optimal entry/exit half-width $`a = z \sigma_\infty`$ (enter long at $`\mu - a`$, exit at $`\mu + a`$) maximizes expected net return per unit time:

```math
\max_{z \in \left(\frac{c}{2\sigma_\infty},\; 8\right)} \; \frac{2 z \sigma_\infty - c}{\mathbb{E}[\tau_{\text{cycle}}(z)]}, \qquad \mathbb{E}[\tau_{\text{cycle}}(z)] = \frac{2\pi}{\hat{\theta}} \operatorname{erfi}\!\left(\frac{z}{\sqrt{2}}\right). \tag{7}
```

### 3.3 Wild-Bootstrap Johansen VECM & Gregory–Hansen C/S Test

1. **Lag Selection:** Common-sample BIC selects VAR order $`p \in \{1, \dots, p_{\max}\}`$ minimizing $`\ln\det(\hat{\Omega}_p) + \frac{\ln T_{\text{eff}}}{T_{\text{eff}}} k (1 + kp)`$.
2. **Rademacher Wild Bootstrap (`_wild_johansen_impl`):** Under $`H_0(\operatorname{rank} = r)`$, fit $`\Delta Y_t = \alpha \beta^\top Y_{t-1} + c_0 + \sum_{j=1}^{p-1} \Gamma_j \Delta Y_{t-j} + \hat{u}_t`$, verify exact $`k - r`$ unit roots and strict stationarity of non-unit companion roots, and generate $`B = 999`$ samples using a common Rademacher sign $`s_t \in \{-1, +1\}`$ across assets per date: $`\Delta Y_t^\star = \hat{\Pi} Y_{t-1}^\star + \hat{c}_0 + \sum_{j=1}^{p-1}\hat{\Gamma}_j \Delta Y_{t-j}^\star + s_t \tilde{u}_t`$. The bootstrap $`p`$-value is $`\hat{p}_r = (1 + \sum_{b=1}^B \mathbf{1}\{\mathrm{LR}_{\text{trace},r}^{(b)} \ge \mathrm{LR}_{\text{trace},r}\})/(B+1)`$.
3. **Gregory–Hansen (1996) Regime-Shift C/S:** For candidate break $`s \in [\lfloor 0.15 N\rfloor, \lfloor 0.85 N\rfloor]`$ with $`D_{t,s} = \mathbf{1}\{t \ge s\}`$, regress $`y_t = \mu_1 + \mu_2 D_{t,s} + \beta_1 x_t + \beta_2 x_t D_{t,s} + e_t`$, select ADF lag by BIC, and compute $`\mathrm{ADF}^* = \inf_s t_{\mathrm{ADF}}(s)`$ against the $`-4.95`$ asymptotic 5% critical value alongside a 5-parameter BIC break-preference check.

### 3.4 Long-Memory Diagnostics (`long_memory_diagnostics`) & Pair Composite Score

On equally spaced stationary spreads ($`n \ge 2048`$ default), Robinson's local Whittle estimator minimizes over $`d \in (-0.49, 0.49)`$ at Fourier frequencies $`\lambda_j = 2\pi j/n`$ ($`j = 1, \dots, m = \lfloor n^{0.65}\rfloor`$) with periodogram $`I(\lambda_j)`$:

```math
\hat{d}_{\mathrm{LW}} = \arg\min_{d \in (-0.49, 0.49)} \left[\ln\!\left(\frac{1}{m}\sum_{j=1}^m \lambda_j^{2d} I(\lambda_j)\right) - \frac{2d}{m}\sum_{j=1}^m \ln\lambda_j\right], \qquad \hat{H}_{\mathrm{LW}} = \hat{d}_{\mathrm{LW}} + \frac{1}{2}, \quad \mathrm{SE}(\hat{H}_{\mathrm{LW}}) = \frac{1}{2\sqrt{m}}. \tag{8}
```

Paired with DFA-1 slope $`\hat{\alpha}_{\mathrm{DFA}}`$ tested against 399 seeded Gaussian white-noise Monte Carlo null draws, directional classification requires joint agreement (`ANTI_PERSISTENT` iff $`\hat{H}_{\mathrm{LW,hi}} \lt 0.5`$ and $`\hat{\alpha}_{\mathrm{DFA}} \lt q_{0.025}^{\text{null}}`$). The composite stat-arb quality score combines Engle–Granger $`p`$-value, OU half-life, anti-persistent Hurst score, and 30-bar Kalman $`\beta`$ stability:

```math
Q_{\text{pair}} = \operatorname{clip}\!\big(0.35\, S_{\mathrm{EG}} + 0.25\, S_{t_{1/2}} + 0.20\, S_{H} + 0.20\, S_{\beta\text{-stab}},\, 0,\, 1\big). \tag{9}
```

## 5. Governance & Research Firewall

- **Status:** Production Foundation (phase2_strategy_taxonomy: 2.0-PATCH243 / 151-slot-v1-PATCH356; + institutional/ model-conditional diagnostics with explicit evidence gates)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Kakushadze, Z., & Serur, J. A. (2018). *151 Trading Strategies* (`SSRN 3247865`). Local PDF: `151-trading-strategies-kakushadze-serur-2018.pdf`.
2. Engle, R. F., & Granger, C. W. J. (1987). *Co-Integration and Error Correction: Representation, Estimation, and Testing*. Econometrica 55(2), 251–276. Local PDF: `S4-co-integration-and-error-correction-representation-estimation-and-testing.pdf`.
3. Avellaneda, M., & Lee, J.-H. (2010). *Statistical Arbitrage in the U.S. Equities Market*. Quantitative Finance 10(7), 761–782. DOI: `10.1080/14697680903124632`. Local PDF: `avellaneda-lee-statistical-arbitrage-us-equities-2010.pdf`.
4. Triantafyllopoulos, K., & Montana, G. (2009). *Dynamic Modeling of Mean-Reverting Spreads for Statistical Arbitrage*. Local PDF: `triantafyllopoulos-montana-dynamic-mean-reverting-spreads-2009.pdf`.
5. Leung, T., & Li, X. (2015). *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit*. Local PDF: `ou-stop-loss.pdf`.
6. Lipton, A., & López de Prado, M. (2020). *A Closed-Form Solution for Optimal Mean-Reverting Trading Strategies*. Local PDF: `closed-form-ou-exits.pdf`.
7. Hansen, B. E., & Seo, B. (2002). *Testing for two-regime threshold cointegration in vector error-correction models*. J. Econometrics 110(2), 293–318. DOI: `10.1016/S0304-4076(02)00097-0`. Local PDF: `hansen-seo-two-regime-threshold-cointegration-2002.pdf`.
8. Krauss, C. (2017). *Statistical Arbitrage Pairs Trading Strategies: Review and Outlook*. Local PDF: `S16-statistical-arbitrage-pairs-trading-strategies-review-and-outlook.pdf`.
9. Greenberg, I., Yannay, N., & Mannor, S. (2023). *Optimization or Architecture: How to Hack Kalman Filtering*. Local PDF: `optimized-kalman.pdf`.
10. Johansen, S. (1991). *Estimation and Hypothesis Testing of Cointegration Vectors in Gaussian Vector Autoregressive Models*. Econometrica 59(6), 1551–1580. DOI: `10.2307/2938278`.
11. Cavaliere, G., Rahbek, A., & Taylor, A. M. R. (2012). *Bootstrap Determination of the Co-Integration Rank in Vector Autoregressive Models*. Econometrica 80(4), 1721–1740. DOI: `10.3982/ECTA9099`.
12. Gregory, A. W., & Hansen, B. E. (1996). *Residual-Based Tests for Cointegration in Models with Regime Shifts*. J. Econometrics 70(1), 99–126. DOI: `10.1016/0304-4076(69)41685-7`.
13. Bertram, W. K. (2010). *Analytic Solutions for Optimal Statistical Arbitrage Trading*. Physica A 389(11), 2234–2243. DOI: `10.1016/j.physa.2010.01.045`.
14. Robinson, P. M. (1995). *Gaussian Semiparametric Estimation of Long Range Dependence*. Annals of Statistics 23(5), 1630–1661. DOI: `10.1214/aos/1176324317`.
15. Kendall, M. G. (1954). *Note on Bias in the Estimation of Autocorrelation*. Biometrika 41(3/4), 403–404. DOI: `10.1093/biomet/41.3-4.403`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026ananke,
  author      = {{Black Candle Research}},
  title       = {Ananke: Phase 2 — Statistical Arbitrage (Kalman, Ornstein–Uhlenbeck, Johansen, Gregory–Hansen) \& 151-Strategy Taxonomy (PATCH356)},
  institution = {Black Candle Research},
  number      = {BCR-WP-201},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/phase-2-stat-arb-kalman-ou-johansen/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-200 Euterpe](./phase-1-signal-decomposition-mssa.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-202 Sibyl →](./phase-3-wyckoff-and-detector-overlays.md)
