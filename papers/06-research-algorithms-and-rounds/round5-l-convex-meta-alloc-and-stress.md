[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Styx.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round5-l-convex-meta-alloc-and-stress/)

# BCR-WP-116 · Styx

**Round 5 Family L — L1-Convex 4-Sleeve Meta-Allocator, Page–CUSUM Kill-Switch & 1,000-Path Stress Engine**

*Styx — The Thousand-Path Crisis-Tempered Allocator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-116` |
| **Designation** | **Styx** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly/daily 5-simplex meta-allocation across 4 cost-embedded reference sleeves + USD Cash |
| **Universe** | 4 distinct Black Candle sleeves (BTC_P150, ETH_P150, BTC_WkLin, ETH_WkLin) + USD Cash inside one standardized notional shared-cash pure-Decimal netted spot ledger |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Styx.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round5-l-convex-meta-alloc-and-stress/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 4 Family F's worst-quarter minimax objective suffered a fatal **cash-lock trap** (`2,190/2,191` days locked in cash) because any single negative 13-week quarter made cash (`0%`) dominate every risky allocation.

Round 5 Family L completely redesigned the multi-sleeve meta-allocator around three rigorous primitives:

1. **Empirical-Bayes / James–Stein 52-Week Mean Shrinkage + Ledoit–Wolf 5-Simplex $`\ell_1`$-Turnover QP (`L_P1`):** Replaced worst-quarter minimax with full 52-week Bayes–Stein shrunk means and an exact active-set QP (`kkt_residual < 1e-10` enforced, `2.22e-16` achieved) over 4 cost-embedded sleeves + Cash, eliminating double-charging and exploiting cross-sleeve netting.
2. **Online Page–CUSUM Structural Drift Kill-Switch (`L_S1`):** Separated tail-regime defense from ex-ante mean estimation by monitoring live sleeve drift residuals and cleanly halving risky sleeve budgets whenever a structural edge breakdown triggers.
3. **1,000-Path Adversarial Crisis Stress Engine :** Subjected `L_P1`, `L_S1`, and static equal-weight baselines to 1,000 synthetic severe crisis paths (prolonged bear regimes, flash crashes, correlation-1 contagion, and fee/slippage shocks) to measure ruin probability and 5th-percentile (`P05`) terminal survival wealth.

> *Does `L_P1` cure Round 4 Family F's cash-lock and beat a Static 4-Sleeve Netted portfolio on historical pre-2025 `CER_5` — and how does dynamic meta-allocation + CUSUM protection trade off bull-market compounding against adversarial crisis survival?*

## 2. Algorithm Specification

- **Cost-Embedded Decoupled Reference Sleeves (Zero Double-Charging):**
- Maintain 4 decoupled reference sleeve return histories $`\{r_{s,\tau}^{\text{net}}\}_{s=1}^4`$ over trailing 52 weeks with internal execution costs already embedded.
- **Ledoit–Wolf Covariance & Empirical-Bayes / James–Stein Shrunk Means:**
- Shrink sample $`4 \times 4`$ weekly covariance $`S_{52}`$ toward $`\frac{\operatorname{tr}(S_{52})}{4} I_4`$ with $`\delta_{\text{LW}} \in [0.05, 1.0]`$.
- Compute the Hotelling-like quadratic form $`q_{\text{JS},t_m} = 52\,\bar{r}_{52}^\top \hat{\Sigma}_{\text{LW},t_m}^{-1} \bar{r}_{52}`$ and shrink $`\bar{r}_{52}`$ smoothly toward zero via $`\frac{52 + q_{\text{JS}}}{52 + 26 + q_{\text{JS}}}`$.
- **Exact 5-Simplex $`\ell_1`$-Turnover QP (`solve_l1_turnover_simplex_qp`):**
- Maximize shrunk expected return minus $`\frac{\gamma}{2} w_{1:4}^\top \hat{\Sigma}_{\text{LW}} w_{1:4}`$ ($`\gamma = 5.0`$) minus amortized one-way $`\ell_1`$ turnover cost over $`\Delta_5 = \{w \in \mathbb{R}_{\ge 0}^5 : \sum_{s=1}^5 w_s = 1\}`$, breaking ties within $`10^{-12}`$ strictly toward `HOLD_ACTUAL`.
- **Online Page–CUSUM Kill-Switch (`L_S1`) & 1,000-Path Stress Engine:**
- `L_S1` tracks one-sided negative drift CUSUM on portfolio residuals; upon alarm, halves total risky sleeve budget cleanly into cash until recovery.
- simulates 1,000 seeded adversarial multi-regime crisis trajectories and records survival rate (`ending_usd >= ruin_floor`) and `P05` terminal wealth.
- **Comparators (`326` pre-registered cells: `309` runnable + `17` blocked):**
- Static 4-Sleeve Netted portfolio (`standardized notional`, `CER_5 = +17.49%`), segregated 4-sleeve baseline, and Round 4 `F_P1` baseline.

## 3. Mathematical Formulation

### 3.1 Ledoit–Wolf Shrunk Covariance & Bayes–Stein Shrunk Sleeve Means

Given trailing 52-week cost-embedded sleeve mean vector $`\bar{r}_{52} \in \mathbb{R}^4`$ and sample covariance $`S_{52} \in \mathbb{R}^{4 \times 4}`$:

```math
\hat{\Sigma}_{\text{LW}, t_m} = (1 - \delta_{\text{LW}}) S_{52} + \delta_{\text{LW}}\,\frac{\operatorname{tr}(S_{52})}{4} I_4 \qquad (\delta_{\text{LW}} \in [0.05, 1.0]) \tag{1}
```

```math
q_{\text{JS}, t_m} = 52\,\bar{r}_{52}^\top \hat{\Sigma}_{\text{LW}, t_m}^{-1} \bar{r}_{52}, \qquad \hat{\mu}_{\text{shrunk}, t_m} = \frac{52 + q_{\text{JS}, t_m}}{52 + 26 + q_{\text{JS}, t_m}}\,\bar{r}_{52} \tag{2}
```

### 3.2 Exact Active-Set KKT 5-Simplex $`\ell_1`$-Turnover Convex QP

With risk aversion $`\gamma = 5.0`$, pre-decision sleeve weights $`u_{1:4}`$, and amortized one-way cost $`c_{\text{oneway}} / H_{\text{hold}}`$:

```math
w_{t_m}^\star = \arg\max_{w \in \Delta_5} \left\{ \sum_{s=1}^{4} w_s \hat{\mu}_{\text{shrunk}, s, t_m} - \frac{\gamma}{2}\, w_{1:4}^\top \hat{\Sigma}_{\text{LW}, t_m} w_{1:4} - \frac{c_{\text{oneway}}}{H_{\text{hold}}} \sum_{s=1}^{4} |w_s - u_s| \right\} \tag{3}
```

### 3.3 Online Page–CUSUM Negative-Drift Kill-Switch (`L_S1`)

Monitoring standardized portfolio return innovations $`z_t`$ against a downward edge-loss shift $`-\delta_{\text{kill}} \lt 0`$:

```math
C_0 = 0, \qquad C_t = \max\!\left(0,\; C_{t-1} + \delta_{\text{kill}}(-z_t) - \frac{\delta_{\text{kill}}^2}{2}\right) \tag{4}
```

```math
\text{KillSwitchActive}(t) \iff C_t \ge h_{\text{kill}} \implies w_{1:4}^{\text{exec}}(t) = 0.50\, w_{1:4}^\star(t), \quad w_{\text{cash}}^{\text{exec}}(t) = 1 - \sum_{s=1}^4 w_s^{\text{exec}}(t) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\bar{r}_{52}, S_{52}`$ | Trailing 52-week cost-embedded sleeve mean return vector and sample covariance |
| $`\hat{\Sigma}_{\text{LW}, t_m}, \delta_{\text{LW}}`$ | Ledoit–Wolf shrunk $`4 \times 4`$ sleeve covariance and shrinkage intensity |
| $`q_{\text{JS}, t_m}, \hat{\mu}_{\text{shrunk}, t_m}`$ | Empirical-Bayes / James–Stein quadratic signal strength and shrunk sleeve mean vector |
| $`\Delta_5`$ | 5-simplex over 4 active sleeves + USD Cash |
| $`C_t, h_{\text{kill}}`$ | One-sided Page–CUSUM negative-drift alarm statistic and kill-switch threshold |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) on historical BTC+ETH performance (Obj-1/Obj-2 = FAIL/FAIL) — cured R4 cash-lock, yet standardized notional (CER_5 = +11.45%, 1m DD 34.96%, COST_STRESS 42,401.33 / +10.03%, p_IUT (30d/60d/90d) = 0.8660 / 0.8684 / 0.8765, p_Holm (M=6) = 1.0000, p_RW = 1.0000 / active-only 0.5286) trailed Static 4-Sleeve Netted (74,818.52, +17.49%, 35.96% DD) and Obj-2 4-Sleeve + Cash (52,939.21); L_S1 kill-switch ended at33,150.16 (+9.35%, 1m DD 25.93%) — verified institutional discovery R5_DISC_1: Static 4-Sleeve Netted set R1–R5 record CER_5 = +17.49% (Sharpe_1d = 1.3272, 38,657 netting elim) while L_P1/L_S1 lifted 1,000-path crisis survival from 57.20% -> 100.00%
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* Journal of Portfolio Management, 30(4), 110–119.
2. **Ledoit, O., & Wolf, M. (2020).** *Analytical Nonlinear Shrinkage of Large-Dimensional Covariance Matrices.* Annals of Statistics, 48(5), 3043–3065.
3. **Garlappi, L., Uppal, R., & Wang, T. (2007).** *Portfolio Selection with Parameter and Model Uncertainty: A Multi-Prior Approach.* Review of Financial Studies, 20(1), 41–81 (`R668-0232`).
4. **Busseti, E., Ryu, E. K., & Boyd, S. (2016).** *Risk-Constrained Kelly Gambling.* Journal of Investing, 25(3), 118–134 (`R668-0207`).
5. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* Theory of Probability and Its Applications, 56(3), 457–484 (`R668-0195`).
6. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* International Journal of Theoretical and Applied Finance, 8(1), 13–58 (`R668-0203`).
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107.
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
9. **Jorion, P. (1986).** *Bayes–Stein Estimation for Portfolio Analysis.* Journal of Financial and Quantitative Analysis, 21(3), 279–292. DOI: `10.2307/2331042`.
10. **Page, E. S. (1954).** *Continuous Inspection Schemes.* Biometrika, 41(1/2), 100–115. DOI: `10.1093/biomet/41.1-2.100`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026styx,
  author      = {{Black Candle Research}},
  title       = {Styx: Round 5 Family L — L1-Convex 4-Sleeve Meta-Allocator, Page–CUSUM Kill-Switch \& 1,000-Path Stress Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-116},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round5-l-convex-meta-alloc-and-stress/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-115 Terpsichore](./round5-k-multi-asset-btc-eth-rotation.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-117 Ajax →](./round6-m-netted-4sleeve-tail-cusum-sprt.md)
