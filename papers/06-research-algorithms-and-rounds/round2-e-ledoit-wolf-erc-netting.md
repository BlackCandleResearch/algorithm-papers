[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Eirene.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round2-e-ledoit-wolf-erc-netting/)

# BCR-WP-101 · Eirene

**Round 2 Family E — Ledoit–Wolf ERC & Shared-Cash Netting**

*Eirene — The Equal-Risk Netting Peacemaker*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-101` |
| **Designation** | **Eirene** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC bars across 5 overlapping Core BTC parents |
| **Universe** | 5 Core BTC/USD 4h strategies (p150_rv60_canonical, breakout-55-20_v2, breakout-20-10_v2, donat-vpt200_v2, f104_er_semivol_asymmetric) sharing one standardized notional spot account |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Eirene.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round2-e-ledoit-wolf-erc-netting/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 1 evaluated the five Core BTC 4h parents as five independent `standardized notional` accounts (`standardized notional` mean), even though `63` of `413` buy proposals coincided on the exact same 4h bar and all five strategies compete for capital in one physical exchange wallet.

Family E tested whether combining the five overlapping BTC parents inside a **single shared `standardized notional` account** using Ledoit–Wolf shrunk covariance Equal Risk Contribution (ERC) weights with a turnover penalty (`E_P1`) could:

1. Reduce order-flow friction via internal crossing/netting across sleeves,
2. Eliminate order-dependent allocation bias (verified to `0`-ULP invariance across all $`5! = 120`$ sleeve permutations), and
3. Improve risk-adjusted terminal wealth (`CER_5` and 1m drawdown) relative to naive `5×standardized notional` segregated sleeves (`E_C1b`), plain shared-cash netting (`E_C2`), and a simple crowding cap (`E_C3`).

## 2. Algorithm Specification

- **Inputs (strictly causal on each 4h decision bar $`t`$):**
- Five Core parent desired spot weights $`s_t = (s_{1,t}, \dots, s_{5,t})^\top \in [0, 1]^5`$.
- Trailing causal sleeve daily/4h return matrix $`R_{\lt t} \in \mathbb{R}^{T \times 5}`$ for the $`m = 5`$ parents.
- Current portfolio BTC weight $`u_t \in [0, 1]`$.
- **Ledoit–Wolf Covariance & ERC Weight Solver:**
- Estimate the shrunk $`5 \times 5`$ covariance matrix $`\hat{\Sigma}_t = (1 - \hat{\alpha}_{\text{LW}}) S_t + \hat{\alpha}_{\text{LW}} F_t`$ via analytical Ledoit–Wolf shrinkage toward the constant-correlation / scaled-identity target $`F_t`$.
- Solve for long-only simplex weights $`b_t \in \Delta^5`$ ($`\sum_{i=1}^5 b_{i,t} = 1`$, $`b_{i,t} \ge 0`$) such that every sleeve contributes an equal share $`1/m`$ of total portfolio variance.
- Aggregate desired portfolio BTC exposure $`x_t = \sum_{i=1}^5 b_{i,t} s_{i,t}`$, then apply a variance-and-cost-scaled turnover deadband around $`u_t`$.
- **Comparators & Controls:**
- `E_C1b`: Five independent segregated `standardized notional` wallets (`5×standardized notional = standardized notional`, zero cross-sleeve interference).
- `E_C2`: Shared-cash equal-weight netting (`1/5` target per sleeve netted into one order).
- `E_C3`: Simple crowding-cap shared-cash rule (caps concurrent aggregate exposure).
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS` primary, `COST_STRESS` secondary, `standardized notional` shared wallet, `< 2025-01-01T00:00:00Z`). Permutation invariance audited across all $`5! = 120`$ strategy orderings.

## 3. Mathematical Formulation

### 3.1 Ledoit–Wolf Shrunk Covariance Estimator

Given centered causal sleeve return matrix $`R \in \mathbb{R}^{T \times m}`$ ($`m = 5`$) with sample covariance $`S = \frac{1}{T} R^\top R`$ and structured target $`F = \bar{v} I_m`$ (where $`\bar{v} = \operatorname{tr}(S)/m`$):

```math
\hat{\Sigma} = (1 - \hat{\alpha}_{\text{LW}}) S + \hat{\alpha}_{\text{LW}} F, \qquad \hat{\alpha}_{\text{LW}} = \operatorname{clip}\!\left(\frac{\hat{\pi} - \hat{\rho}}{\hat{\gamma} T},\; 0,\; 1\right) \tag{1}
```

ensuring $`\hat{\Sigma} \succ 0`$ even when sleeves are flat or collinear.

### 3.2 Equal Risk Contribution (ERC) System

The risk budget weights $`b = (b_1, \dots, b_m)^\top`$ on the simplex ($`b_i \ge 0`$, $`\sum_{i=1}^m b_i = 1`$) satisfy the equal marginal risk-contribution equations:

```math
b_i (\hat{\Sigma} b)_i = \frac{1}{m}\, b^\top \hat{\Sigma} b, \qquad \forall\, i \in \{1, \dots, m\} \tag{2}
```

Equivalently, $`b^\star`$ solves the strictly convex log-barrier formulation (Spinu, 2013; Maillard, Roncalli & Teïletche, 2010):

```math
y^\star = \arg\min_{y \in \mathbb{R}_{>0}^m} \left\{ \frac{1}{2} y^\top \hat{\Sigma} y - \frac{1}{m} \sum_{i=1}^m \ln y_i \right\}, \qquad b^\star = \frac{y^\star}{\mathbf{1}^\top y^\star} \tag{3}
```

### 3.3 Turnover-Penalized Portfolio Aggregation & Deadband Failure Mode

Let $`x_t = \sum_{i=1}^m b_{i,t}^\star s_{i,t}`$ be the ERC-weighted aggregate BTC target and $`u_t`$ the current portfolio BTC weight. Applying the Round 2 quadratic turnover-penalty band:

```math
w_t = \operatorname{clip}\!\left(u_t,\; x_t - \Delta_t,\; x_t + \Delta_t\right) \tag{4}
```

Because sleeve returns are zero whenever a parent is flat, the effective variance $`\sigma_{\text{eff},t}^2`$ of the already-sparse sleeve mixture was far smaller than spot BTC variance — inflating the inverse-variance deadband half-width $`\Delta_t`$ to **`95.7 pp`** ("double-variance deadband") and preventing almost all trades from firing.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`m = 5`$ | Number of Core BTC 4-hour parent strategies |
| $`S, F, \hat{\Sigma}`$ | Sample covariance, shrinkage target, and Ledoit–Wolf shrunk covariance matrix |
| $`\hat{\alpha}_{\text{LW}} \in [0, 1]`$ | Analytical Ledoit–Wolf optimal shrinkage intensity |
| $`b_i`$ | ERC capital-budget weight assigned to parent sleeve $`i`$ |
| $`s_{i,t} \in [0, 1]`$ | Raw spot BTC target weight requested by parent $`i`$ at bar $`t`$ |
| $`u_t, w_t`$ | Current and post-decision aggregate spot BTC portfolio weight |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — starved to 2 fills (9,992.35, p_30d = 0.9460, p_Holm = 1.0) by a 95.7 pp double-variance deadband; even plain shared netting (E_C2) yielded0.00 internal crossing savings and standardized notional winner dilution vs 5×standardized notional sleeves
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* Journal of Portfolio Management, 30(4), 110–119.
2. **Ledoit, O., & Wolf, M. (2020).** *Analytical Nonlinear Shrinkage of Large-Dimensional Covariance Matrices.* Annals of Statistics, 48(5), 3043–3065.
3. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`).
4. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
5. **Maillard, S., Roncalli, T., & Teïletche, J. (2010).** *The Properties of Equally Weighted Risk Contribution Portfolios.* Journal of Portfolio Management, 36(4), 60–70. DOI: `10.3905/jpm.2010.36.4.060`.
6. **Spinu, F. (2013).** *An Algorithm for Computing Risk Parity Weights.* SSRN Working Paper 2297383. DOI: `10.2139/ssrn.2297383`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026eirene,
  author      = {{Black Candle Research}},
  title       = {Eirene: Round 2 Family E — Ledoit–Wolf ERC \& Shared-Cash Netting},
  institution = {Black Candle Research},
  number      = {BCR-WP-101},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round2-e-ledoit-wolf-erc-netting/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-100 Kratos](./round2-d-5m-shock-continuation.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-102 Phaethon →](./round2-f-kronos-latency-path-variation.md)
