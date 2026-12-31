[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Terpsichore.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round5-k-multi-asset-btc-eth-rotation/)

# BCR-WP-115 · Terpsichore

**Round 5 Family K — Joint BTC + ETH + Cash Multi-Asset Rotation & Kalman Ratio Overlay**

*Terpsichore — The BTC-ETH-Cash Rotation Choreographer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-115` |
| **Designation** | **Terpsichore** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 20:00 UTC rebalance across all 7 weekdays (Mon..Sun) inside one pooled standardized notional BTC + ETH + Cash spot wallet |
| **Universe** | Joint BTC/USD + ETH/USD + USD Cash spot 3-simplex \Delta_3 |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Terpsichore.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round5-k-multi-asset-btc-eth-rotation/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Across Rounds 1–4, every strategy evaluated `BTC/USD` and `ETH/USD` exclusively as isolated single-asset wallets, never pooling both assets inside a single `standardized notional` spot account to rotate capital dynamically toward the stronger crypto leader.

Round 5 Family K introduced Black Candle's first **exact active-set KKT 3-simplex multi-asset QP** over `(BTC, ETH, Cash)`, combining multi-horizon volatility-normalized trend leadership (`K_P1`) with a causal 2-state damped-drift Kalman filter on the `ETH/BTC` log-price ratio (`K_S1`):

> *Inside a single pooled `standardized notional` `BTC + ETH + Cash` spot wallet, does rotating dynamically toward the trend leader via Ledoit–Wolf shrunk covariance and an $`\ell_1`$-turnover-penalized 3-simplex QP (`K_P1`) — optionally tilted by a Kalman OU-half-life mean-reversion overlay on $`\ln(P_{\text{ETH}}/P_{\text{BTC}})`$ (`K_S1`) — outperform a static `50/50` `BTC P150 + ETH P150` benchmark after `80 bp/side` friction?*

## 2. Algorithm Specification

- **Multi-Horizon Trend Leadership Scores ($`s_{a,t}`$):**
- For each asset $`a \in \{\text{BTC}, \text{ETH}\}`$, compute 4-scale volatility-normalized returns over $`h \in \{14, 28, 91, 182\}`$ days scaled by $`1.5 \sqrt{h}\,\hat{\sigma}_{a,63\text{d},t}`$ and passed through $`\tanh(\cdot)`$, then average equally.
- Relative leadership $`s_{\text{rel},t} = s_{\text{BTC},t} - s_{\text{ETH},t}`$ tilts risk budgets exponentially with leader sharpness $`\lambda_{\text{lead}} = 1.5`$.
- **Implied Risk-Budget Return Vector & Exact 3-Simplex Active-Set QP:**
- Estimate shrunk $`2 \times 2`$ covariance $`\hat{\Sigma}_{\text{LW},t}`$ via Ledoit–Wolf shrinkage.
- Construct implied risk-budget return vector $`\hat{\mu}_{\text{risky},t}`$ ($`\gamma = 5.0`$, downside penalty $`\kappa_{\text{down}} = 0.50`$).
- Solve the exact $`\ell_1`$-turnover-penalized convex QP on the 3-simplex $`\Delta_3 = \{w \ge 0 : w_{\text{BTC}} + w_{\text{ETH}} + w_{\text{Cash}} = 1\}`$ to machine precision (`KKT residual = 1.034e-15`).
- **Secondary State-Space Kalman Ratio Overlay (`K_S1_KALMAN_RATIO_OVERLAY`):**
- Tracks $`y_t = \ln(P_{\text{ETH},t} / P_{\text{BTC},t})`$ via a 2-state damped local linear trend Kalman filter ($`F = \bigl[\begin{smallmatrix}1 & 1 \\ 0 & 0.98\end{smallmatrix}\bigr]`$, $`H = [1, 0]`$), gated by rolling 90-day Ornstein–Uhlenbeck half-life estimation to tilt between ETH and BTC only when the ratio is statistically stretched and mean-reverting.
- **Comparators & Execution (`318` pre-registered cells: `301` runnable + `17` blocked):**
- Static `50/50` `BTC P150 + ETH P150` (`standardized notional`, `CER_5 = +15.95%`), static `50/50` buy-and-rebalance, and single-asset controls under `COST_80_BPS` / `COST_STRESS` (`< 2025-01-01T00:00:00Z`).

## 3. Mathematical Formulation

### 3.1 Multi-Horizon Trend Scores & Leader Risk Budgets

For $`a \in \{\text{BTC}, \text{ETH}\}`$:

```math
s_{a,t} = \frac{1}{4}\sum_{h \in \{14, 28, 91, 182\}} \tanh\!\left(\frac{\sum_{\tau = t-h+1}^{t} r_{a,\tau}}{1.5\,\sqrt{h}\,\hat{\sigma}_{a,63\text{d},t}}\right) \in (-1, 1) \tag{1}
```

With $`\sigma_{a,t} = \sqrt{\hat{\Sigma}_{\text{LW},aa,t}}`$, relative trend $`s_{\text{rel},t} = s_{\text{BTC},t} - s_{\text{ETH},t}`$, and $`\lambda_{\text{lead}} = 1.5`$:

```math
b_{\text{BTC},t} = \frac{\max(0, s_{\text{BTC},t})\,e^{+\lambda_{\text{lead}} s_{\text{rel},t}}}{\sigma_{\text{BTC},t}}, \qquad b_{\text{ETH},t} = \frac{\max(0, s_{\text{ETH},t})\,e^{-\lambda_{\text{lead}} s_{\text{rel},t}}}{\sigma_{\text{ETH},t}} \tag{2}
```

Normalizing $`(b_{\text{BTC},t}, b_{\text{ETH},t})`$ into target risk-budget weights $`w_{\text{risky},t}^{\text{RB}}`$ yields the implied expected return vector ($`\gamma = 5.0`$, $`\kappa_{\text{down}} = 0.50`$):

```math
\hat{\mu}_{\text{risky},t} = \gamma\,\hat{\Sigma}_{\text{risky},t}\,w_{\text{risky},t}^{\text{RB}} + \kappa_{\text{down}}\,\min(0, s_{\text{risky},t}) \odot \sigma_{\text{risky},t} \tag{3}
```

### 3.2 Exact Active-Set KKT Convex QP on the 3-Simplex $`\Delta_3`$

```math
w_{t_m}^\star = \arg\max_{w \in \Delta_3} \left\{ w^\top \hat{\mu}_{t_m} - \frac{\gamma}{2}\, w^\top \hat{\Sigma}_{\text{LW},t_m} w - c_{\text{to}}\!\left(|w_{\text{BTC}} - w_{\text{BTC},t_m^-}| + |w_{\text{ETH}} - w_{\text{ETH},t_m^-}|\right) \right\} \tag{4}
```

### 3.3 Causal 2-State Kalman Ratio Filter (`K_S1`)

For log ratio $`y_t = \ln(P_{\text{ETH},t} / P_{\text{BTC},t})`$ and state $`x_t = (\mu_t, \delta_t)^\top`$:

```math
x_t = F x_{t-1} + \eta_t, \qquad y_t = H x_t + \epsilon_t, \qquad F = \begin{pmatrix} 1 & 1 \\ 0 & 0.98 \end{pmatrix}, \qquad H = \begin{pmatrix} 1 & 0 \end{pmatrix} \tag{5}
```

Innovation z-score $`z_{\text{ratio},t} = (y_t - H \hat{x}_{t\vert t-1}) / \sqrt{S_t}`$ drives a bounded mean-reversion tilt only when the causal 90-day AR(1)/OU half-life lies inside the stationary mean-reverting band.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`s_{a,t} \in (-1, 1)`$ | 4-horizon volatility-normalized trend score for asset $`a \in \{\text{BTC}, \text{ETH}\}`$ |
| $`\lambda_{\text{lead}} = 1.5`$ | Exponential leader-tilt concentration parameter |
| $`\hat{\Sigma}_{\text{LW},t}`$ | Causal Ledoit–Wolf shrunk $`2 \times 2`$ asset covariance matrix |
| $`c_{\text{to}}`$ | Amortized one-way proportional $`\ell_1`$ turnover penalty |
| $`y_t = \ln(P_{\text{ETH},t}/P_{\text{BTC},t})`$ | Cross-asset ETH/BTC log-price ratio tracked by the 2-state Kalman filter |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — 33,330.37 (CER_5 = +13.20%, 1m DD 21.01%, COST_STRESS31,410.34 / +12.30%, KKT 1.034e-15, p_IUT (30d/60d/90d) = 0.6759 / 0.6861 / 0.7122, p_Holm (M=6) = 1.0000, p_RW = 1.0000 / active-only 0.5040) trailed static 50/50 P150 (64,358.51, CER_5 = +15.95%, 1m DD 27.31%, -2.75 pp/yr); beat Obj-2 50/50 P150 + Cash (25,580.65) by +7,749.73 (p_30d = 0.1834) yet failed Obj-2 ex-top-3 30d-episode concentration sign-reversal check; K_S1 Kalman ratio overlay subtracted another -1,110
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Avellaneda, M., & Lee, J.-H. (2010).** *Statistical Arbitrage in the US Equities Market.* Quantitative Finance, 10(7), 761–782.
2. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* Journal of Portfolio Management, 30(4), 110–119.
3. **Ledoit, O., & Wolf, M. (2020).** *Analytical Nonlinear Shrinkage of Large-Dimensional Covariance Matrices.* Annals of Statistics, 48(5), 3043–3065.
4. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`).
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107.
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
7. **Kalman, R. E. (1960).** *A New Approach to Linear Filtering and Prediction Problems.* Journal of Basic Engineering, 82(1), 35–45. DOI: `10.1115/1.3662552`.
8. **Harvey, A. C. (1989).** *Forecasting, Structural Time Series Models and the Kalman Filter.* Cambridge University Press. DOI: `10.1017/CBO9781107049994`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026terpsichore,
  author      = {{Black Candle Research}},
  title       = {Terpsichore: Round 5 Family K — Joint BTC + ETH + Cash Multi-Asset Rotation \& Kalman Ratio Overlay},
  institution = {Black Candle Research},
  number      = {BCR-WP-115},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round5-k-multi-asset-btc-eth-rotation/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-114 Glaucus](./round5-j-post-only-maker-engine.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-116 Styx →](./round5-l-convex-meta-alloc-and-stress.md)
