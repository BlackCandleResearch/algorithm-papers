[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Palamedes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/phase-6-risk-kelly-vaw-frank-wolfe/)

# BCR-WP-205 · Palamedes

**Phase 6 — Risk-Constrained & Scenario Kelly, VAW Online Learners & Frank–Wolfe / Bregman / ProjectFW Polytope Projection**

*Palamedes — The Kelly, VAW, and Frank-Wolfe Optimizer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-205` |
| **Designation** | **Palamedes** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Phases 4, 5, 6 |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Palamedes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/phase-6-risk-kelly-vaw-frank-wolfe/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Phases 4–6 convert calibrated scanner signals into **drawdown-bounded stakes**, **regret-bounded online return/win forecasts**, and **constraint-certified portfolio or marginal-polytope allocations**:

1. **Busseti–Ryu–Boyd (2016) Scalar & Scenario Risk-Constrained Kelly :** Solves exact binary risk-constrained Kelly via 90-iteration convex bisection (with optional exact Bernoulli interval distributional robustness) and multi-asset finite-scenario Kelly with an explicit unit-return cash asset via SLSQP with analytic gradients + independent post-solve convexity feasibility repair.
2. **Discounted Vovk–Azoury–Warmuth (VAW) Online Learners & AdaGrad Logistic Model (, `PATCH359`):** Implements dependency-free hashed-feature (`dim = 96`, Blake2b signed hashing) online squared-loss regression using the **canonical VAW prediction-only Sherman–Morrison current-feature regularizer**, an exponential-weights `VAWEnsemble` over discount factors `(0.985, 0.995, 0.999)` ($`\eta = 25`$), and an `AdaGradLogisticWinModel` ($`\eta = 0.18`$, $`\ell_2 = 10^{-4}`$).
3. **Hybrid Bregman–Frank–Wolfe Continuous Allocation Projection (, `PATCH357`):** Projects target weights onto the joint gross/symbol/sector/cluster capped simplex using iterative Bregman capped scaling + Frank–Wolfe with an exact HiGHS LP linear minimization oracle (LMO) and minimum-$`\ell_1`$ turnover blending.
4. **Shadow Euclidean Away-Step Frank–Wolfe Challenger :** Maintains an explicit convex decomposition $`x = \sum_i \alpha_i v_i`$ over certified LP extreme points (`certify_vertex` full-rank active-constraint proof), selecting between toward steps ($`s - x`$) and away steps ($`x - v_{\text{away}}`$) with exact quadratic line search and drop steps.
5. **ProjectFW Binary Marginal Polytope & Declared Cost-Market Projection (, , `PATCH227`):** Solves Bernoulli-KL (Bregman) projection onto the convex hull of linearly constrained binary vectors $`\{0, 1\}^n`$ using SciPy/HiGHS MILP vertex oracles, relative-interior adaptive contraction ($`\varepsilon_k`$), and monotone mirror-descent + SLSQP fully-corrective active-hull optimization.

## 2. Algorithm Specification

### Registered Contracts

- **`phase4_formal_sizing`:** Outputs `extras/formal_sizing.csv`, `extras/account_drawdown_governor.json`, `extras/forward_outcome_calibration.json`.
- **`phase5_adaptive_learning`:** Outputs `extras/phase5_vaw_online_learners.json`, `extras/phase5_vaw_online_candidate_scores.csv`, `extras/phase5_vw_examples.txt`, plus champion/challenger drift and quarantine receipts.
- **`phase6_allocation_constraint`:** Outputs `extras/phase6_constraint_projection.csv`, `extras/phase6_constraint_projection_diagnostics.csv`, `extras/phase6_allocation_constraint_report.{json,html}`.

## 3. Mathematical Formulation

### 3.1 Busseti–Ryu–Boyd (2016) Risk-Constrained & Scenario Kelly

For drawdown threshold $`\alpha \in (0, 1)`$ and probability tolerance $`\beta \in (0, 1)`$, let $`\lambda = \frac{\ln \beta}{\ln \alpha} \gt 0`$. By Markov's inequality on the IID wealth martingale, the convex moment constraint $`\mathbb{E}[W^{-\lambda}] \le 1`$ guarantees $`\mathbb{P}(\inf_{t \ge 1} W_t \lt \alpha W_0) \le \beta`$ under the specified IID model.

**Scalar Binary Problem (`solve_risk_constrained_kelly`):** Staking fraction $`f \in [0, f_{\max}]`$ on outcome $`(+b, -1)`$ with win probability $`p`$ (or worst-case $`p_{\text{lower}}`$ over Bernoulli ambiguity set $`[p_{\text{lower}}, p_{\text{upper}}]`$):

```math
\max_{f \in [0, f_{\max}]} \; p\ln(1 + b f) + (1 - p)\ln(1 - f) \quad \text{s.t.} \quad \ln\!\Big(p(1 + b f)^{-\lambda} + (1 - p)(1 - f)^{-\lambda}\Big) \le 0. \tag{1}
```

Since the unconstrained optimum is $`f_{\text{unc}} = \min(f_{\max}, \max(0, p - (1-p)/b))`$ and the log-moment is convex in $`f`$, if $`f_{\text{unc}}`$ violates the constraint, 90 steps of bisection on $`[0, f_{\text{unc}}]`$ locate the exact unique root.

**Finite-Scenario Multi-Asset Problem (`solve_scenario_kelly`, Eq. 7):** Given $`S \times m`$ nonnegative gross-return matrix $`R`$, unit-return cash column $`\mathbf{1}_S`$, $`P = [R, \mathbf{1}_S]`$, and scenario probabilities $`\pi \in \Delta^S`$:

```math
\max_{w \in \Delta^{m+1}} \; \sum_{s=1}^S \pi_s \ln(P_s^\top w) \quad \text{s.t.} \quad \operatorname{logsumexp}_s\!\big(\ln\pi_s - \lambda \ln(P_s^\top w)\big) \le 0, \qquad P_s^\top w \ge 10^{-12}\;\forall s. \tag{2}
```

If $`\sum_s \pi_s R_{s,j} \le 1\;\forall j`$, concavity makes $`100\%`$ cash analytically optimal. Otherwise SLSQP solves with exact gradients $`-\sum_s (\pi_s / W_s) P_s`$ and $`\lambda \sum_s \tilde{\pi}_s(w) P_s / W_s`$, followed by independent bisection mixing with cash if log-moment roundoff exceeds exact-zero$.

### 3.2 Discounted Vovk–Azoury–Warmuth (VAW) Online Forecaster & Ensemble

With ridge $`\lambda_0 \gt 0`$, discount $`\gamma \in [0.70, 1.0]`$, inverse Gram matrix $`P_{t-1} = A_{t-1}^{-1}`$, and accumulated target vector $`b_{t-1}`$:

1. **Canonical VAW Prediction (including current feature $`x_t`$ before observing $`y_t`$, without mutating $`P_{t-1}`$):**

```math
p_x = P_{t-1} x_t, \qquad \beta_t^{\mathrm{VAW}} = \left(P_{t-1} - \frac{p_x p_x^\top}{1 + x_t^\top p_x}\right) b_{t-1} = (A_{t-1} + x_t x_t^\top)^{-1} b_{t-1}, \qquad \hat{y}_t = \operatorname{clip}\!\big(x_t^\top \beta_t^{\mathrm{VAW}}, -0.5, 0.5\big). \tag{3}
```

1. **Discounted RLS Update ($`A_t = \gamma A_{t-1} + x_t x_t^\top`$, $`b_t = \gamma b_{t-1} + y_t x_t`$):**

```math
P_{\text{pre}} = \frac{1}{\gamma} P_{t-1}, \qquad P_t = P_{\text{pre}} - \frac{(P_{\text{pre}} x_t)(P_{\text{pre}} x_t)^\top}{1 + x_t^\top P_{\text{pre}} x_t}, \qquad b_t = \gamma b_{t-1} + y_t x_t. \tag{4}
```

1. **Exponentially Weighted `VAWEnsemble`:** Over experts $`e \in \{1, \dots, E\}`$ with $`\eta = 25`$:

```math
w_{t,e} = \frac{\exp(\ell_{t-1,e})}{\sum_j \exp(\ell_{t-1,j})}, \qquad \hat{y}_t^{\text{ens}} = \sum_{e=1}^E w_{t,e} \hat{y}_{t,e}, \qquad \ell_{t,e} = \ell_{t-1,e} - \eta (\hat{y}_{t,e} - y_t)^2. \tag{5}
```

1. **AdaGrad Logistic Win-Probability Model (`AdaGradLogisticWinModel`):**

```math
\hat{p}_t = \sigma(x_t^\top w_{t-1}), \qquad g_t = (\hat{p}_t - y_t) x_t + \lambda_2 w_{t-1}, \qquad G_t = G_{t-1} + g_t \odot g_t, \qquad w_t = w_{t-1} - \frac{\eta}{\sqrt{G_t} + 10^{-8}} \odot g_t. \tag{6}
```

### 3.3 Hybrid Bregman–FW & Euclidean Away-Step Frank–Wolfe

**Continuous Cap Projection :** Minimizes regularized Euclidean distance $`f(w) = \frac{1}{2}\Vert w - w_{\text{target}}\Vert _2^2 + \frac{\rho}{2}\Vert w\Vert _2^2`$ over the joint cap polytope $`\mathcal{P} = \{w \in [0, u_{\text{sym}}]^n : \mathbf{1}^\top w \le u_{\text{gross}},\; \sum_{i \in S_g} w_i \le u_{\text{sec}},\; \sum_{i \in C_k} w_i \le u_{\text{clu}}\}`$ using exact HiGHS LP oracle $`s_k = \arg\min_{s \in \mathcal{P}} \nabla f(w_k)^\top s`$, duality gap $`g_k = \nabla f(w_k)^\top(w_k - s_k)`$, and optimal quadratic step $`\gamma_k = \operatorname{clip}\!\big(g_k / ((1+\rho)\Vert s_k - w_k\Vert _2^2), 0, 1\big)`$.

**Shadow Euclidean Away-Step FW (`solve_away_step_quadratic`):** For SPD Hessian $`H \succ 0`$, objective $`\frac{1}{2}(x - t)^\top H (x - t)`$, and active convex hull $`x_k = \sum_{i \in \mathcal{A}_k} \alpha_i v_i`$:

- Toward vertex $`s_k = \arg\min_{s \in \mathcal{P}} \nabla f(x_k)^\top s`$ with FW gap $`g_k^{\mathrm{FW}} = \nabla f(x_k)^\top(x_k - s_k)`$;
- Away vertex $`v_k = \arg\max_{v \in \mathcal{A}_k} \nabla f(x_k)^\top v`$ with away gap $`g_k^{\mathrm{A}} = \nabla f(x_k)^\top(v_k - x_k)`$.
- Take **away step** $`d_k = x_k - v_k`$ with $`\gamma_{\max} = \frac{\alpha_{v_k}}{1 - \alpha_{v_k}}`$ if $`g_k^{\mathrm{A}} \gt g_k^{\mathrm{FW}}`$ and $`\vert \mathcal{A}_k\vert \gt 1`$, else **toward step** $`d_k = s_k - x_k`$ with $`\gamma_{\max} = 1`$. Exact step size:

```math
\gamma_k = \operatorname{clip}\!\left(\frac{-\nabla f(x_k)^\top d_k}{d_k^\top H d_k},\; 0,\; \gamma_{\max}\right). \tag{7}
```

### 3.4 ProjectFW Bernoulli-KL Binary Marginal Polytope & Cost-Market Certificate

For feasible binary polytope $`\mathcal{M} = \operatorname{conv}\{z \in \{0, 1\}^n : A_{\text{ub}} z \le b_{\text{ub}},\; A_{\text{eq}} z = b_{\text{eq}},\; z_F = c_F\}`$ and target marginal $`q \in (0, 1)^n`$, ProjectFW minimizes coordinate-wise Bernoulli KL divergence:

```math
D_{\mathrm{KL}}(\mu \| q) = \sum_{i=1}^n \left[\mu_i \ln\frac{\mu_i}{q_i} + (1 - \mu_i)\ln\frac{1 - \mu_i}{1 - q_i}\right], \qquad \nabla D_{\mathrm{KL}}(\mu \| q)_i = \ln\frac{\mu_i}{1 - \mu_i} - \ln\frac{q_i}{1 - q_i}. \tag{8}
```

Starting from relative-interior point $`u \in \operatorname{relint}(\mathcal{M})`$ (mean of coordinate-extreme MILP vertices), each iteration works over the contracted polytope $`\mathcal{M}_\varepsilon = (1 - \varepsilon)\mathcal{M} + \varepsilon u`$, queries the exact HiGHS MILP oracle, adapts $`\varepsilon \leftarrow \max\!\big(\varepsilon_{\min}, \min(\varepsilon/2,\; g_{\mathrm{FW}} / (-4 \nabla D^\top(\mu - u)))\big)`$ when pointing toward the boundary, and runs fully-corrective entropic mirror descent + SLSQP over the active vertices.

In (`SEPARABLE_BINARY_SOFTPLUS_COST_V1`), for cost function $`C(q) = b \sum_i \ln(1 + e^{q_i/b})`$ and target $`\mu_0 = \sigma(q/b)`$, every iterate certifies an exact worst-case payoff profit lower bound against the MILP minimizing vertex $`v`$:

```math
F(\mu) = \Delta q^\top \mu - C(q + \Delta q) + C(q), \qquad g(\mu, v) = \Delta q^\top(\mu - v), \qquad \Pi_{\text{net}} = F(\mu) - g(\mu, v) - \text{fee}. \tag{9}
```

## 5. Governance & Research Firewall

- **Status:** Production Foundations (formal_sizing, vaw_online_learners, constraint_projection) + Shadow/Research Challengers (scenario_kelly, away_step_challenger, binary_polytope_projection, cost_market_projection with execution_enabled = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Busseti, E., Ryu, E. K., & Boyd, S. P. (2016). *Risk-Constrained Kelly Gambling*. Journal of Investing 25(3), 118–134. DOI: `10.3905/joi.2016.25.3.118`. Local PDF: `busseti-risk-constrained-kelly-gambling-2016.pdf`.
2. Sun, Q., & Boyd, S. (2018). *Distributional Robust Kelly Strategy: Optimal Strategy under Uncertainty in the Long-Run Growth Rate* (`arXiv:1812.10371`). Local PDF: `sun-boyd-distributional-robust-kelly-2018.pdf`.
3. Vovk, V. (1997). *Competitive On-Line Linear Regression* (NIPS 1997). Local PDF: `vovk-1997.pdf`.
4. Herbster, M., & Warmuth, M. K. (1998). *Tracking the Best Expert*. Machine Learning 32, 151–178. DOI: `10.1023/a:1007424614876`. Local PDF: `herbster-tracking-best-expert-1998.pdf`.
5. McMahan, H. B. (2011). *Follow-the-Regularized-Leader and Mirror Descent: Equivalence Theorems and L1 Regularization*. Local PDF: `ledger-106-follow-the-regularized-leader-and-mirror-descent-equivalence-theorems-and-l1-regularizatio.pdf`.
6. Kroer, C., Dudík, M., Lahaie, S., & Balakrishnan, S. (2016). *Arbitrage-Free Combinatorial Market Making via Integer Programming*. Local PDF: `S14_arbitrage-free-combinatorial-market-making-via-integer-programming.pdf`.
7. Saguillo, O., Ghafouri, V., Kiffer, L., & Suarez-Tangil, G. (2025). *Unravelling the Probabilistic Forest: Arbitrage in Prediction Markets* (AFT 2025). Local PDF: `unravelling-probabilistic-forest-aft-2025.pdf`.
8. Black Candle Portfolio Optimization Shelf & Bregman-AFW Shadow Challenger Dossier: `research/portfolio-optimization/`.
9. Azoury, K. S., & Warmuth, M. K. (2001). *Relative Loss Bounds for On-Line Density Estimation with the Exponential Family of Distributions*. Machine Learning 43(3), 211–246. DOI: `10.1023/A:1010896012157`.
10. Duchi, J., Hazan, E., & Singer, Y. (2011). *Adaptive Subgradient Methods for Online Learning and Stochastic Optimization* (AdaGrad). JMLR 12, 2121–2159.
11. Lacoste-Julien, S., & Jaggi, M. (2015). *On the Global Linear Convergence of Frank-Wolfe Optimization Variants* (Away-Step & Fully-Corrective FW). NeurIPS 2015 (`arXiv:1511.05932`).
12. Dudík, M., Lahaie, S., & Pennock, D. M. (2012). *A Tractable Combinatorial Market Maker Using Constraint Generation* (ProjectFW lineage). EC 2012.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026palamedes,
  author      = {{Black Candle Research}},
  title       = {Palamedes: Phase 6 — Risk-Constrained \& Scenario Kelly, VAW Online Learners \& Frank–Wolfe / Bregman / ProjectFW Polytope Projection},
  institution = {Black Candle Research},
  number      = {BCR-WP-205},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/phase-6-risk-kelly-vaw-frank-wolfe/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-204 Triton](./phase-5-microstructure-ofi-vpin-agk.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-206 Circe →](./phase-7-options-heston-cos-kakushadze.md)
