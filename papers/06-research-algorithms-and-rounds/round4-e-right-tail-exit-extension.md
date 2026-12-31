[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Tithonus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round4-e-right-tail-exit-extension/)

# BCR-WP-108 · Tithonus

**Round 4 Family E — Right-Tail 7-Day Exit Extension**

*Tithonus — The Seven-Day Exit-Extension Seeker*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-108` |
| **Designation** | **Tithonus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Triggered exclusively at the first 75-bar 4h channel-low exit signal (close_4h < prior_lo_75) of a Native P150 trade |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Tithonus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round4-e-right-tail-exit-extension/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Native `p150_rv60_canonical` (`150`-bar 4h high breakout, `75`-bar 4h low exit, `RV60` sizing, `2 × ATR14` 1m protective stop) earns the bulk of its multi-year wealth from a tiny handful of massive multi-month trends. Occasionally, a violent mid-trend pullback briefly breaches the 75-bar low (`12.5` days) and kicks P150 out just days before the primary bull trend resumes.

Unlike earlier asymmetric trim policies (`AsymmetricTrimExitPolicy`, which cut winners early), Family E keeps entry, `RV60` sizing, and the `2 × ATR14` 1m protective stop **100% frozen** during normal holding, intervening **only at the first discretionary 75-bar channel exit**:

> *When Native P150 triggers its 75-bar channel-low exit, can a causal trade-clustered ridge model — trained on counterfactual 7-day hold-vs-exit outcomes across completed prior landmarks — grant at most one 7-day (`42 × 4h` bar) extension whenever the conservative lower confidence bound $`\text{LB}(x_\star) \gt 0`$, improving `CER_5` over both Native P150 and an unconditional `Always-Extend-7d` control?*

## 2. Algorithm Specification

- **Frozen Reference Path & Counterfactual Label $`v_{\text{ext}}(t)`$:**
- Extract strictly completed prior Native P150 trades $`k = 1, \dots, M_{\text{trades}}`$ whose counterfactual 7-day outcomes have matured prior to decision time $`t_\star`$.
- At each daily holding landmark $`t`$ of a completed trade $`k`$, compute the exact net executable fractional advantage $`v_{\text{ext}}(t)`$ of holding 7 more days (subject to the frozen `2 × ATR14` 1m stop) versus exiting immediately.
- **Four Strictly Causal State Features $`x(t) \in \mathbb{R}^4`$:**
- Standardized open profit $`(C_{4\text{h}}(t) - P_{\text{fill},k}) / \text{ATR}_{0,k}`$, drawdown from causal trade high $`\max(0, H_{\text{causal},k} - C_{4\text{h}}(t)) / \text{ATR}_{0,k}`$, holding-age feature, and volatility/trend-state ratio.
- **Trade-Clustered Purged Ridge Estimator:**
- Adaptive penalty $`\alpha = \max(\alpha_{\min}, 0.50\, M_{\text{trades}})`$ guaranteeing effective degrees of freedom $`\operatorname{df}_{\text{eff}} \le 3.6667 \le 4.5`$ automatically.
- Cluster-robust sandwich covariance $`\widehat{\operatorname{Cov}}_{\text{cluster}}(\hat{\beta})`$ grouped by parent trade $`k`$ so multiple daily landmarks from the same trade are never treated as independent.
- **Single Extension Decision Rule:**
- Act **only** at the first 75-bar channel-low signal of a trade. Grant at most **one** 7-day (`42` × 4h bars) extension (keeping the `2 × ATR14` 1m stop live) if and only if $`\text{LB}(x_\star) \gt 0`$.
- **Comparators & Diagnostic Checks:**
- Native P150 (`native`) and unconditional `Always-Extend-7d` control.
- Diagnostic-only bounded Kronos 24h counterfactual forecast check (`-0.08%` MSE — zero incremental skill).
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`), `standardized notional` start, strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Executable 7-Day Counterfactual Advantage

For open trade $`k`$ with quantity $`q_k`$ at landmark $`t`$:

```math
v_{\text{ext}}(t) = \frac{W_{\text{net}}(+7\text{d\_or\_stop};\; t) - W_{\text{net}}(\text{exit\_now};\; t)}{q_k P_t} \tag{1}
```

Equivalently, $`\Delta(x_\star) = \mathbb{E}\!\left[W_{\text{hold 7d}} - W_{\text{exit now}} \mid x_\star\right]`$.

### 3.2 Trade-Weighted Ridge Estimator & Cluster-Robust Covariance

With weighted design matrix $`\tilde{Z}`$ (intercept + 4 standardized features), diagonal trade-equalizing weights $`W`$, and ridge matrix $`\Lambda(\alpha) = \operatorname{diag}(0, \alpha, \alpha, \alpha, \alpha)`$ where $`\alpha = \max(\alpha_{\min},\; 0.50\,M_{\text{trades}})`$:

```math
\hat{\beta} = \left(\tilde{Z}^\top W \tilde{Z} + \Lambda(\alpha)\right)^{-1} \tilde{Z}^\top W y, \qquad A = \tilde{Z}^\top W \tilde{Z} + \Lambda(\alpha) \tag{2}
```

Let $`u_k = \sum_{j=1}^{n_k} w_{k,j} \tilde{Z}_{k,j} e_{k,j}`$ be the per-trade score sum ($`e_{k,j} = y_{k,j} - \tilde{Z}_{k,j}^\top \hat{\beta}`$). The trade-clustered sandwich covariance is:

```math
\widehat{\operatorname{Cov}}_{\text{cluster}}(\hat{\beta}) = \frac{M_{\text{trades}}}{\max\!\left(1,\; M_{\text{trades}} - \operatorname{df}_{\text{eff}}\right)}\, A^{-1}\!\left(\sum_{k=1}^{M_{\text{trades}}} u_k u_k^\top\right) A^{-1} \tag{3}
```

### 3.3 Conservative Lower-Bound Extension Gate

At the first 75-bar channel-low exit of an active trade with standardized state $`\tilde{z}_\star`$:

```math
\text{LB}(x_\star) = \tilde{z}_\star^\top \hat{\beta} - z_{\text{crit}} \sqrt{\tilde{z}_\star^\top \widehat{\operatorname{Cov}}_{\text{cluster}}(\hat{\beta})\,\tilde{z}_\star} \tag{4}
```

```math
\text{Extend 7 Days (Once)} \iff \text{LB}(x_\star) > 0 \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`v_{\text{ext}}(t)`$ | Net fractional counterfactual advantage of holding 7 days (with stop) vs. exiting at $`t`$ |
| $`x(t) \in \mathbb{R}^4`$ | Causal 4-feature trade state vector (profit/ATR, pullback/ATR, age, regime) |
| $`M_{\text{trades}}, \operatorname{df}_{\text{eff}}`$ | Number of matured historical trades and ridge effective degrees of freedom ($`\le 3.67`$) |
| $`u_k`$ | Per-trade summed weighted score vector for cluster-robust inference |
| $`\text{LB}(x_\star), z_{\text{crit}}`$ | Conservative lower confidence bound on expected 7-day extension edge |

## 5. Governance & Research Firewall

- **Status:** INSUFFICIENT EVIDENCE (Tier X) — 98,300.09 (CER_5 = +16.45%, 1m DD 36.92%) vs Native P15088,536.73 (+9,763.36), but only 13 < 25 BTC & 15 ETH discretionary exits (0/15 ETH extensions), trailed Always-Extend-7d (113,607.84, -15,307.74, raw p_IUT = 0.8196), and flipped negative ex-top-3 trades (-1,682)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insurance: Mathematics and Economics, 53(3), 840–850 (`R668-0230`).
2. **Lee, M.-L. T., & Whitmore, G. A. (2006).** *Threshold Regression for Survival Analysis: Modeling Event Times by a Stochastic Process Reaching a Boundary.* Statistical Science, 21(4), 501–513 (`R668-0176`).
3. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015).** *The Probability of Backtest Overfitting.* Journal of Computational Finance, 20(4), 39–69 (`R668-0002`).
4. **Cameron, A. C., & Miller, D. L. (2015).** *A Practitioner's Guide to Cluster-Robust Inference.* Journal of Human Resources, 50(2), 317–372. DOI: `10.3368/jhr.50.2.317`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tithonus,
  author      = {{Black Candle Research}},
  title       = {Tithonus: Round 4 Family E — Right-Tail 7-Day Exit Extension},
  institution = {Black Candle Research},
  number      = {BCR-WP-108},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round4-e-right-tail-exit-extension/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-107 Phlegethon](./round4-d-cross-asset-downside-spillover.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-109 Deimos →](./round4-f-minimax-log-growth-allocator.md)
