[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Rhadamanthus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/p150-q-brt-quality-veto/)

# BCR-WP-092 · Rhadamanthus

**P150 7-Day Persistence Quality Veto (Q = B · R · T)**

*Rhadamanthus — The Tri-Factor Quality Veto Judge*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-092` |
| **Designation** | **Rhadamanthus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC completed Kraken bars (14,400 s) for feature extraction & 42-bar (7-day) barrier evaluation; 1-minute UTC bars for execution & stops |
| **Universe** | Primary native BTC/USD (2015–2024, primary lead span19 2019–2024, 315 raw breakouts / 81 spaced nonoverlapping 7-day primary BTC events); 7-altcoin Kraken panel (ETH, LTC, XRP, ADA, LINK, DOT, SOL, 2,899 total sealed OOF forecasts) |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Rhadamanthus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/p150-q-brt-quality-veto/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Following the rejection of static volatility and loss-budget sizing overlays in Studies 1–4, Study 5 tested a structural breakout-quality hypothesis: **do sustained, orderly climbs over the preceding 7 days (`42` four-hour bars) produce higher 7-day post-breakout continuation probability than isolated single-bar spikes?**

The study constructed a bounded three-factor persistence score $`Q = B \cdot R \cdot T \in [0, 1]`$ rewarding:

- **$`B`$ (Breadth / Gain Dispersion):** gains distributed smoothly across multiple positive bars rather than concentrated in one candle;
- **$`R`$ (Recency):** short cumulative time spent below running 7-day highs;
- **$`T`$ (Tail Safety):** absence of extreme fourth-power downside shocks.

$`Q`$ was added to a 3-feature baseline L2 logistic regression (`clearance`, `strength`, `RV60`) predicting a 7-day asymmetric barrier (`+4 ATR` close without breaching `-2 ATR` low), and evaluated as an entry veto (`shadow`: admit iff $`p_{\text{aug}} \ge p_{\text{simple}}`$) on the canonical `RV60` P150 account.

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Inputs & Features (Strictly Causal Through Signal Close $`i`$)

- **3-Feature Baseline (`simple`):**
- `clearance`: breakout distance $`(C_i - \max_{m \in [i-150,\,i-1]} H_m) / A_{i-1}^{\text{lag}}`$ normalized by prior-bar capped 500-bar Wilder ATR14.
- `strength`: candle strength $`\max(0, B_{\text{bar}}) \cdot Q_{\text{loc}}`$.
- `rv`: annualized 60-bar sample volatility $`\text{RV60}_i = \sqrt{2191.5}\cdot\text{SD}_{\text{ddof}=1}(r_{i-59 \dots i})`$.
- **Augmented Feature (`aug`):** `simple` + `score` ($`Q_i = B_i \cdot R_i \cdot T_i`$).
- **Ablation & Extended Controls:** `without_B` ($`R \cdot T`$), `without_R` ($`B \cdot T`$), `old` (`simple` + 9 legacy bar/trend covariates: `body`, `location`, `wick`, `compress`, `expand`, `volume`, `efficiency`, `daily`, `confirmation`), `old_aug`, and historical base rate `p_rate`.

### 2.2 Training Cadence, Embargo & Veto Rules

- **Annual Chronological Folds (`2019–2024`):** Fitted once per January 1 using only spaced (`> 42` bars apart) primary BTC breakouts whose full 7-day outcome window ended strictly before `Jan 1 - 30 days`.
- **Fallback Guard:** If $`n \lt 30`$ or $`\min(k, n-k) \lt 5`$, fall back to Laplace-smoothed base rate $`(1+k)/(n+2)`$.
- **Decision Arms Evaluated on Canonical `RV60` Execution Engine:**
- `rv60`: Unfiltered benchmark (`41` BTC `span19` paper buys).
- `shadow` (primary veto): Admit entry iff $`\hat{p}_{\text{aug}} \ge \hat{p}_{\text{simple}}`$ (or fold fallback).
- `matched` (admission-rate control): Admit iff $`\hat{p}_{\text{simple}} \ge \tau_y`$, where $`\tau_y`$ matches `shadow`'s strictly prior BTC historical admission rate.
- `donor` (placebo): Randomly replays strictly prior trend-block admission bit-patterns keyed by deterministic SHA-256 hash.
- Passive/exposure controls: `cash`, `passive`, `weight_hold`.

## 3. Mathematical Formulation

### 3.1 The 7-Day Persistence Quality Score ($`Q = B \cdot R \cdot T`$)

Given the trailing standardized notional $ completed 4-hour closes $`C_{i-42}, C_{i-41}, \dots, C_i`$ , let $`u_m = \max(0, r_m)`$, $`s = \sum_{m=1}^{42} u_m`$, and $`e = \sum_{m=1}^{42} r_m^2`$:

1. **Breadth ($`B`$, Normalized Inverse Herfindahl Index of Positive Returns):**

```math
B = \operatorname{clip}\!\left(\frac{42}{41}\left[1 - \frac{\sum_{m=1}^{42} u_m^2}{\left(\sum_{m=1}^{42} u_m\right)^2}\right],\; 0,\; 1\right) \qquad (B = 0 \text{ if } s = 0). \tag{1}
```

1. **Recency ($`R`$, Normalized Running-High Age Complement):** Initialize $`M_0 = C_{i-42}`$, $`\text{age}_0 = 0`$. For $`m = 1, \dots, 42`$, set $`\text{age}_m = 0`$ and $`M_m = C_{i-42+m}`$ if $`C_{i-42+m} \ge M_{m-1}`$, else $`\text{age}_m = \text{age}_{m-1} + 1`$ and $`M_m = M_{m-1}`$. Since $`\sum_{m=1}^{42} m = \frac{42 \times 43}{2} = 903`$:

```math
R = \operatorname{clip}\!\left(1 - \frac{\sum_{m=1}^{42} \text{age}_m}{903},\; 0,\; 1\right). \tag{2}
```

1. **Tail Safety ($`T`$, Fourth-Power Downside Shock Complement):**

```math
T = \operatorname{clip}\!\left(1 - \frac{\sum_{m=1}^{42} \min(r_m,\, 0)^4}{\left(\sum_{m=1}^{42} r_m^2\right)^2},\; 0,\; 1\right) \qquad (T = 1 \text{ if } e = 0). \tag{3}
```

1. **Composite Score:**

```math
Q = B \cdot R \cdot T \in [0, 1]. \tag{4}
```

### 3.2 7-Day Asymmetric Barrier Target & L2 Logistic Model

For signal bar $`i`$ with close $`C_i`$ and Wilder ATR14 $`A_i`$, over the next $`h = 42`$ contiguous 4-hour bars (strictly prior to holdout cut $`t_{i+42} \lt \text{2025-01-01Z}`$):

```math
y_{7\text{d}}(i) = \mathbf{1}\!\left[C_{i+42} \ge C_i + 4 A_i \;\land\; \min_{1 \le k \le 42} L_{i+k} > C_i - 2 A_i\right]. \tag{5}
```

Standardize covariates $`X`$ using training-fold mean $`\mu`$ and population SD $`\sigma`$ ($`\sigma \lt 10^{-12} \mapsto 1`$), clip to $`[-5, +5]`$ to form $`Z = [1, \tilde{X}]`$, and solve the L2-penalized logistic MLE (unpenalized intercept, $`\Lambda = \operatorname{diag}(0, 1, \dots, 1)`$) by Newton–Raphson to step tolerance $`10^{-12}`$:

```math
\hat{\theta} = \arg\min_{\theta} \left\{-\sum_{j=1}^{n}\left[y_j \ln\sigma(Z_j\theta) + (1-y_j)\ln\big(1-\sigma(Z_j\theta)\big)\right] + \frac{1}{2}\,\theta^\top \Lambda \theta\right\}, \tag{6}
```

```math
\hat{p}(i) = \operatorname{clip}\!\big(\sigma(Z_i \hat{\theta}),\; 10^{-6},\; 1 - 10^{-6}\big), \qquad \text{admit}_{\text{shadow}}(i) = \mathbf{1}\!\left[\hat{p}_{\text{aug}}(i) \ge \hat{p}_{\text{simple}}(i)\right]. \tag{7}
```

## 4. Symbol Glossary

| Symbol |
| --- |
| $`u_m, s, e`$ |
| $`B, R, T, Q`$ |
| $`A_i, A_{i-1}^{\text{lag}}`$ |
| $`y_{7\text{d}}(i)`$ |
| $`\sigma(\cdot), \hat{\theta}, \Lambda`$ |
| $`\hat{p}_{\text{aug}}, \hat{p}_{\text{simple}}`$ |

## 5. Governance & Research Firewall

- **Status:** REJECTED & RETIRED (Grade D) for Q = B · R · T and the shadow relative-veto policy; standalone regime cells Tier X. Retain unchanged RV60 as offline benchmark.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.* *JRSS-B*, 69(2), 243–268, DOI `10.1111/j.1467-9868.2007.00587.x`. — (strictly proper Brier scoring framework).
2. **Dimitriadis, T., Gneiting, T., & Jordan, A. I. (2020).** *Evaluating Probabilistic Classifiers: Reliability Diagrams and Score Decompositions.* `arXiv:2008.03033`.
3. **Singh, A., & Joubert, J.** *Does Meta-Labeling Add to Signal Efficacy?* — (meta-labeling / binary entry-veto evaluation).
4. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.*
5. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.*
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* *Econometrica*, 73(4), 1237–1282.
7. **Brier, G. W. (1950).** *Verification of Forecasts Expressed in Terms of Probability.* *Monthly Weather Review*, 78(1), 1–3. DOI `10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2`.
8. **López de Prado, M. (2018).** *Advances in Financial Machine Learning.* Wiley, Chapter 3 (Triple-Barrier Method & Meta-Labeling).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026rhadamanthus,
  author      = {{Black Candle Research}},
  title       = {Rhadamanthus: P150 7-Day Persistence Quality Veto (Q = B · R · T)},
  institution = {Black Candle Research},
  number      = {BCR-WP-092},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/p150-q-brt-quality-veto/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-091 Procrustes](./p150-644-sizing-suite.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-093 Minos →](./p150-trial57-protected-entry-value.md)
