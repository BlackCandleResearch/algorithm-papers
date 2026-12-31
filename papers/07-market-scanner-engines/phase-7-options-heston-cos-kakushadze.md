[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Circe.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/phase-7-options-heston-cos-kakushadze/)

# BCR-WP-206 · Circe

**Phase 7 — Options & Derivatives Pricing (Heston SV/COS, Kakushadze/Serur §§2.2–2.57), MEMM, LMSR, LPPL, Copula & TPO**

*Circe — The Nonlinear Options and Entropy Transmuter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-206` |
| **Designation** | **Circe** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Phases 2, 4, 7, 8, 9, 10 |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Circe.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/phase-7-options-heston-cos-kakushadze/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This engine family spans Black Candle's **stochastic-volatility option pricing**, **canonical multi-leg option structures**, **entropy & scoring-rule belief pricing**, and **Phase 10 advanced structural diagnostics**:

1. **Heston Stochastic Volatility — Risk-Neutral COS Pricing & Historical Quasi-MLE (, , ):**
2. Risk-neutral European pricing uses **Lord & Kahl (2010) Formulation 2** (`phi2`, principal complex logarithm, immune to the Little Heston Trap) paired with **Fang & Oosterlee (2008) Fourier–Cosine (COS)** expansion with mandatory doubled-$`N`$ and widened-interval convergence checks, calibrated to live chains via bounded Differential Evolution + logistic-transformed Levenberg–Marquardt (`calibrate_option_surface`).
3. Historical rolling Heston SV runs bounded `L-BFGS-B` Euler Gaussian quasi-MLE on a trailing 5-day realized-variance proxy, estimating $`(\kappa, \theta, \xi, \rho, v_0, \mu)`$ and forecasting variance analytically for short horizons (`< 14d`) or via 2,000 Euler paths.
4. **Kakushadze & Serur §§2.2–2.57 Option Structures :** 58 source-bound multi-leg option structure constructors (`BOOK-2.2` through `BOOK-2.57`, including modified butterflies `2.40.1`/`2.41.1`) enforcing strictly ascending strikes, equidistant wing checks for butterflies/condors, ratio leg constraints, and future ordered expiries.
5. **Minimal-Entropy Martingale Measure :** Solves $`\min_{Q \sim P} D_{\mathrm{KL}}(Q \Vert P)`$ subject to $`\mathbb{E}_Q[X] = S`$ after certifying strict positive support via a HiGHS feasibility LP, plus $`Q`$-least-squares static replication/sensitivity projections for contingent claims.
6. **LMSR Modular Logarithmic Scoring (, `PATCH361`):** Maps scanner belief vectors onto a 3-state (`degrade`, `neutral`, `promote`) Logarithmic Market Scoring Rule cost function $`C(q) = b \ln \sum_i e^{q_i / b}`$ and evaluates mature frozen outcomes with proper Log and Brier scores.
7. **Phase 10 Advanced Research — LPPL, Copula Dependence & TPO Market Profile (, , ):** Deterministic bounded grid + linear least-squares **Log-Periodic Power Law** bubble confidence across 4 trailing windows (`120, 180, 252, 360`), rank-transformed **Gaussian & empirical tail-dependence copula** proxy classification (`GUMBEL_PROXY`, `CLAYTON_PROXY`, `GAUSSIAN_PROXY`), and full **Time-Price Opportunity (TPO) Market Profile** (POC, 70% Value Area `VAH`/`VAL`, Initial Balance, single prints, P/B/D shape).

## 2. Algorithm Specification

### Registered Contracts

- **`phase7_options_derivatives`:** Outputs `extras/phase7_derivatives_engine.{csv,json,html}`, `extras/phase7_option_surface.csv`, `extras/phase7_volatility_surface.csv`, `extras/phase7_term_structure.csv`, `extras/phase7_skew_surface.csv`, `extras/phase7_dealer_positioning.csv`, `extras/phase7_strategy_candidates.csv`.
- **`phase8_probability_calibration` (MEMM):** Outputs `extras/phase8_memm_entropy_pricing.json`, `extras/phase8_memm_transition_matrix.csv`, `extras/phase8_memm_state_pricing.csv`.
- **`phase9_market_consistency` (LMSR):** Outputs `extras/phase9_lmsr_modular_scoring.json`, `extras/phase9_lmsr_candidate_scores.csv`, `extras/phase9_lmsr_price_table.csv`.
- **`advanced_research_reporting`:** Outputs `extras/phase255_lppl_bubble.csv`, `extras/phase255_copula_pairs.csv`, `extras/phase255_tpo_profile.csv`.

### Kakushadze & Serur §§2.2–2.57 Coverage

58 templates spanning: covered/protective equity overlays (`2.2`–`2.5`), vertical spreads (`2.6`–`2.9`), synthetics & combos (`2.10`–`2.13`), ladders (`2.14`–`2.17`), calendar/diagonal spreads (`2.18`–`2.21`), straddles/strangles/guts/synthetics (`2.22`–`2.33`), straps/strips/ratio backspreads & spreads (`2.34`–`2.39`), long/short/modified/iron butterflies (`2.40`–`2.45`), long/short/iron condors (`2.46`–`2.51`), long box (`2.52`), collar (`2.53`), and bullish/bearish long/short seagull spreads (`2.54`–`2.57`).

## 3. Mathematical Formulation

### 3.1 Heston Model — Lord–Kahl $`\phi_2`$ Characteristic Function & Fang–Oosterlee COS Pricing

Under the risk-neutral Heston SDE $`dS_t/S_t = (r - q)\,dt + \sqrt{v_t}\,dW_t^S`$, $`dv_t = \kappa(\theta - v_t)\,dt + \xi\sqrt{v_t}\,dW_t^v`$, $`d\langle W^S, W^v\rangle_t = \rho\,dt`$, the characteristic function of $`\ln(S_T/S_0)`$ for real frequency $`u \in \mathbb{R}`$ uses the trap-free Lord–Kahl Formulation 2:

```math
\beta(u) = \kappa - i\rho\xi u, \qquad d(u) = \sqrt{\beta(u)^2 + \xi^2(u^2 + i u)} \quad (\operatorname{Re}(d) \ge 0), \tag{1}
```

```math
m(u) = \frac{-\xi^2(u^2 + iu)}{\beta(u) + d(u)}, \qquad g(u) = \frac{m(u)}{\beta(u) + d(u)}, \tag{2}
```

```math
A(u, T) = \frac{\kappa\theta}{\xi^2}\!\left(m(u)T - 2\ln\frac{1 - g(u)e^{-d(u)T}}{1 - g(u)}\right), \qquad B(u, T) = \frac{m(u)}{\xi^2}\frac{1 - e^{-d(u)T}}{1 - g(u)e^{-d(u)T}}, \tag{3}
```

```math
\phi(u; T) = \exp\!\Big(i u(r - q)T + A(u, T) + B(u, T) v_0\Big). \tag{4}
```

*(Notice rationalizing $`\beta - d = -\xi^2(u^2 + iu)/(\beta + d)`$ eliminates catastrophic cancellation near $`u = 0`$, and the single principal logarithm of $`(1 - g e^{-dT})/(1 - g)`$ prevents branch-cut jumps.)*

**Fang–Oosterlee (2008) COS Put Pricing + Call Parity:** On truncation interval $`[a, b]`$ centered at $`c_1 + x`$ ($`x = \ln(S_0/K)`$, $`c_1 = (r - q)T - \frac{1}{2}\mathbb{E}[\int_0^T v_s\,ds]`$, radius $`\max(1, W\sqrt{c_2})`$ with $`W \in \{12, 18\}`$), with $`u_k = \frac{k\pi}{b - a}`$ ($`k = 0, \dots, N-1`$) and put payoff coefficients $`V_k^{\text{put}} = \frac{2K}{b - a}(\psi_k(a, 0) - \chi_k(a, 0))`$:

```math
P_{\mathrm{COS}} = e^{-rT}\sum_{k=0}^{N-1}{}^{\prime}\,\operatorname{Re}\!\Big(\phi(u_k; T)\,e^{i u_k (x - a)}\Big)\, V_k^{\text{put}}, \qquad C_{\mathrm{COS}} = P_{\mathrm{COS}} + S_0 e^{-qT} - K e^{-rT}. \tag{5}
```

Computing puts via COS and recovering calls by exact put–call parity avoids $`e^b`$ catastrophic cancellation in call payoff series. Convergence is verified against both $`2N`$ (same width) and $`4N`$ . Surface calibration minimizes spread-scaled residuals plus Tikhonov prior penalty $`\sum_i \big(\frac{P_i(\Theta) - \text{mid}_i}{\text{scale}_i}\big)^2 + \lambda_{\text{reg}}\sum_j \big(\frac{\Theta_j - \Theta_{0,j}}{s_j}\big)^2`$.

**Historical Quasi-MLE :** Over trailing variance proxy $`v_t`$ with $`\Delta t = 1/252`$:

```math
\mathcal{L}_{\mathrm{QMLE}}(\kappa, \theta, \xi) = \frac{1}{2}\sum_{t} \left[\ln\!\big(2\pi \xi^2 v_t \Delta t\big) + \frac{\big(\Delta v_t - \kappa(\theta - v_t)\Delta t\big)^2}{\xi^2 v_t \Delta t}\right], \tag{6}
```

with leverage $`\hat{\rho} = \operatorname{Corr}\!\big(r_{t+1}/\sqrt{v_{t+1}\Delta t},\; (\Delta v_t - \kappa(\theta - v_t)\Delta t)/(\xi\sqrt{v_t\Delta t})\big)`$ and analytic expected integrated variance $`\mathbb{E}[\int_0^T v_s\,ds] = \theta T + \frac{v_0 - \theta}{\kappa}(1 - e^{-\kappa T})`$.

### 3.2 Minimal-Entropy Martingale Measure

Given strictly positive physical probabilities $`P = (p_1, \dots, p_n)`$, discounted asset payoffs $`X \in \mathbb{R}^{n \times d}`$, and prices $`S \in \mathbb{R}^d`$, after certifying $`\max \{t : Q \ge t\mathbf{1},\; \mathbf{1}^\top Q = 1,\; X^\top Q = S\} \gt 10^{-12}`$ via HiGHS LP, solve the unconstrained strictly convex exponential-tilting dual over $`\lambda \in \mathbb{R}^d`$ with scaled centered payoffs $`\tilde{X}_{i,j} = (X_{i,j} - S_j)/\text{scale}_j`$:

```math
\lambda^\star = \arg\min_{\lambda \in \mathbb{R}^d}\; \ln\!\left(\sum_{i=1}^n p_i \exp(\tilde{X}_i^\top \lambda)\right), \qquad q_i^\star = \frac{p_i \exp(\tilde{X}_i^\top \lambda^\star)}{\sum_{k=1}^n p_k \exp(\tilde{X}_k^\top \lambda^\star)}, \tag{7}
```

achieving $`D_{\mathrm{KL}}(Q^\star \Vert P) = \sum_i q_i^\star \ln(q_i^\star / p_i)`$ and claim price $`\pi(Y) = \mathbb{E}_{Q^\star}[Y]`$ with $`Q^\star`$-least-squares static hedge $`\theta = \Sigma_{\tilde{X}}^{-1}\operatorname{Cov}_{Q^\star}(\tilde{X}, Y)/\text{scale}`$.

### 3.3 LMSR Cost Function & Proper Scoring

Over states $`s \in \{\texttt{degrade}, \texttt{neutral}, \texttt{promote}\}`$ with liquidity $`b \gt 0`$ (default $`b = 12`$):

```math
C(q) = b \ln\!\left(\sum_{s} \exp\!\left(\frac{q_s}{b}\right)\right), \qquad p_s(q) = \frac{\partial C}{\partial q_s} = \frac{\exp(q_s / b)}{\sum_{j} \exp(q_j / b)}, \tag{8}
```

evaluated on mature realized states $`y \in \{\texttt{degrade}, \texttt{neutral}, \texttt{promote}\}`$ via proper logarithmic score $`S_{\log}(p, y) = \ln\max(p_y, 10^{-12})`$ and multiclass Brier score $`S_{\mathrm{Brier}}(p, y) = \sum_s (p_s - \mathbf{1}_{s=y})^2`$.

### 3.4 LPPL Bubble Model, Copula Dependence & TPO Profile (`advanced_research/`)

- **LPPL :** Fits $`\ln P(t) = A + B(t_c - t)^m + C_1(t_c - t)^m \cos(\omega\ln(t_c - t)) + C_2(t_c - t)^m \sin(\omega\ln(t_c - t))`$ by exact OLS for $`(A, B, C_1, C_2)`$ over the deterministic nonlinear grid $`t_c - (n-1) \in \{10, 20, 35, 60, 90, 120\}`$, $`m \in \{0.20, 0.35, 0.50, 0.65, 0.80\}`$, $`\omega \in \{6.0, 7.5, 9.0, 10.5, 12.0, 13.0\}`$. Valid fits satisfy exact-zero.1 < m < 0.9$, $`6 \le \omega \le 13.5`$, $`R^2 \ge 0.80`$, oscillations $`\frac{\omega}{2\pi}\ln(\tau_0/\tau_{-1}) \in [1.5, 30]`$, and damping $`\frac{m\vert B\vert }{\omega\sqrt{C_1^2 + C_2^2}}`$.
- **Copula Dependence :** Empirical pseudo-observations $`u_i = (\operatorname{rank}(a_i) - 0.5)/n`$, $`v_i = (\operatorname{rank}(b_i) - 0.5)/n`$, Gaussian latent correlation $`\hat{\rho}_G = \operatorname{Corr}(\Phi^{-1}(u), \Phi^{-1}(v))`$, Kendall $`\tau`$, Spearman $`\rho_S`$, and empirical lower/upper tail dependence at quantile $`q = 0.10`$:

```math
\hat{\lambda}_L(q) = \frac{1}{q}\cdot\frac{1}{n}\sum_{i=1}^n \mathbf{1}_{\{u_i \le q \;\land\; v_i \le q\}}, \qquad \hat{\lambda}_U(q) = \frac{1}{q}\cdot\frac{1}{n}\sum_{i=1}^n \mathbf{1}_{\{u_i \ge 1-q \;\land\; v_i \ge 1-q\}}. \tag{9}
```

- **TPO Market Profile :** Discretizes price span $`[L_{\min}, H_{\max}]`$ into up to `target_bins = 80` ticks, accumulates bracket TPO letter counts per touched bin, sets $`\mathrm{POC} = \arg\max_j \mathrm{TPO}_j`$, expands symmetrically left/right by higher adjacent count until capturing `value_area_pct = 70%` of total TPOs (`VAL`, `VAH`), and flags single prints ($`\mathrm{TPO}_j = 1`$) and profile shape (`P_SHAPE`, `B_SHAPE`, `D_SHAPE`, `BIMODAL_OR_THIN`).

## 5. Governance & Research Firewall

- **Status:** Production Foundations & Research Diagnostics (heston_options, minimal_entropy_martingale, lmsr_modular_scoring, lppl, dependence, market_profile all carry explicit execution_enabled = False / research-diagnostic scope)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Fang, F., & Oosterlee, C. W. (2008). *A Novel Pricing Method for European Options Based on Fourier-Cosine Series Expansions* (COS Method). SIAM J. Sci. Comput. 31(2), 826–848. Local PDF: `fang-oosterlee-2008.pdf`.
2. Kakushadze, Z., & Serur, J. A. (2018). *151 Trading Strategies* (§§2.2–2.57 Options). Local PDF: `151-trading-strategies-kakushadze-serur-2018.pdf`.
3. Abernethy, J., Chen, Y., & Wortman Vaughan, J. (2010). *An Optimization-Based Framework for Automated Market-Making* (LMSR/convex market making, `arXiv:1011.1941`). Local PDF: `abernethy-chen-wortmanvaughan-convex-market-making-2010.pdf`.
4. Wolfers, J., & Zitzewitz, E. (2006). *Interpreting Prediction Market Prices as Probabilities*. DOI: `10.3386/w12200`. Local PDF: `wolfers-zitzewitz-prices-as-probabilities-2006.pdf`.
5. Jackwerth, J. C., & Rubinstein, M. (1996). *Recovering Probability Distributions from Option Prices*. DOI: `10.1111/j.1540-6261.1996.tb05219.x`. Local PDF: `jackwerth-recovering-probability-distributions-option-prices-1996.pdf`.
6. Corbetta, J., Cohort, P., Laachir, I., & Martini, C. (2019). *Robust calibration and arbitrage-free interpolation of SSVI slices*. DOI: `10.1007/s10203-019-00253-w`. Local PDF: `corbetta-cohort-laachir-martini-ssvi-calibration-2019.pdf`.
7. Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013). *Selecting and estimating regular vine copulae and application to financial returns*. DOI: `10.1016/j.csda.2012.08.010`. Local PDF: `dissmann-brechmann-czado-kurowicka-rvine-copulae-2012.pdf`.
8. Haugh, M. (2016). *The Black-Scholes Model*. Local PDF: `black-scholes-model-haugh-2016.pdf`.
9. Heston, S. L. (1993). *A Closed-Form Solution for Options with Stochastic Volatility with Applications to Bond and Currency Options*. Review of Financial Studies 6(2), 327–343. DOI: `10.1093/rfs/6.2.327`.
10. Lord, R., & Kahl, C. (2010). *Complex Logarithms in Heston-Like Models*. Mathematical Finance 20(4), 671–694. DOI: `10.1111/j.1467-9965.2010.00416.x`.
11. Frittelli, M. (2000). *The Minimal Entropy Martingale Measure and the Valuation Problem in Incomplete Markets*. Mathematical Finance 10(1), 39–52. DOI: `10.1111/1467-9965.00079`.
12. Hanson, R. (2003). *Combinatorial Information Market Design* (LMSR). Information Systems Frontiers 5(1), 107–119. DOI: `10.1023/A:1022058209073`.
13. Johansen, A., Ledoit, O., & Sornette, D. (2000). *Crashes as Critical Points* (LPPL). Int. J. Theoretical and Applied Finance 3(2), 219–255. DOI: `10.1142/S0219024900000115`.
14. Steidlmayer, J. P., & Hawkins, S. B. (2003). *Steidlmayer on Markets: Trading with Market Profile* (2nd ed.). Wiley.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026circe,
  author      = {{Black Candle Research}},
  title       = {Circe: Phase 7 — Options \& Derivatives Pricing (Heston SV/COS, Kakushadze/Serur §§2.2–2.57), MEMM, LMSR, LPPL, Copula \& TPO},
  institution = {Black Candle Research},
  number      = {BCR-WP-206},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/phase-7-options-heston-cos-kakushadze/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-205 Palamedes](./phase-6-risk-kelly-vaw-frank-wolfe.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md)
