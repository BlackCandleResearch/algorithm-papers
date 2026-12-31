[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Aeacus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/indicator-engine-and-governance/)

# BCR-WP-199 · Aeacus

**Indicator Calculation Engine & Scanner Research Governance, Validation, Shadow Allocation & Arbitrage**

*Aeacus — The Incorruptible 259-Indicator Governance Gate*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-199` |
| **Designation** | **Aeacus** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Cross-cutting Infrastructure + Phases 3, 5, 9, 10, 11 |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Aeacus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/indicator-engine-and-governance/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This module family comprises the scanner's **259-indicator static calculation engine** and its **end-to-end validation, uncertainty, causality, shadow allocation, arbitrage simulation, and leak-prevention infrastructure**:

1. **Static Indicator Calculation Engine (`bc_indicator_engine/`):** Explicitly registers **259 calculation specs** across 12 category keys with zero dynamic imports, `eval`, or plugin discovery. Every `CalculationSpec` binds a SHA-256 `SourceRef`, typed `ParamSpec` bounds, `OutputSpec` roles, `FidelitySpec` (separating source-faithful ports from corrected variants), and optional `ResearchSpec` for the 9 internal `_v2` private-research specs.
2. **Event-Aware Combinatorial Purged Cross-Validation (`advanced_research/`, `CPCVConfig`):** Implements López de Prado's CPCV with exact piecewise-constant **time-weighted average uniqueness**, closed-interval overlap purging + embargo gaps, strict unfitted fresh-estimator cloning per fold, and full path reconstruction over $`\binom{N-1}{k-1}`$ combinatorial paths.
3. **Adaptive Conformal Inference (`research_gates/`, `AdaptiveConformal`):** Implements Gibbs & Candès (2021) online distribution-free interval calibration ($`\alpha_{t+1} = \alpha_t + \gamma(\alpha - \text{err}_t)`$) with updates delayed strictly across the shared CPCV purge and embargo horizons and unclipped extended quantiles preserving the telescoping coverage guarantee.
4. **Exact Linear-Chain CRF (`research_gates/`):** Lafferty, McCallum & Pereira (2001) exact global-partition conditional random field trained via `L-BFGS-B` with $`\ell_2`$ regularization; live inference exposes *only* `prefix_last_marginal` so interior smoothed marginals never leak future bars.
5. **Dependent-Return Multiple-Testing Inference (`evaluation/`):** Implements **Lo (2002)** autocorrelation-adjusted Sharpe ratio, **Politis–White (2004) / Patton–Politis–White (2009)** automatic stationary block-length selection, **Politis–Romano (1994)** circular stationary bootstrap, Bartlett HAC standard errors, and **Romano–Wolf (2005)** monotone stepdown FWER $`p`$-values.
6. **TA-08 Causal Perturbation Harness (`evaluation/causal/`):** Four automated causal audits (`publication_check`, `future_perturbation_check`, `check_outage_denial`, `perturb_after`) proving instrumented as-of access compliance, byte-identical pre-cutoff output digests under future perturbation, and fail-closed `abstain`/`missing` behavior under injected 429/timeout/denial outages.
7. **12-Stage Signal Governance Pipeline (`signal_governance/`):** Enforces 12 ordered fail-closed stages (`neutralization`, `ic_test`, `purged_cross_validation`, `deflated_sharpe`, `correlation_gate`, `marginal_contribution`, `cost_capacity`, `regime_conditioned`, `paper_trading`, `decay_monitor`, `trial_registry`, `governance_snapshot`).
8. **Source-Bound Shadow Allocator , Cross-Exchange Crypto Arbitrage Simulator , and Fail-Closed Public Leak Gate :**
9. computes Brier-skill dependence-adjusted OOS reliability, PIT cross-sectional factor neutralization, shared-interval OOS sleeve covariance, and signed shadow polytope allocation comparing continuous QP against AFW (`AUTHORITY = {"score": False, "rank": False, "sizing": False, "orders": False}`).
10. (Issue #113) simulates exact 34-digit `Decimal` prefunded cross-exchange spot arbitrage via full book depth-walks, freshness/leg-skew policies, quote-paid taker fees, and dwell/hysteresis opportunity lifecycles (refusing to mark transfer-dependent paths immediately executable).
11. scans JSON, HTML, JS, PDF text, and file names against **12 fail-closed rules** (`owner_key`, `owner_label`, `owner_token`, `sizing_key`, `canary`, `secret`, `server_path`, `credential`, `account_number`, `private_hash`, `file_name`, `unscannable`), blocking publication on any match while recording counts only (never echoing leaked values).

## 2. Algorithm Specification

### `bc_indicator_engine` — 259 Registered Calculation Specs (Verified Live)

| Category Key | Registered Specs | Publication Scope | Notes |
| --- | --- | --- | --- |
| `oscillators` | 61 | `internal_test_only` | RSI/Stochastic/WaveTrend/Fisher/SVAPO/etc. |
| `momentum` | 40 | `internal_test_only` | TSI, MACD variants, QStick, ROC, etc. |
| `volume` | 35 | `internal_test_only` | OBV, VPT, Twiggs MF, PVI/NVI, Amihud, etc. |
| `volatility` | 32 | `internal_test_only` | ATR, Keltner, STARC, Bollinger, Ulcer, etc. |
| `moving_averages` + `moving-averages` | 30 + 2 | `internal_test_only` | KAMA, ZLEMA, Eight-MA, Hull, TEMA, etc. |
| `trend` | 25 | `internal_test_only` | Supertrend, VHF, Aroon, ADX, etc. |
| `levels_pivots` + `levels-pivots` | 14 + 2 | `internal_test_only` | Tirone, pivots, COG channels, etc. |
| `statistics` | 10 | `internal_test_only` | Linear regression, z-score, correlation, etc. |
| `cycles` | 7 | `internal_test_only` | Ehlers / cycle oscillators |
| `pattern` | 1 | `internal_test_only` | Pattern helper |
| **Total** | **259** | **250 standard + 9 `private_research` (`_v2`)** | Personal bot pins an isolated **198-study** subset |

### Key Governance Contracts & Defaults

- **`CPCVConfig`:** `n_groups = 6`, `n_test_groups = 2` ($`\binom{6}{2} = 15`$ splits, $`\binom{5}{1} = 5`$ reconstructed paths), `purge = 5`, `embargo = 5`, `min_train = 30`, `min_test = 8`.
- **`ACIConfig`:** `alpha = 0.10`, `gamma = 0.005`, `min_calibration = 30`, `window = 500`, `purge = 5`, `embargo = 5`.
- **`fit_crf`:** Requires $`\ge 30`$ mature frozen outcomes and $`\ge 2`$ distinct states; default `n_states = 3`, `l2 = 0.01`, `max_iter = 150`.
- **`romano_wolf_returns`:** Default `samples = 999`, `alpha = 0.05`, `alternative = "greater"`, complete joint rows only (`missing_returns_imputed = False`).
- **:** 34-digit `Decimal` precision (`_PREC = 34`); 23 explicit rejection reason codes (`REASON_STALE_BUY_LEG`, `REASON_LEG_SKEW`, `REASON_INSUFFICIENT_DEPTH`, `REASON_TRANSFER_SETTLEMENT_UNPRICED`, etc.).

## 3. Mathematical Formulation

### 3.1 Event-Aware CPCV & Exact Average Uniqueness (`advanced_research/`)

For $`n`$ labeled events with start/end windows $`[a_i, b_i]`$ ($`b_i \gt a_i`$), let $`c(t) = \sum_{j=1}^n \mathbf{1}_{[a_j, b_j)}(t)`$ be the piecewise-constant concurrency on the sorted unique boundary grid. Each event's exact time-weighted average uniqueness is:

```math
u_i = \frac{1}{b_i - a_i} \int_{a_i}^{b_i} \frac{1}{c(t)}\,dt. \tag{1}
```

With $`N`$ contiguous groups and $`k`$ held-out test groups per split, there are $`S = \binom{N}{k}`$ splits and $`P = \binom{N-1}{k-1}`$ complete backtest paths. For each split, any training observation $`j`$ whose closed label window $`[a_j, b_j]`$ intersects a merged test window $`[L, U]`$ ($`b_j \ge L \land a_j \le U`$), falls within $`\pm\text{purge}`$ rows, or starts within `embargo` rows after the test block's latest end $`\max_{i \in \text{test}} b_i`$ is removed.

### 3.2 Adaptive Conformal Inference (`research_gates/`)

For each issued forecast $`\hat{y}_t`$ at `feature_index` $`i_t`$, let the purged/embargoed calibration set be $`\mathcal{C}_t = \{s : t_{\text{avail},s} \lt t_{\text{pred},t},\; e_s \lt i_t - \text{purge},\; e_s + \text{embargo} \lt i_t\}`$ (capped to last `window = 500` residuals $`r_s = \vert y_s - \hat{y}_s\vert`$). Each newly matured event updates $`\alpha_t`$ exactly once:

```math
\alpha_{t+1} = \alpha_t + \gamma\big(\alpha - \operatorname{err}_s\big), \qquad \operatorname{err}_s = \mathbf{1}_{\{y_s \notin [\hat{y}_s - q_s,\; \hat{y}_s + q_s]\}}. \tag{2}
```

Using extended unclipped order statistics with rank $`k_t = \lceil (\vert \mathcal{C}_t\vert + 1)(1 - \alpha_t) \rceil`$:

```math
q_t = \begin{cases} +\infty \;(\texttt{UNBOUNDED}), & k_t > |\mathcal{C}_t| \;\lor\; \alpha_t \le 0, \\ -\infty \;(\texttt{EMPTY}), & k_t \le 0 \;\lor\; \alpha_t \ge 1, \\ r_{(k_t)} \;(\texttt{AVAILABLE}), & 1 \le k_t \le |\mathcal{C}_t|. \end{cases} \tag{3}
```

### 3.3 Exact Linear-Chain CRF (`research_gates/`)

For feature sequence $`X \in \mathbb{R}^{T \times F}`$, emission weights $`W \in \mathbb{R}^{F \times K}`$, and transition matrix $`A \in \mathbb{R}^{K \times K}`$ ($`E_t = X_t W`$):

```math
P(y_{1:T} \mid X; W, A) = \frac{1}{Z(X)} \exp\!\left(\sum_{t=1}^T E_{t, y_t} + \sum_{t=1}^{T-1} A_{y_t, y_{t+1}}\right), \qquad \ln Z(X) = \operatorname{logsumexp}_k f_T(k), \tag{4}
```

minimizing $`\ell_2`$-regularized negative conditional log-likelihood $`\frac{1}{N}\sum_{s} (\ln Z(X^{(s)}) - \text{score}(y^{(s)})) + \frac{\lambda_2}{2}(\Vert W\Vert _F^2 + \Vert A\Vert _F^2)`$ via exact forward–backward node/edge marginal expectations (`L-BFGS-B`).

### 3.4 Lo Sharpe, Politis–White–Patton Block Length, HAC & Romano–Wolf Stepdown

- **Lo (2002) Finite-Horizon Sharpe:** With period Sharpe $`\widehat{\mathrm{SR}}_1`$ and sample autocorrelations $`\hat{\rho}_k`$ over $`q`$ periods/year:

```math
\widehat{\mathrm{SR}}_{\mathrm{Lo}}(q) = \frac{q\,\widehat{\mathrm{SR}}_1}{\sqrt{q + 2\sum_{k=1}^{q-1} (q - k)\hat{\rho}_k}}. \tag{5}
```

- **Politis–White (2004) / Patton–Politis–White (2009) Optimal Stationary Block Length:** With flat-top trapezoidal kernel $`\lambda(k/M) = \min(1, 2(1 - k/M))`$, $`G = 2\sum_{k=1}^M \lambda(k/M)\,k\,\hat{\gamma}(k)`$, and long-run variance $`\hat{\sigma}_\infty^2 = \hat{\gamma}(0) + 2\sum_{k=1}^M \lambda(k/M)\hat{\gamma}(k)`$:

```math
\hat{b}_{\mathrm{opt}} = \operatorname{clip}\!\left(\left(\frac{G^2 n}{\hat{\sigma}_\infty^4}\right)^{1/3},\; 1,\; \lceil \min(3\sqrt{n}, n/3)\rceil\right). \tag{6}
```

- **Bartlett HAC SE & Romano–Wolf (2005) Monotone Stepdown:** Using circular geometric-block stationary bootstrap draws $`b = 1, \dots, B`$ of centered returns $`\tilde{r}_t = r_t - \bar{r}`$, studentized $`t`$-statistics $`t_j^{(b)} = \bar{\tilde{r}}_j^{(b)} / \widehat{\mathrm{SE}}_{\mathrm{HAC},j}^{(b)}`$, sorted in descending order $`t_{(1)} \ge \dots \ge t_{(m)}`$:

```math
\tilde{p}_{(r)} = \max\!\left(\tilde{p}_{(r-1)},\; \frac{1 + \sum_{b=1}^B \mathbf{1}\!\left\{\max_{j \ge r} t_{(j)}^{(b)} \ge t_{(r)}\right\}}{B + 1}\right), \qquad \tilde{p}_{(0)} = 0. \tag{7}
```

### 3.5 Shadow OOS Reliability & Cross-Exchange Arbitrage Net Spread

- **OOS Reliability Heuristic (`v3_allocation.reliability_from_oos`):** Over $`N`$ purged OOS events with positive-autocorrelation inflation $`I = 1 + 2\sum_{k=1}^{\min(N/2, 10)} \max(0, \hat{\rho}_k)(1 - k/N)`$ and effective sample size $`N_{\text{eff}} = N / I`$:

```math
R_{\text{OOS}} = \max\!\left(0,\; 1 - \frac{\mathrm{Brier}}{0.25}\right) \cdot q_{\text{data}} \cdot d_{\text{drift}} \cdot \min\!\left(1,\; \frac{N_{\text{eff}}}{N_{\min}}\right). \tag{8}
```

- **Cross-Exchange Spot Arbitrage Kernel :** Walking exact quantity $`Q`$ on buy asks (`quote_buy`) and sell bids (`quote_sell`) with quote-paid taker fees $`f_b, f_s`$ and explicit rebalancing/latency cost $`C_{\text{other}}`$:

```math
\text{Outlay} = Q_{\text{buy}}(1 + f_b), \qquad \text{Proceeds} = Q_{\text{sell}}(1 - f_s), \qquad \text{NetBps} = 10^4 \cdot \frac{\text{Proceeds} - \text{Outlay} - C_{\text{other}}}{\text{Outlay}}. \tag{9}
```

## 5. Governance & Research Firewall

- **Status:** Production Infrastructure & Fail-Closed Governance (publication = "internal_test_only" for all 259 indicator specs; shadow_only = True / live_execution = False for governance & v3_allocation)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Gibbs, I., & Candès, E. (2021). *Adaptive Conformal Inference Under Distribution Shift* (`arXiv:2106.00170v3`). Local PDF: `adaptive-conformal-inference-arxiv-2106.00170v3.pdf`.
2. Xu, C., & Xie, Y. (2023). *Conformal Prediction for Time Series*. DOI: `10.1109/tpami.2023.3272339`. Local PDF: `xu-conformal-prediction-time-series-2023.pdf`.
3. Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023). *Conformal Prediction Beyond Exchangeability*. DOI: `10.1214/23-AOS2276`. Local PDF: `barber-candes-ramdas-tibshirani-conformal-beyond-exchangeability-2023.pdf`.
4. Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015). *The Probability of Backtest Overfitting* (CSCV/PBO). Local PDF: `probability-of-backtest-overfitting-2015.pdf`.
5. Bailey, D. H., & López de Prado, M. (2014). *The Deflated Sharpe Ratio*. Local PDF: `deflated-sharpe-ratio-2014.pdf`.
6. Romano, J. P., & Wolf, M. (2005). *Stepwise Multiple Testing as Formalized Data Snooping*. Econometrica 73(4), 1237–1282. DOI: `10.1111/j.1468-0262.2005.00615.x`. Local PDF: `romano-wolf-stepwise-multiple-testing-data-snooping-2005.pdf`.
7. Politis, D. N., & White, H. (2004). *Automatic Block-Length Selection for the Dependent Bootstrap*. DOI: `10.1081/ETC-120028836`. Local PDF: `politis-white-automatic-block-length-dependent-bootstrap-2004.pdf`.
8. Patton, A., Politis, D. N., & White, H. (2009). *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap"*. DOI: `10.1080/07474930802459016`. Local PDF: `patton-politis-white-automatic-block-length-correction-2009.pdf`.
9. Lo, A. W. (2002). *The Statistics of Sharpe Ratios*. Local PDF: `v05-the-statistics-of-sharpe-ratios.pdf`.
10. Makarov, I., & Schoar, A. (2020). *Trading and Arbitrage in Cryptocurrency Markets*. Local PDF: `makarov-schoar-2018.pdf`.
11. Crépellière, T., Pelster, M., & Zeisberger, S. (2023). *Arbitrage in the Market for Cryptocurrencies*. Local PDF: `crypto-arbitrage-market-2022.pdf`.
12. Zhang, F., Li, Z., Peng, S., & Chen, Y. (2026). *When Alpha Disappears: A One-Switch Benchmark for Decision-Time Leakage in Financial Time-Series*. Local PDF: `when-alpha-disappears-arxiv-2605.23959v1.pdf`.
13. López de Prado, M. (2018). *Advances in Financial Machine Learning* (Ch. 4 Average Uniqueness, Ch. 7 & Ch. 12 CPCV). Wiley.
14. Lafferty, J., McCallum, A., & Pereira, F. (2001). *Conditional Random Fields: Probabilistic Models for Segmenting and Labeling Sequence Data*. ICML 2001, 282–289.
15. Politis, D. N., & Romano, J. P. (1994). *The Stationary Bootstrap*. JASA 89(428), 1303–1313. DOI: `10.1080/01621459.1994.10476870`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026aeacus,
  author      = {{Black Candle Research}},
  title       = {Aeacus: Indicator Calculation Engine \& Scanner Research Governance, Validation, Shadow Allocation \& Arbitrage},
  institution = {Black Candle Research},
  number      = {BCR-WP-199},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/indicator-engine-and-governance/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-198 Vesta](../06-research-algorithms-and-rounds/round18-u6-9m-1m-intraday-stopgap-audit-and-hydra-ultra-12h-stdlib.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-200 Euterpe →](./phase-1-signal-decomposition-mssa.md)
