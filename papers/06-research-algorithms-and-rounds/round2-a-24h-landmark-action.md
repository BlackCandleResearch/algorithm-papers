[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hesperus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round2-a-24h-landmark-action/)

# BCR-WP-097 · Hesperus

**Round 2 Family A — 24-Hour Post-Entry Landmark Decision Model**

*Hesperus — The Twenty-Four-Hour Landmark Checkpoint*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-097` |
| **Designation** | **Hesperus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Single causal post-entry landmark at t_1 = t_0 + 24h (6 completed 4h bars after fill), overlaid on 4h Core-5 parents |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hesperus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round2-a-24h-landmark-action/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Entry-time vetoes repeatedly failed across earlier Black Candle studies (P150 Study 5 `shadow`, Study 6 Trial #57 `pv_policy`, and Round 1 `kronos667` filters) because information at entry time $`t_0`$ cannot separate nascent multi-week trends from false breakouts without cutting off the right-skewed tail of major winners.

Family A asks a strictly **post-entry conditional question**: *Once a parent trade has actually filled and survived 24 hours of real market price discovery ($`t_1 = t_0 + 24\text{h}`$), can a single causal, ridge-shrunk conditional expected-utility rule choose among `{HOLD, ADD_25, TRIM_25}` — paying incremental execution cost only when the conservative lower bound on incremental net profit exceeds a minimum hurdle — and beat unconditional `HOLD` across the five Core 4h parents after `80 bp/side` friction?*

Two follow-up audits deepened this investigation:

- **Round 3 Section 4 (`2×2×2` Factorial Diagnostic):** Separated the cause of a `standardized notional` BTC (and ETH) sign reversal between an exploratory `0 bp` replay and `80 bp` execution.
- **Round 4 Erratum :** Closed an exact `exact-zero`-residual accounting decomposition proving that the action flips arose from a mismatch between the paid fill cost $`c_{\text{paid}}`$ and the fixed utility hurdle $`c_{\text{hurdle}}`$, which altered stop-risk headroom and enabled `HOLD -> ADD_25` flips.

## 2. Algorithm Specification

- **Inputs (strictly causal at $`t_1 = t_0 + 24\text{h}`$, zero future peeking):**
- 6-feature standardized landmark state vector $`x_i \in \mathbb{R}^6`$ computed over $`[t_0, t_1]`$: 24h net return from entry fill, maximum favorable excursion (MFE), maximum adverse excursion (MAE), close-to-high position within the 24h bar range, realized 24h volatility normalized by entry `RV60`, and stop-distance headroom ratio.
- Historical resolved trades strictly closed prior to $`t_1`$ (expanding causal training set $`\mathcal{D}_{\lt t_1}`$, minimum warmup required before non-`HOLD` actions activate).
- **Action Set:**
- $`a \in \{\text{HOLD}, \text{ADD\_25}, \text{TRIM\_25}\}`$, corresponding to fractional unit adjustments $`\Delta q \in \{0, +0.25 q_0, -0.25 q_0\}`$ (subject to cash, stop-risk headroom, and max-position feasibility constraints).
- **Primary Model & Shrinkage Parameters:**
- Expanding ridge regression (regularization $`\lambda \gt 0`$ frozen in protocol) estimating conditional post-landmark forward return $`\hat{y}_a(x)`$ and predictive standard error $`\text{SE}_a(x)`$ for each feasible non-hold action.
- Minimum cost-plus-edge hurdle: $`\max(0.005,\; 0.5 c)`$ where $`c`$ is the modeled one-way transaction cost rate.
- **Comparators & Controls:**
- `A_C0_UNCONDITIONAL_HOLD`: Native Core-5 parent baseline with zero landmark intervention.
- `A_S1_UNCONDITIONAL_TRIM_25`: Always trim 25% at $`t_1`$ regardless of state.
- `A_S2_ORACLE_BOUND`: In-sample hindsight diagnostic upper bound (non-tradable).
- **Execution & Cost Model:**
- Shared Round 2 causal `4h/1m` spot simulator (`COST_80_BPS`: `80 bp/side`, `360s` execution release delay; `COST_STRESS`: elevated fee + slippage stress tier; `standardized notional` starting equity per parent account; strictly `< 2025-01-01T00:00:00Z`).

## 3. Mathematical Formulation

Let $`i`$ index a parent trade filled at time $`t_0`$ with initial quantity $`q_0 \gt 0`$ and still open at the 24-hour landmark $`t_1 = t_0 + 86{,}400\text{s}`$.

### 3.1 Ridge-Shrunk Conditional Return & Predictive Uncertainty

Using only historically closed trades $`\mathcal{D}_{\lt t_1} = \{(x_k, y_k)\}_{k=1}^{n}`$ whose exit times satisfy $`t_{\text{exit},k} \le t_1`$, let $`X \in \mathbb{R}^{n \times p}`$ be the causally standardized design matrix (with intercept) and $`y \in \mathbb{R}^n`$ be the realized post-landmark forward return to parent exit:

```math
\hat{\beta}_{t_1} = \left(X^\top X + \lambda \Lambda\right)^{-1} X^\top y \tag{1}
```

```math
\hat{y}(x_i) = x_i^\top \hat{\beta}_{t_1}, \qquad \text{SE}(x_i) = \hat{\sigma}_{t_1} \sqrt{x_i^\top \left(X^\top X + \lambda \Lambda\right)^{-1} x_i} \tag{2}
```

where $`\Lambda = \text{diag}(0, 1, \dots, 1)`$ leaves the intercept unpenalized and $`\hat{\sigma}_{t_1}^2`$ is the causal residual variance estimate on $`\mathcal{D}_{\lt t_1}`$.

### 3.2 Conservative Incremental Action Utility

For each candidate action $`a \in \{\text{HOLD}, \text{ADD\_25}, \text{TRIM\_25}\}`$ with incremental notional exposure $`N_a \ge 0`$ and signed directional exposure multiplier $`s_a \in \{0, +1, -1\}`$, the signed conditional expected return is $`\hat{y}_a = s_a \hat{y}(x_i)`$ with standard error $`\text{SE}_a = \text{SE}(x_i)`$. The conservative incremental utility is:

```math
U_a = N_a \left( \hat{y}_a - \max(0.005,\; 0.5 c) - \text{SE}_a \right) \tag{3}
```

with $`U_{\text{HOLD}} \equiv 0`$. The executed action is:

```math
a^\star = \arg\max_{a \in \mathcal{A}_{\text{feas}}(t_1)} U_a \tag{4}
```

so a trade is modified at $`t_1`$ if and only if $`a \in \mathcal{A}_{\text{feas}}(t_1)`$ and $`U_a \gt 0`$ (i.e., the 1-SE lower bound on expected edge clears at least `50 bp` or half the one-way friction rate).

### 3.3 Round 4 Erratum Exact Decomposition

Let $`W(c_{\text{paid}}, c_{\text{hurdle}})`$ denote terminal liquidation equity under execution fill cost $`c_{\text{paid}}`$ and decision hurdle cost $`c_{\text{hurdle}}`$. The Round 4 erratum decomposes the total equity difference between `(0 bp, 80 bp)` and `(80 bp, 80 bp)` into three exact, additive components with `exact-zero` residual:

```math
\Delta W_{\text{total}} = \underbrace{\Delta W_{\text{reprice}}}_{\text{pure tape cost on fixed qty}} + \underbrace{\Delta W_{\text{resize}}}_{\text{stop-headroom qty shift}} + \underbrace{\Delta W_{\text{flips}}}_{\text{HOLD}\leftrightarrow\text{ADD\_25 flips}} \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`t_0, t_1`$ | Entry fill timestamp and 24-hour landmark decision timestamp ($`t_1 = t_0 + 24\text{h}`$) |
| $`x_i \in \mathbb{R}^6`$ | Causal 24-hour landmark feature vector for trade $`i`$ |
| $`\lambda, \Lambda`$ | Frozen ridge penalty and diagonal penalty selector (intercept unpenalized) |
| $`\hat{y}_a, \text{SE}_a`$ | Causal predicted post-landmark return and predictive standard error for action $`a`$ |
| $`N_a`$ | Incremental notional USD exposure added or trimmed by action $`a`$ |
| $`c`$ | Modeled one-way execution cost rate (e.g., exact-zero.0080$ for `COST_80_BPS`) |
| $`\mathcal{A}_{\text{feas}}(t_1)`$ | Feasibility-filtered action set respecting cash, stop-risk headroom, and position caps |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — failed COST_80_BPS primary delta and frozen ETH replication
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Lee, M.-L. T., & Whitmore, G. A. (2006).** *Threshold Regression for Survival Analysis: Modeling Event Times by a Stochastic Process Reaching a Boundary.* Statistical Science, 21(4), 501–513 (`R668-0176`).
2. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`).
3. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
4. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`).
5. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015).** *The Probability of Backtest Overfitting.* Journal of Computational Finance, 20(4), 39–69 (`R668-0002`).
6. **van Houwelingen, H. C., & Putter, H. (2011).** *Dynamic Prediction in Clinical Survival Analysis.* Chapman & Hall/CRC. DOI: `10.1201/b11311`. (Foundational landmarking methodology for conditional post-entry prediction.)
7. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hesperus,
  author      = {{Black Candle Research}},
  title       = {Hesperus: Round 2 Family A — 24-Hour Post-Entry Landmark Decision Model},
  institution = {Black Candle Research},
  number      = {BCR-WP-097},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round2-a-24h-landmark-action/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-096 Eris](./round1-h3-kronos-disagreement-conformal.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-098 Eunomia →](./round2-b-round3-b-asymmetric-persistence-band.md)
