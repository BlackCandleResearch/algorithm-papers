[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Aequitas.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round6-q-zero-mu-hrp-semicorr-min-cvar/)

# BCR-WP-121 · Aequitas

**Round 6 Family Q — Zero-Mean-Forecast HRP Downside Semicorrelation & Rockafellar–Uryasev Min-CVaR_0.95 4-Sleeve Allocator**

*Aequitas — The Zero-Mean Scales of Downside Parity*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-121` |
| **Designation** | **Aequitas** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 4-simplex \Delta_4 risk-budget allocation (7 weekday schedules + 7-sleeve split) driving 4h (P150) & weekly (Weekly Linear) netted sleeves on one standardized notional shared-cash Decimal ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot across 4 productive sleeves \Delta_4 = (BTC\_P150, ETH\_P150, BTC\_WKLIN, ETH\_WKLIN) (zero meta-cash lock) |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Aequitas.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round6-q-zero-mu-hrp-semicorr-min-cvar/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 5 Family L cured Round 4's worst-quarter cash-lock yet still lost `standardized notional` relative to passive `1/N` `Static 4-Sleeve Netted` (`standardized notional` vs `standardized notional`) because its 52-week Bayes–Stein expected-return forecast chased trailing winners and allocated into meta-cash right before sharp crypto recoveries (the classic DeMiguel–Garlappi–Uppal mean-estimation error trap).

Round 6 Family Q imposes a hard structural prior: **strict zero-mean-forecasting ($`\hat{\mu} \equiv \mathbf{0}`$ identically)** on the 4 productive sleeves $`\Delta_4`$, completely banning expected-return timing and meta-cash hoarding while optimizing pure **downside tail dependence and coherent tail risk**:

1. **`Q_P1_HRP_SEMICORR_4SLEEVE`:** Blends analytical Ledoit–Wolf covariance `50/50` with Estrada (2007) zero-threshold downside semicovariance over `126` trailing cost-embedded sleeve days, allocates via López de Prado (2016) single-linkage quasi-diagonalized recursive bisection (zero $`\Sigma^{-1}`$ inversion), and damps turnover via a **`5 pp` Skorokhod $`\ell_1`$ nearest-boundary deadband**.
2. **`Q_S1_MIN_CVAR_95_4SLEEVE`:** Minimizes demeaned Rockafellar–Uryasev `CVaR_0.95` plus amortized $`\ell_1`$ turnover over $`[0.10, 0.55]^4 \cap \Delta_4`$ via `HiGHS` dual simplex with exact primal-dual KKT verification (`< 1e-10`).
3. **`Q_S2_INV_VOL_PARITY_4SLEEVE`:** Closed-form `60d` RV + Bipower inverse-volatility parity with the same `5 pp` Skorokhod deadband.

> *Does prohibiting expected-return forecasting ($`\hat{\mu} \equiv \mathbf{0}`$) and allocating strictly via downside semicorrelation HRP (`Q_P1`) or demeaned `Min-CVaR_0.95` (`Q_S1`) recover Round 5 `L_P1`'s `standardized notional` mean-estimation drag and beat `Static 4-Sleeve Netted` and `Native P150` on net `CER_5` and drawdown?*

## 2. Algorithm Specification

- **Cost-Embedded Trailing Sleeve Return Matrix (`126d` for `Q_P1`/`Q_S1`, `60d` for `Q_S2`):**
- Uses strictly causal daily return streams $`X \in \mathbb{R}^{W \times 4}`$ of the 4 decoupled reference sleeves (`BTC_P150`, `ETH_P150`, `BTC_WKLIN`, `ETH_WKLIN`) with internal costs already embedded (zero double-charging).
- **Primary Allocator (`Q_P1_HRP_SEMICORR_4SLEEVE`):**
- Compute analytical Ledoit–Wolf shrunk covariance $`\hat{\Sigma}_{\text{LW}}`$ ($`\delta_{\text{LW}} \in [0.15, 1.0]`$, variance floor `1e-8`).
- Compute Estrada (2007) zero-threshold downside semicovariance $`S_{\text{down}} = \frac{2}{W} (X^-)^\top X^-`$ where $`X^- = \min(X, 0)`$, shrunk with $`\delta_0 = 0.15`$ toward $`\frac{\operatorname{tr}(S_{\text{down}})}{4}I_4 + 10^{-8} I_4`$.
- Form blended SPD covariance $`\hat{\Sigma}_{\text{blend}} = 0.50\,\hat{\Sigma}_{\text{LW}} + 0.50\,\hat{\Sigma}_{\text{down}}`$, correlation matrix $`C`$, correlation distance $`D_{ij} = \sqrt{0.5(1 - C_{ij})}`$, single-linkage hierarchical tree + quasi-diagonal leaf ordering, and top-down inverse-variance recursive bisection yielding $`w_{\text{HRP}}^* \in \Delta_4`$.
- Project previous weights $`w_{\text{prev}}`$ onto $`\{w \in \Delta_4 : \Vert w - w_{\text{HRP}}^*\Vert _1 \le 0.05\}`$ via **Skorokhod $`\ell_1`$ nearest-boundary reflection** (hold if $`d_{\ell_1} \le 0.05`$; otherwise step strictly to the `5 pp` boundary without jumping to center).
- **Secondary `Min-CVaR_0.95` LP (`Q_S1_MIN_CVAR_95_4SLEEVE`):**
- Strictly demean returns $`\tilde{X} = X - \mathbf{1}\bar{X}^\top`$ so the LP is 100% invariant to constant drift shifts ($`\hat{\mu} \equiv \mathbf{0}`$).
- Solve Rockafellar–Uryasev linear program with `alpha = 0.95`, box bounds $`w_s \in [0.10, 0.55]`$, $`\sum w_s = 1`$, and amortized turnover penalty $`c_{\text{oneway}} / 13.0`$ via `scipy.optimize.linprog(..., method="highs-ds")`, verifying full primal-dual KKT residual $`\lt 10^{-10}`$ (observed max `5.95e-14`), breaking ties within `1e-12` toward `HOLD_ACTUAL`.
- **Secondary Bipower Inverse-Vol Parity (`Q_S2_INV_VOL_PARITY_4SLEEVE`):**
- Over `60d` centered sleeve returns, blend `50/50` sample RV and Barndorff-Nielsen–Shephard Bipower variance, shrink `0.85` own + `0.15` cross-mean, set $`w_s^* \propto 1/\hat{\sigma}_s`$, and apply the `5 pp` Skorokhod $`\ell_1`$ deadband.

## 3. Mathematical Formulation

### 3.1 Blended Ledoit–Wolf + Estrada Downside Semicovariance (`Q_P1`)

With $`X^- = \min(X, 0) \in \mathbb{R}^{126 \times 4}`$ and shrinkage floor $`\delta_0 = 0.15`$:

```math
\hat{\Sigma}_{\text{LW}} = (1 - \delta_{\text{LW}}) S + \delta_{\text{LW}}\,\frac{\operatorname{tr}(S)}{4} I_4, \qquad S_{\text{down}} = \frac{2}{W} (X^-)^\top X^- \tag{1}
```

```math
\hat{\Sigma}_{\text{down}} = (1 - \delta_0) S_{\text{down}} + \delta_0\,\frac{\operatorname{tr}(S_{\text{down}})}{4} I_4 + 10^{-8} I_4, \qquad \hat{\Sigma}_{\text{blend}} = 0.50\,\hat{\Sigma}_{\text{LW}} + 0.50\,\hat{\Sigma}_{\text{down}} \tag{2}
```

### 3.2 Hierarchical Risk Parity Recursive Bisection & `5 pp` Skorokhod $`\ell_1`$ Deadband

```math
D_{ij} = \sqrt{\frac{1 - C_{ij}}{2}}, \qquad v(\mathcal{C}) = w_{\text{IVP}}(\mathcal{C})^\top \hat{\Sigma}_{\text{blend}, \mathcal{C}\mathcal{C}}\, w_{\text{IVP}}(\mathcal{C}), \qquad \alpha_{\text{split}} = 1 - \frac{v(\mathcal{C}_L)}{v(\mathcal{C}_L) + v(\mathcal{C}_R)} \tag{3}
```

Given $`d_{\ell_1} = \Vert w_{\text{HRP}}^* - w_{\text{prev}}\Vert _1`$:

```math
w_{\text{new}} = \begin{cases} w_{\text{prev}}, & \text{if } d_{\ell_1} \le 0.05, \\ \left(1 - \dfrac{0.05}{d_{\ell_1}}\right) w_{\text{HRP}}^* + \dfrac{0.05}{d_{\ell_1}}\,w_{\text{prev}}, & \text{if } d_{\ell_1} > 0.05. \end{cases} \tag{4}
```

### 3.3 Zero-Mean Rockafellar–Uryasev `Min-CVaR_0.95` + $`\ell_1`$ Turnover LP (`Q_S1`)

With demeaned returns $`\tilde{X}_\tau = X_\tau - \bar{X}`$ ($`\tau = 1, \dots, 126`$) and $`\alpha = 0.95`$:

```math
\min_{w, \zeta, u \ge 0} \left\{ \zeta + \frac{1}{(1 - \alpha) W} \sum_{\tau=1}^{W} u_\tau + \frac{c_{\text{oneway}}}{13.0} \|w - w_{\text{prev}}\|_1 \right\} \tag{5}
```

```math
\text{subject to}\quad -\tilde{X}_\tau^\top w - \zeta - u_\tau \le 0 \;\;(\forall \tau), \qquad \sum_{s=1}^{4} w_s = 1, \qquad w_s \in [0.10,\; 0.55] \tag{6}
```

### 3.4 Closed-Form `60d` RV + Bipower Inverse-Vol Parity (`Q_S2`)

```math
v_{\text{raw}, s} = \frac{1}{2} v_{\text{RV}, s} + \frac{1}{2} \left(\frac{\pi}{2(W-1)}\sum_{\tau=2}^{W} |\tilde{y}_{\tau,s}|\,|\tilde{y}_{\tau-1,s}|\right), \qquad \hat{\sigma}_s = \sqrt{0.85\,v_{\text{raw}, s} + 0.15\,\bar{v}_{\text{raw}} + 10^{-8}}, \qquad w_s^* = \frac{1/\hat{\sigma}_s}{\sum_j 1/\hat{\sigma}_j} \tag{7}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`X, \tilde{X}, X^-`$ | Trailing `126d` cost-embedded 4-sleeve return matrix, demeaned matrix, and downside-clipped $`\min(X, 0)`$ |
| $`\hat{\Sigma}_{\text{LW}}, \hat{\Sigma}_{\text{down}}, \hat{\Sigma}_{\text{blend}}`$ | Analytical Ledoit–Wolf, shrunk Estrada downside semicovariance, and `50/50` blended SPD covariance |
| $`D_{ij}, \alpha_{\text{split}}`$ | Correlation distance matrix and HRP recursive bisection variance-parity split weight |
| $`d_{\ell_1}`$ | $`\ell_1`$ distance $\ |
| $`\zeta, u_\tau, \alpha`$ | Auxiliary VaR threshold, tail-exceedance slacks, and CVaR confidence level (`0.95`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) under FWER & Obj-2 ex-top-3 concentration (p_IUT = 0.2125, p_Holm = 1.0000, p_RW = 0.5357, Obj-1 FAIL / Obj-2 FAIL) — Verified Allocation Breakthrough R6_DISC_2: Q_P1 achieved CER_5 = +20.17% (Sharpe_1d = 1.4323, 70,674.54, 1m MaxDD = 24.63%), beating ALL 6 IUT controls on CER_5 (min Δ = +2.68 pp/yr, +22,654 vs R5 L_P1); Q_S1 Min-CVaR LP (KKT 5.95e-14) hit CER_5 = +20.73%, Sharpe_1d = 1.4685, COST_STRESS +20.35%; Q_S2 Inv-Vol hit standardized notional (+19.89%, dominating 1/N on USD, CER_5, and DD simultaneously)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **DeMiguel, V., Garlappi, L., & Uppal, R. (2005/2009).** *Optimal Versus Naive Diversification: How Inefficient is the $`1/N`$ Portfolio Strategy?* Review of Financial Studies, 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
2. **Soloviov / BCR Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
3. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* Journal of Portfolio Management, 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
4. **Griveau-Billion, T., Richard, J.-C., & Roncalli, T. (2013).** *A Fast Algorithm for Computing High-Dimensional Risk Parity Portfolios.* (`GBRR-2013-FASTRP`, arXiv:`1311.4057`, DOI: `10.48550/arXiv.1311.4057`).
5. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* Journal of Banking & Finance, 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/s0378-4266(02)00283-2`).
6. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* International Journal of Theoretical and Applied Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
7. **Garlappi, L., Uppal, R., & Wang, T. (2007).** *Portfolio Selection with Parameter and Model Uncertainty: A Multi-Prior Approach.* Review of Financial Studies, 20(1), 41–81 (`R668-0232`, DOI: `10.1093/rfs/hhl003`).
8. **Cesarone, F., Corradini, et al. (2026).** *Semivariance and Semivolatility in Portfolio Selection: A Unified Review.* (`CESARONE-2026-SEMIVAR`, DOI: `10.48550/arXiv.2611.32638`).
9. **Vallois, P. (1983).** *Le problème de Skorokhod sur $`\mathbb{R}`$: une approche avec le temps local.* (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
10. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
11. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* (DOI: `10.3905/jpm.2014.40.5.094`).
12. **López de Prado, M. (2016).** *Building Diversified Portfolios that Outperform Out of Sample.* Journal of Portfolio Management, 42(4), 59–69. DOI: `10.3905/jpm.2016.42.4.059`.
13. **Estrada, J. (2007).** *Mean-Semivariance Behavior: Downside Risk and Capital Asset Pricing.* International Review of Economics & Finance, 16(2), 169–185. DOI: `10.1016/j.iref.2005.03.003`.
14. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* Journal of Risk, 2(3), 21–41. DOI: `10.21314/JOR.2000.038`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026aequitas,
  author      = {{Black Candle Research}},
  title       = {Aequitas: Round 6 Family Q — Zero-Mean-Forecast HRP Downside Semicorrelation \& Rockafellar–Uryasev Min-CVaR_0.95 4-Sleeve Allocator},
  institution = {Black Candle Research},
  number      = {BCR-WP-121},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round6-q-zero-mu-hrp-semicorr-min-cvar/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-120 Zetes](./round6-p-velocity-skorokhod-corridor-trend.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-122 Jason →](./round6-r-unified-hf-stack-and-2000path-stress.md)
