[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Pygmalion.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round4-b-causal-l1-trend-filtering/)

# BCR-WP-105 · Pygmalion

**Round 4 Family B — Causal 180-Day L1 Trend Filtering**

*Pygmalion — The Piecewise L1 Trend Sculptor*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-105` |
| **Designation** | **Pygmalion** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily causal rolling 180-day window (20:00 UTC / daily close), preserving immutable historical right-endpoint estimates |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Pygmalion.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round4-b-causal-l1-trend-filtering/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Classical Donchian breakouts (`p150_rv60_canonical`) wait for price to breach a 25-day (`150 × 4h`) extreme high, whereas Hodrick–Prescott ($`\ell_2`$) smoothing lags sharp trend reversals. Kim, Koh, Boyd & Gorinevsky (2009) introduced **$`\ell_1`$ trend filtering**, which penalizes the $`\ell_1`$ norm of second differences $`\Vert D_2 x\Vert _1`$ to fit piecewise-linear segments with sparse slope kinks.

Because offline trend filters look forward across the whole series, Family B built a strictly **causal right-endpoint immutable-tape** implementation:

> *On each day $`k`$, solving the 180-day trailing $`\ell_1`$ trend filtering problem on causally volatility-normalized log prices and reading only the right-endpoint slope $`x_{180} - x_{179}`$ (never revising past estimates), does $`\ell_1`$ trend filtering catch persistent trends earlier than Native P150 and outperform an unpenalized 28-day OLS slope control (`CTRL_B_OLS_SLOPE_28D`) after `80 bp/side` friction?*

## 2. Algorithm Specification

- **Inputs (strictly causal trailing 180 daily log closes $`\ell_{k-179:k}`$):**
- Strictly prior 180-day daily return standard deviation $`\sigma_{\text{past},k} = \max(\operatorname{std}(r_{k-180:k-1}, \text{ddof}=1), 10^{-8})`$.
- Normalized 180-point trajectory $`y^{(k)} = (\ell_{k-179:k} - \ell_{k-179}) / \sigma_{\text{past},k} \in \mathbb{R}^{180}`$.
- **Deterministic Training-Only $`\lambda_Y^\star`$ Selection:**
- Candidate penalty grid $`\Lambda_{\text{grid}} = \{1.0, 2.5, 5.0, 10.0, 25.0, 50.0, 100.0\}`$ (fallback $`\lambda = 10.0`$ if $`\lt 90`$ matured training origins).
- For each walk-forward test year $`Y`$, choose $`\lambda_Y^\star \in \Lambda_{\text{grid}}`$ minimizing strictly prior 1-day-ahead linear extrapolation MSE on $`\mathcal{T}_{\text{train}}(Y)`$ (ties within `1e-12` broken toward larger $`\lambda`$ / fewer kinks).
- **Signal, Sizing & Exit:**
- Solve the convex primal/dual QP to tight KKT optimality (`r_KKT` verified) and record the immutable right-endpoint slope $`\hat{g}_k = x_{180}^{(k)} - x_{179}^{(k)}`$.
- Apply identical P150 `RV60` sizing (`floor(clip(0.20 / RV60, 0.01, 1.00) * 1e4) / 1e4`) and continuous 1m `2 × ATR14` protective stops.
- **Comparators & Controls:**
- `CTRL_B_OLS_SLOPE_28D`: Unpenalized 28-day rolling OLS slope with identical scaling, hurdle, `RV60` sizing, and `2 × ATR14` stop.
- Native P150 (`p150_rv60_canonical`).
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`), `standardized notional` start, strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Causal Volatility-Normalized Log-Price Window

```math
\sigma_{\text{past}, k} = \max\!\left(\operatorname{std}\!\left(r_{k-180:k-1},\; \text{ddof}=1\right),\; 10^{-8}\right), \qquad y^{(k)} = \frac{\ell_{k-179:k} - \ell_{k-179}}{\sigma_{\text{past}, k}} \in \mathbb{R}^{180} \tag{1}
```

### 3.2 Primal & Dual $`\ell_1`$ Trend Filtering QP

Let $`D_2 \in \mathbb{R}^{178 \times 180}`$ be the discrete second-difference operator $`(D_2 x)_t = x_{t} - 2x_{t+1} + x_{t+2}`$. At decision day $`k`$, solve:

```math
\min_{x \in \mathbb{R}^{180}} \; \frac{1}{2}\left\|y^{(k)} - x\right\|_2^2 + \lambda_Y^\star \left\|D_2 x\right\|_1 \quad \Longleftrightarrow \quad \min_{-\lambda_Y^\star \mathbf{1} \le \nu \le +\lambda_Y^\star \mathbf{1}} \; \frac{1}{2}\left\|y^{(k)} - D_2^\top \nu\right\|_2^2 \tag{2}
```

with primal recovery $`x^\star = y^{(k)} - D_2^\top \nu^\star`$ and verified KKT residual:

```math
r_{\text{KKT}}(x, \nu) = \max\!\left(\|x - y^{(k)} + D_2^\top \nu\|_\infty,\; (\|\nu\|_\infty - \lambda_Y^\star)_+,\; \left\|\nu - \operatorname{clip}(\nu + D_2 x, -\lambda_Y^\star, +\lambda_Y^\star)\right\|_\infty\right) \tag{3}
```

### 3.3 Training-Only 1-Step Extrapolation Calibration

For each walk-forward year $`Y`$, select $`\lambda_Y^\star`$ strictly from prior matured origins $`k \in \mathcal{T}_{\text{train}}(Y)`$ using the right-endpoint linear extrapolation $`\hat{y}_{k+1}^{(k)}(\lambda) = 2 x_{180}^{(k)}(\lambda) - x_{179}^{(k)}(\lambda)`$:

```math
\mathcal{L}_{\text{train}, Y}(\lambda) = \frac{1}{|\mathcal{T}_{\text{train}}(Y)|}\sum_{k \in \mathcal{T}_{\text{train}}(Y)} \left(\frac{\ell_{k+1} - \ell_{k-179}}{\sigma_{\text{past}, k}} - \hat{y}_{k+1}^{(k)}(\lambda)\right)^2, \qquad \lambda_Y^\star = \arg\min_{\lambda \in \Lambda_{\text{grid}}} \mathcal{L}_{\text{train}, Y}(\lambda) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`y^{(k)} \in \mathbb{R}^{180}`$ | Causally normalized trailing 180-day log-price vector at day $`k`$ |
| $`D_2 \in \mathbb{R}^{178 \times 180}`$ | Discrete second-difference matrix enforcing piecewise linearity |
| $`\lambda_Y^\star \in \Lambda_{\text{grid}}`$ | Walk-forward training-selected $`\ell_1`$ kink sparsity penalty |
| $`\nu \in [-\lambda_Y^\star, \lambda_Y^\star]^{178}`$ | Dual box-constrained variable satisfying $`x = y - D_2^\top \nu`$ |
| $`r_{\text{KKT}}(x, \nu)`$ | Infinity-norm primal-dual KKT optimality certificate |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — 24,576.77 (CER_5 = +6.02%; COST_STRESS13,010.77, -3.68%); 53.5 false starts while P150 was flat lost -11,979; lost to 28d OLS (-24,999) and Native P150; p_IUT = 0.8600, p_Holm = 1.0; ETH CER_5 = +0.39%
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Kim, S.-J., Koh, K., Boyd, S., & Gorinevsky, D. (2009).** *$`\ell_1`$ Trend Filtering.* SIAM Review, 51(2), 339–360.
2. **Bruder, B., Dao, T.-L., Richard, J.-C., & Roncalli, T. (2011).** *Trend Filtering Methods for Momentum Strategies.* SSRN Working Paper (`technical-indicators`).
3. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pygmalion,
  author      = {{Black Candle Research}},
  title       = {Pygmalion: Round 4 Family B — Causal 180-Day L1 Trend Filtering},
  institution = {Black Candle Research},
  number      = {BCR-WP-105},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round4-b-causal-l1-trend-filtering/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-104 Morpheus](./round4-a-weekly-bocpd.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-106 Eurydice →](./round4-c-failed-breakout-reclaim.md)
