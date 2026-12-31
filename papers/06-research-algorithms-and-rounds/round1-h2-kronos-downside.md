[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Tartarus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round1-h2-kronos-downside/)

# BCR-WP-095 · Tartarus

**Round 1 H2: Calibrated Kronos-128 Downside Smooth Sizer vs Volatility Controls**

*Tartarus — The Calibrated Downside-Abyss Sizer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-095` |
| **Designation** | **Tartarus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC completed Kraken bars for signal & d = 6 (24h) downside target; 1-minute UTC bars for fills (repaired in R2 to available_ts + tier_delay eliminating 412 pre-receipt early fills) |
| **Universe** | Kraken spot BTC/USD |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Tartarus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round1-h2-kronos-downside/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Prior Black Candle Kronos gates (`>= 2/10` paths below `-2%`) acted as harsh binary vetoes that sacrificed `34.8%` of parent upside (`standardized notional` missed winners). **Round 1 Hypothesis 2 (`H2`)** tested whether **statistically calibrating** `NeoQuasar/Kronos-base` (`ctx128`, `T=0.6`, `S=10` paths) alongside causal `EWMA94` volatility to predict 24-hour (`6`-bar) `-2%` terminal losses, and mapping that probability to a **smooth bounded `[0.25, 1.00]` entry multiplier**, adds genuine skill and economic value once trailing volatility is already available.

**Strict Holdout & Pretraining Disclosure:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `holdout_packets_opened = 0`, `deployment_authority = false`). Even though `NeoQuasar/Kronos-base`'s pretraining corpus may overlap `2015–2024` crypto data (undisclosed upstream), Kronos still failed to add positive skill over causal `EWMA94` volatility.

## 2. Algorithm Specification

### 2.1 Target, Features & Calibrated Logistic Model

- **Observed 24h Downside Event ($`d = 6`$ bars = `86,400 s`):** $`D_t = \mathbf{1}\!\left[(C_{t+6} - C_t)/C_t \le -0.02\right]`$ computed strictly from observed Kraken 4h closes (never repaired or synthetic Kronos bars).
- **Kronos Signal (`ctx128`, `S = 10` paths):** Counts forecast paths finishing $`\le 0.98 C_t`$ at step $`t + 6`$, transformed via Jeffreys-smoothed empirical logit $`\tilde{q}_t`$ to avoid $`\pm\infty`$ at $`k \in \{0, 10\}`$.
- **Nested Models (`L2 = 1.0`, purged annual walk-forward with 30-day embargo & $`d = 6`$ maturation purging):**
- `M0`: Trailing base rate;
- `M1_ewma94_vol_only` (Primary Volatility Reference): $`\ln \hat{\sigma}_{\text{EWMA94}, t}`$ alone;
- `M1b_kronos667_ewma97_gaussian`: Uncalibrated zero-drift Gaussian $`\Phi(-0.02 / (\sqrt{6}\hat{\sigma}_{\text{EWMA97},t}))`$;
- **`M2_ewma94_plus_kronos128` (Primary H2):** `[Z(ln sigma_ewma94), Z(q_tilde_t)]`.
- **Smooth Bounded Purchase Multiplier (`[0.25, 1.00]`):** Replaces binary vetoes (`H2_C5a`) with a linear ramp down from `1.00` to `0.25` as predicted downside probability exceeds the fold's trailing base rate $`\bar{p}_{\text{fold}}`$ over span $`\tau_{\text{span}} = 0.25`$.

### 2.2 Controls & Sensitivities (`19` Portfolio Arms)

- **Key Comparators:** `H2_C1` (unfiltered), `H2_C2` (Kronos-availability-matched), **`H2_C7` (`EWMA94`-only driving the exact same smooth `[0.25, 1.00]` rule — zero Kronos)**, **`H2_C6` (`kronos667` `EWMA97` Gaussian `>= 0.20` veto — zero Kronos)**, `H2_C3` (`CTRL_RV60`), `H2_C4b/c` (`Moreira–Muir` causal `inv_vol` / `inv_var`), `H2_C4d` (`Busseti RCK`, $`\alpha=0.80, \beta=0.05`$), `H2_C5a/b` (old Kronos binary veto / half-size).
- **Sensitivities:** `H2_S1a/b/c` (`ctx256`, `ctx512`, `zerovol_ctx256`), `H2_S2` (tie-pooled CORP isotonic calibration), `H2_S3` (excluding OHLC-inconsistent Kronos origins), `H2_S4` (expanding within-fold $`d=6`$ online recalibration).

## 3. Mathematical Formulation

### 3.1 Jeffreys-Smoothed Kronos Downside Logit & Calibrated Logistic Regression

Given $`S = 10`$ Kronos 6-bar-ahead close draws $`\{\hat{C}_{t+6}^{(s)}\}_{s=1}^{S}`$ at origin $`t`$:

```math
k_t = \sum_{s=1}^{S} \mathbf{1}\!\left[\hat{C}_{t+6}^{(s)} \le 0.98\, C_t\right], \qquad \tilde{q}_t = \ln\!\left(\frac{k_t + 0.5}{S + 0.5 - k_t}\right) = \ln\!\left(\frac{k_t + 0.5}{10.5 - k_t}\right). \tag{1}
```

Standardizing features strictly on purged training folds ($`\text{ddof}=0`$) and fitting L2-penalized logistic regression ($`\lambda = 1.0`$, intercept unpenalized):

```math
\operatorname{logit}\!\big(\hat{p}_t^{\text{M2}}\big) = b_0 + b_1\, Z\!\big(\ln \hat{\sigma}_{\text{EWMA94}, t}\big) + b_2\, Z(\tilde{q}_t), \qquad \hat{p}_t^{\text{M2}} = \frac{1}{1 + \exp(-\operatorname{logit}(\hat{p}_t^{\text{M2}}))}. \tag{2}
```

### 3.2 Smooth Bounded `[0.25, 1.00]` Multiplier & Volatility Controls

Let $`\bar{p}_{\text{fold}}`$ be the strictly prior purged training base rate of $`D_t`$ and $`\tau_{\text{span}} = 0.25`$:

```math
u_t = \operatorname{clip}\!\left(1 - \frac{\max\!\big(0,\; \hat{p}_t - \bar{p}_{\text{fold}}\big)}{\tau_{\text{span}}},\; 0,\; 1\right), \qquad m_{\text{H2}}(t) = 0.25 + 0.75\, u_t \in [0.25, 1.00]. \tag{3}
```

- **`H2_C7` (Zero-Kronos Mirror):** Evaluates the exact same $`m_{\text{H2}}(t)`$ substituting $`\hat{p}_t^{\text{M1}}`$ (`EWMA94` alone).
- **`H2_C6` (`kronos667` `EWMA97` Gaussian Veto):** Vetoes entry iff $`\Phi\!\left(\frac{-0.02}{\sqrt{6}\,\hat{\sigma}_{\text{EWMA97}, t}}\right) \ge 0.20`$.
- **Moreira–Muir / Cederburg Causal Controls (`H2_C4b/c`):** $`m_t^{\text{inv-vol}} = \operatorname{clip}(c_t / \hat{\sigma}_t, 0.25, 1.00)`$ and $`m_t^{\text{inv-var}} = \operatorname{clip}(c_t / \hat{\sigma}_t^2, 0.25, 1.00)`$ with $`c_t`$ calibrated strictly on `< t`, scored via Cederburg certainty equivalent return $`\text{CER}_{\gamma=5}`$.
- **Busseti, Ryu & Boyd (2016) Risk-Constrained Kelly (`H2_C4d`):** $`\lambda = \ln\beta / \ln\alpha = \ln(0.05)/\ln(0.80) \approx 13.425`$, imposing $`\mathbb{E}[(1 + b^\top r)^{-\lambda}] \le 1`$.

## 4. Symbol Glossary

| Symbol |
| --- |
| $`D_t`$ |
| $`k_t, S, \tilde{q}_t`$ |
| $`\hat{\sigma}_{\text{EWMA94}, t}, \hat{\sigma}_{\text{EWMA97}, t}`$ |
| $`\hat{p}_t^{\text{M1}}, \hat{p}_t^{\text{M2}}`$ |
| $`\tau_{\text{span}}, m_{\text{H2}}(t)`$ |

## 5. Governance & Research Firewall

- **Status:** FALSIFIED & REJECTED (Tier D) — failed Stage 1 (BSS = -0.2052% vs EWMA94, p_raw = 0.5489, p_Holm = 1.0000) and Stage 2.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Moreira, A., & Muir, T. (2017)** & **Cederburg, S., O'Doherty, M. S., Wang, F., & Yan, X. (2020).** *Volatility-Managed Portfolios* & *On the Performance of Volatility-Managed Portfolios.* —
2. **Busseti, E., Ryu, E. K., & Boyd, S. (2016).** *Risk-Constrained Kelly Gambling.*
3. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.*
4. **Dimitriadis, T., Gneiting, T., & Jordan, A. I. (2020).** *Evaluating Probabilistic Classifiers: Reliability Diagrams and Score Decompositions* (CORP isotonic calibration).
5. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017)** & **Bailey & López de Prado (2014).** PBO & DSR. —
6. **Shi, Y., Fu, Y., Chen, S., Zhao, Z., Xu, W., Zhang, Y., & Li, J. (2025 / AAAI 2026).** *Kronos: A Foundation Model for the Language of Financial Markets.* `arXiv:2508.02739`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tartarus,
  author      = {{Black Candle Research}},
  title       = {Tartarus: Round 1 H2: Calibrated Kronos-128 Downside Smooth Sizer vs Volatility Controls},
  institution = {Black Candle Research},
  number      = {BCR-WP-095},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round1-h2-kronos-downside/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-094 Tyche](./round1-h1-competing-risk.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-096 Eris →](./round1-h3-kronos-disagreement-conformal.md)
