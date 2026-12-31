[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Kratos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round2-d-5m-shock-continuation/)

# BCR-WP-100 · Kratos

**Round 2 Family D — 5-Minute Shock Continuation & Bipower Jump Confirmation**

*Kratos — The Post-Shock Momentum Verifier*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-100` |
| **Designation** | **Kratos** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 5-minute intraday realized variance/bipower aggregation feeding 4-hour decision bars (H_conf = 2 bars = 8h confirmation wait) |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Kratos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round2-d-5m-shock-continuation/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

High-frequency cryptocurrency markets exhibit frequent intraday price jumps and asymmetric semivariance bursts (Scaillet, Treccani & Trevisan, 2018; Barndorff-Nielsen & Shephard, 2004). Naive immediate dip-buying after crashes suffers catastrophic catching-a-falling-knife losses, whereas waiting for post-shock stabilization might separate exhausted liquidations from ongoing cascades.

Family D posed a two-stage empirical test:

> *Using 5-minute realized positive semivariance ($`\text{RV}^+`$), negative semivariance ($`\text{RV}^-`$), and bipower variation ($`\text{BV}`$) aggregated to 4-hour bars, does directional persistence across a $`H_{\text{conf}} = 2`$-bar (8-hour) confirmation window after a qualifying jump shock predict subsequent 48-hour net continuation beyond a simple trend + volatility model — and generate positive risk-adjusted spot returns after `80 bp/side` friction?*

## 2. Algorithm Specification

- **Inputs (strictly causal 5-minute returns aggregated onto 4-hour bar windows):**
- $`M = 48`$ five-minute log returns $`\{r_{t,m}\}_{m=1}^{48}`$ inside each 4-hour bar $`t`$.
- Realized variance $`\text{RV}_t`$, positive semivariance $`\text{RV}_t^+`$, negative semivariance $`\text{RV}_t^-`$, and bipower variation $`\text{BV}_t`$.
- Lagged EWMA of bipower variation $`\text{EWMA}_{94}(\text{BV})_{t-1}`$ (roughly 15.7-day half-life/span baseline continuous variance).
- **Shock Event & Confirmation Rule:**
- Compute the signed-asymmetry-weighted jump intensity $`J_t`$.
- Flag a qualifying shock event whenever $`J_t`$ exceeds the frozen causal threshold.
- **Wait $`H_{\text{conf}} = 2`$ completed 4-hour bars (8 hours)** after the shock bar to avoid catching immediate falling knives.
- Require directional persistence confirmation over the 2-bar wait AND a causal 48-hour expected return forecast exceeding round-trip transaction costs before triggering a long entry.
- **Comparators & Controls:**
- `D_C1`: Delayed trend + volatility control without 5m jump/semivariance confirmation features.
- Immediate dip-buy control (entering on the shock bar with $`H_{\text{conf}} = 0`$).
- Cash / no-entry benchmark (`standardized notional`).
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS` primary, `COST_STRESS` secondary, `standardized notional` start, `< 2025-01-01T00:00:00Z`). Historical order-book liquidity was explicitly treated as `UNKNOWN` where L1/L2 depth was unobserved.

## 3. Mathematical Formulation

### 3.1 5-Minute Semivariance & Bipower Variation per 4-Hour Bar

Inside 4-hour bar $`t`$ containing $`M = 48`$ five-minute log returns $`r_{t,1}, \dots, r_{t,M}`$:

```math
\text{RV}_t = \sum_{m=1}^{M} r_{t,m}^2, \qquad \text{RV}_t^+ = \sum_{m=1}^{M} r_{t,m}^2 \mathbf{1}\{r_{t,m} > 0\}, \qquad \text{RV}_t^- = \sum_{m=1}^{M} r_{t,m}^2 \mathbf{1}\{r_{t,m} < 0\} \tag{1}
```

```math
\text{BV}_t = \frac{\pi}{2} \frac{M}{M - 1} \sum_{m=2}^{M} |r_{t,m}|\, |r_{t,m-1}| \tag{2}
```

By Barndorff-Nielsen & Shephard (2004), $`\max(0,\; \text{RV}_t - \text{BV}_t)`$ isolates the non-negative discrete jump-variance component while $`\text{BV}_t`$ estimates continuous integrated variance.

### 3.2 Asymmetry-Weighted Jump Shock Statistic $`J_t`$

Family D combines the directional semivariance imbalance ratio with the jump component normalized by lagged continuous variance:

```math
J_t = \frac{\left|\text{RV}_t^+ - \text{RV}_t^-\right|}{\max(\text{RV}_t,\; \varepsilon)} \times \frac{\max\!\left(0,\; \text{RV}_t - \text{BV}_t\right)}{\max\!\left(\text{EWMA}_{94}(\text{BV})_{t-1},\; \varepsilon\right)} \tag{3}
```

### 3.3 Two-Bar Confirmation & 48-Hour Net Forecast Gate

Given a shock at bar $`t_s`$ ($`J_{t_s} \ge J_{\text{thresh}}`$), evaluate at $`t_c = t_s + H_{\text{conf}}`$ ($`H_{\text{conf}} = 2`$ bars = 8 hours):

```math
\text{Enter Long at } t_c \iff \text{Confirm}(t_s, t_c) = 1 \;\land\; \hat{r}_{48\text{h}}(t_c) > c_{\text{RT}} \tag{4}
```

where $`\hat{r}_{48\text{h}}(t_c)`$ is the causal rolling linear/ridge 48-hour forward log-return forecast and $`c_{\text{RT}}`$ is the modeled round-trip friction hurdle.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`r_{t,m}`$ | $`m`$-th 5-minute log return within 4-hour bar $`t`$ ($`M = 48`$) |
| $`\text{RV}_t, \text{RV}_t^+, \text{RV}_t^-`$ | Realized variance, upside semivariance, and downside semivariance |
| $`\text{BV}_t`$ | Realized bipower variation (continuous variance estimator) |
| $`\text{EWMA}_{94}(\text{BV})_{t-1}`$ | Lagged exponentially weighted moving average of bipower variation (span 94 bars) |
| $`J_t`$ | Directional-asymmetry-weighted jump intensity ratio |
| $`H_{\text{conf}} = 2`$ | Post-shock confirmation delay in 4-hour bars (8 hours) |
| $`\hat{r}_{48\text{h}}(t_c)`$ | Causal 48-hour forward return forecast at confirmation bar $`t_c`$ |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — failed Stage-1 forecast (ΔMSE = -8.20%, p = 0.9013), lost money below standardized notional cash on both BTC and ETH
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* Journal of Financial Econometrics, 2(1), 1–37 (`S21`).
2. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility.* Review of Economics and Statistics, 89(4), 701–720 (`S20`).
3. **Scaillet, O., Treccani, A., & Trevisan, C. (2018).** *High-Frequency Jump Analysis of the Bitcoin Market.* Journal of Financial Econometrics, 18(2), 209–232 (`R668-0071`).
4. **Hansen, P. R., Kim, C., & Kimbrough, W. (2022).** *Periodicity in Cryptocurrency Volatility and Liquidity.* Journal of Financial Econometrics (`R668-0191`).
5. **Badshah, I., Frijns, B., Knif, J., & Tourani-Rad, A. (2016).** *Asymmetries of the Intraday Return-Volatility Relation.* International Review of Financial Analysis, 48, 182–192.
6. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Review of Economics and Statistics, 97(3), 683–697 (`R668-0227`). DOI: `10.1162/rest_a_00503`.
7. **Barndorff-Nielsen, O. E., Kinnebrock, S., & Shephard, N. (2010).** *Measuring Downside Risk — Realised Semivariance.* In *Volatility and Time Series Econometrics*, Oxford University Press. DOI: `10.1093/acprof:oso/9780199549498.003.0007`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026kratos,
  author      = {{Black Candle Research}},
  title       = {Kratos: Round 2 Family D — 5-Minute Shock Continuation \& Bipower Jump Confirmation},
  institution = {Black Candle Research},
  number      = {BCR-WP-100},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round2-d-5m-shock-continuation/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-099 Eos](./round2-c-seasonal-page-cusum.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-101 Eirene →](./round2-e-ledoit-wolf-erc-netting.md)
