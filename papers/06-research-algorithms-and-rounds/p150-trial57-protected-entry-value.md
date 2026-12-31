[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Minos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/p150-trial57-protected-entry-value/)

# BCR-WP-093 · Minos

**P150 Trial #57: Protected-Entry-Value Ridge Policy (pv_policy) & matched_simple Erratum**

*Minos — The Counterfactual Fork Arbiter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-093` |
| **Designation** | **Minos** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC completed Kraken bars (14,400 s) for signals & counterfactual state-equivalence check; 1-minute UTC bars for fills & protective stops |
| **Universe** | Native BTC/USD (2015–2024, 127 paired forks total, 35 mature 2019–2024 paper decisions, 6 H2-2024 right-censored); 7-altcoin Kraken panel (ETH, LTC, XRP, ADA, LINK, DOT, SOL, 2,899 sealed ridge predictions, 8,959 sequential account rows) |
| **Formal Equations** | 6 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Minos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/p150-trial57-protected-entry-value/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Study 5 showed that a fixed 7-day barrier label (`+4 ATR / -2 ATR`) disagrees with replacement-adjusted economic value `25.7%` of the time (`9/35` mature BTC decisions). **Trial #57** replaced the proxy barrier with the **exact economic counterfactual target**: at each flat eligible P150 breakout $`t_i`$, what is the true wealth difference $`\Delta_i`$ (in basis points) between **Branch A (Take the entry now)** and **Branch B (Skip this single signal and take the next legal opportunity)**, measured at the earliest subsequent bar where both simulated accounts return to identical flat state?

The study tested whether an annual embargoed 3-feature L2 ridge regression (`clearance`, `strength`, `RV60`) could forecast $`\Delta_i`$ out-of-fold and improve `RV60` by vetoing entries with $`\hat{\Delta}_i^{\text{ridge}} \lt 0`$ (`pv_policy`), audited against an admission-rate-matched simple control (`matched_simple`) and a clean-room Lane 7 independent challenger.

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Paired Counterfactual Fork (`Take` vs `Skip-Once`)

At every flat eligible decision bar $`t_i`$ (with starting wealth $`W_0`$):

- **Branch A (`Take`):** Submits the canonical `RV60` buy at $`t_i`$ and follows standard P150 rules thereafter.
- **Branch B (`Skip-Once`):** Skips only signal $`t_i`$ and follows identical canonical `RV60` rules on all subsequent legal signals.
- **5-Condition Flat-Equivalence Convergence Boundary ($`\tau \le t_i + 180\text{d}`$):** Both branches are stepped forward in lockstep until the earliest completed 4-hour bar $`\tau \le T_{\text{cap}}(i) = t_i + 180\text{ days}`$ ($`1{,}080`$ bars) satisfying all 5 conditions:
- Initial intent at $`t_i`$ is resolved;
- $`\text{btc}_A(\tau) = \text{btc}_B(\tau) = 0`$;
- $`\text{pending}_A(\tau) = \text{pending}_B(\tau) = \text{None}`$;
- $`\text{unlock}_A(\tau) \le \tau`$ and $`\text{unlock}_B(\tau) \le \tau`$;
- $`\text{has\_prior\_entry}_A(\tau) = \text{has\_prior\_entry}_B(\tau)`$.
- **Right-Censoring Guard:** Any decision with $`T_{\text{cap}}(i) \ge \text{2025-01-01Z}`$ (`6` H2-2024 BTC decisions) is uniformly right-censored to prevent lookahead across the holdout seal. All `35/35` mature 2019–2024 BTC paper decisions converged cleanly before the 180-day cap (`0%` unresolved).

### 2.2 Chronological Annual Ridge Veto (`pv_policy`) & Controls

- **Features ($`p = 3`$):** `clearance`, `strength`, `rv` (`RV60`), exact QDIR definitions (identical to Study 5's `simple` baseline).
- **Annual January 1 Freeze (`2019–2024`):** Uses only strictly mature prior training forks whose full 180-day cap finished before the 30-day embargo boundary: $`t_j + 180\text{d} \lt \text{Jan 1}(y) - 30\text{d}`$.
- **Fallback Floor:** `< 20` mature training decisions or `< 5` distinct training episodes $`\implies`$ forecast historical training mean and retain `RV60` (`admit = 1`). (`0/6` evaluation folds fell back; training support was `20–52` decisions across `8–28` episodes.)
- **Policy Rule (`pv_policy`):** Skip (`admit = 0`) **if and only if** supported, finite, and $`\hat{\Delta}_i^{\text{ridge}} \lt 0`$ strictly (ties at `0.0` take).
- **Key Comparators:** `rv60` (unfiltered benchmark), `matched_simple` (admission-rate-matched simple baseline calibrated strictly on prior BTC decisions), `p7_mapping` (archived Study 5 `p_simple` mapped to $`\Delta`$), `passive`, `cash`, `weight_hold`.

## 3. Mathematical Formulation

### 3.1 Counterfactual Protected-Entry-Value Target

At flat-equivalence convergence bar $`\tau \le t_i + 180\text{d}`$ (or mark-to-market liquidation at $`T_{\text{cap}}`$ if unconverged):

```math
\Delta_i = 10{,}000 \cdot \frac{W_{\text{liq}}^{A}(\tau) - W_{\text{liq}}^{B}(\tau)}{W_0} \qquad (\text{in basis points, unclipped}). \tag{1}
```

### 3.2 Features & Closed-Form L2 Ridge Estimator

Using causal 4-hour prices through bar $`i`$ and capped 500-bar Wilder ATR14 $`A_{i-1}`$:

```math
x_{i,1} = \frac{C_i - \max_{m \in [i-150,\, i-1]} H_m}{A_{i-1}}, \qquad x_{i,2} = \max\!\left(0,\, \frac{C_i - O_i}{H_i - L_i}\right)\cdot\frac{C_i - L_i}{H_i - L_i}, \qquad x_{i,3} = \sqrt{2191.5}\cdot\operatorname{SD}_{\text{ddof}=1}\!\left(r_{i-59 \dots i}\right). \tag{2}
```

On each annual training set $`\mathcal{T}_y = \{j : t_j + 180\text{d} \lt \text{Jan 1}(y) - 30\text{d}\}`$, compute training-only population moments , standardize and clip to $`[-5, +5]`$:

```math
z_{j,k} = \operatorname{clip}\!\left(\frac{x_{j,k} - \mu_k}{\sigma_k},\; -5,\; +5\right), \qquad Z_{\text{aug}} = \begin{bmatrix} \mathbf{1} & Z \end{bmatrix} \in \mathbb{R}^{n \times 4}. \tag{3}
```

With penalty $`\lambda = 1.0`$ and unpenalized intercept $`\Lambda = \operatorname{diag}(0, 1, 1, 1)`$:

```math
\hat{\theta}_y = \arg\min_{\theta \in \mathbb{R}^4} \left\{\big\|\Delta - Z_{\text{aug}}\theta\big\|_2^2 + \lambda\sum_{k=1}^{3}\theta_k^2\right\} = \left(Z_{\text{aug}}^\top Z_{\text{aug}} + \Lambda\right)^{-1} Z_{\text{aug}}^\top \Delta, \tag{4}
```

```math
\hat{\Delta}_i^{\text{ridge}} = \hat{\theta}_{y,0} + \sum_{k=1}^{3} \hat{\theta}_{y,k} z_{i,k}, \qquad \text{admit}_{\text{pv}}(i) = \mathbf{1}\!\left[\hat{\Delta}_i^{\text{ridge}} \ge 0\right]. \tag{5}
```

### 3.3 Primary Forecast Criterion (Paired MSE Gain)

Comparing against the strictly prior historical training mean $`\bar{\Delta}_y`$:

```math
\text{Paired MSE Gain} = \frac{1}{N}\sum_{i=1}^{N}\left[\left(\Delta_i - \bar{\Delta}_y\right)^2 - \left(\Delta_i - \hat{\Delta}_i^{\text{ridge}}\right)^2\right], \qquad R^2_{\text{OOS}} = 1 - \frac{\sum_{i=1}^{N}(\Delta_i - \hat{\Delta}_i^{\text{ridge}})^2}{\sum_{i=1}^{N}(\Delta_i - \bar{\Delta}_y)^2}. \tag{6}
```

## 4. Symbol Glossary

| Symbol |
| --- |
| $`W_{\text{liq}}^A(\tau), W_{\text{liq}}^B(\tau)`$ |
| $`\Delta_i`$ |
| $`T_{\text{cap}}(i)`$ |
| $`x_{i,1}, x_{i,2}, x_{i,3}`$ |
| $`z_{j,k}, Z_{\text{aug}}`$ |
| $`\Lambda, \hat{\theta}_y`$ |

## 5. Governance & Research Firewall

- **Status:** PERMANENTLY CLOSED & REJECTED (Grade D) for pv_policy (57/57 cumulative P150 rejections); standalone regime cells Tier X. Retain unchanged RV60 as offline benchmark.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Singh, A., & Joubert, J.** *Does Meta-Labeling Add to Signal Efficacy?*
2. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.*
3. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* *Journal of Computational Finance*, 20(4), 39–69, DOI `10.21314/JCF.2016.322`.
4. **Politis, D. N., & White, H. (2004)** & **Patton, A., Politis, D. N., & White, H. (2009).** *Automatic Block-Length Selection for the Dependent Bootstrap.* —
5. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* *Econometrica*, 73(4), 1237–1282.
6. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.*
7. **Hoerl, A. E., & Kennard, R. W. (1970).** *Ridge Regression: Biased Estimation for Nonorthogonal Problems.* *Technometrics*, 12(1), 55–67. DOI `10.1080/00401706.1970.10488634`.
8. **Kish, L. (1965).** *Survey Sampling.* Wiley (Effective sample size $`n_{\text{eff}}`$ under clustered/overlapping episode weights).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026minos,
  author      = {{Black Candle Research}},
  title       = {Minos: P150 Trial #57: Protected-Entry-Value Ridge Policy (pv_policy) \& matched_simple Erratum},
  institution = {Black Candle Research},
  number      = {BCR-WP-093},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/p150-trial57-protected-entry-value/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-092 Rhadamanthus](./p150-q-brt-quality-veto.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-094 Tyche →](./round1-h1-competing-risk.md)
