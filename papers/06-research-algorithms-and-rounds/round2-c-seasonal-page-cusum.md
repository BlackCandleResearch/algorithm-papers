[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Eos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round2-c-seasonal-page-cusum/)

# BCR-WP-099 · Eos

**Round 2 Family C — Seasonal Dependent-Block Page–CUSUM**

*Eos — The Seasonal-Drift Accumulation Herald*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-099` |
| **Designation** | **Eos** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC bars (4h spot candles) |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Eos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round2-c-seasonal-page-cusum/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Breakout parents such as P150 and Donchian channels enter only after price breaches a multi-week high, which can lag gradual drift transitions. Family C tested a standalone, long-only **sequential directional Page–CUSUM entry detector** designed to accumulate sustained positive drift evidence bar by bar while controlling for cryptocurrency time-of-week volatility periodicity:

> *Can a causal Page–CUSUM detector operating on 4h log returns — standardized by lagged volatility and prior-only 42-slot weekly seasonality, with threshold $`h`$ calibrated strictly under dependent circular block resampling (no i.i.d. Gaussian assumption) — discover profitable entries while all five Core parents are flat and outperform a matched-exit, matched-sizing trailing-momentum comparator (`C_C1`) after `80 bp/side` friction?*

## 2. Algorithm Specification

- **Inputs (strictly causal 4h OHLCV series):**
- 4h log returns $`r_t = \ln(C_t / C_{t-1})`$.
- Lagged realized volatility scale $`\hat{\sigma}_{t-1}`$ (causal rolling `RV60` normalized to per-bar units).
- Causal time-of-week seasonal volatility factor $`\hat{s}_{k(t), t-1}`$ indexed by slot $`k(t) \in \{0, 1, \dots, 41\}`$ (`7 days × 6 four-hour bars/day`), estimated exclusively from prior occurrences of slot $`k(t)`$ with shrinkage toward `1.0`.
- **Signal & Entry Rule:**
- Compute standardized innovation $`z_t = \operatorname{clip}\!\left(\frac{r_t}{\hat{\sigma}_{t-1}\, \hat{s}_{k(t), t-1}},\; -z_{\max}, z_{\max}\right)`$.
- Update the one-sided Page–CUSUM statistic $`S_t = \max(0,\; S_{t-1} + \delta z_t - \delta^2 / 2)`$.
- Trigger a long entry whenever $`S_t \ge h_{\text{cal}}`$ (where $`h_{\text{cal}}`$ is calibrated on pre-evaluation training data using dependent block bootstrap to meet a predeclared false-alarm budget), resetting $`S_t \leftarrow 0`$ upon entry.
- **Exit & Sizing (Matched Across Controls):**
- Identical risk-managed exit (ATR trailing stop + Donchian/time exit) and identical `RV60` volatility position sizing shared across `C_P1` and comparators so the test isolates entry-rule alpha cleanly.
- **Comparators & Controls:**
- `C_C1`: Matched-exit, matched-sizing simple trailing-momentum comparator.
- `C_C2`: Plain 4h breakout comparator.
- Exposure-matched Buy-and-Hold benchmark.
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS` primary, `COST_STRESS` secondary, `standardized notional` start, `< 2025-01-01T00:00:00Z`).

## 3. Mathematical Formulation

### 3.1 Causal Seasonally Adjusted Standardized Return

Let $`k(t) \in \{0, \dots, 41\}`$ denote the UTC time-of-week 4h slot of bar $`t`$. Using strictly prior bars $`\{j \lt t : k(j) = k(t)\}`$, let $`\hat{s}_{k(t), t-1}`$ be the shrunk slot-level volatility multiplier (normalized across all 42 slots to mean `1.0`). The winsorized standardized return is:

```math
z_t = \operatorname{clip}\!\left(\frac{\ln(C_t / C_{t-1})}{\max(\hat{\sigma}_{t-1}\, \hat{s}_{k(t), t-1},\; \varepsilon)},\; -z_{\max},\; z_{\max}\right) \tag{1}
```

### 3.2 Page–CUSUM Sequential Evidence Statistic

For a predeclared alternative positive drift magnitude $`\delta \gt 0`$ (log-likelihood ratio under unit-variance Gaussian increments $`\mathcal{N}(\delta, 1)`$ vs. $`\mathcal{N}(0, 1)`$), the Page–CUSUM recursion is:

```math
S_0 = 0, \qquad S_t = \max\!\left(0,\; S_{t-1} + \delta z_t - \frac{\delta^2}{2}\right) \tag{2}
```

An entry signal fires at the stopping time:

```math
\tau = \inf\left\{t \ge 1 : S_t \ge h_{\text{cal}}\right\} \tag{3}
```

### 3.3 Dependent-Block False-Alarm Calibration

Because 4h crypto returns exhibit strong volatility clustering and heavy tails, $`h_{\text{cal}}`$ is **not** set via i.i.d. Siegmund approximations. Instead, on strictly pre-evaluation training residuals $`\{z_u^{\text{train}}\}`$, blocks of length $`L`$ (chosen via Politis–White automatic block-length selection) are resampled to form $`B`$ null paths $`\{\tilde{z}^{(b)}\}_{b=1}^B`$, and $`h_{\text{cal}}`$ is solved as the smallest threshold whose empirical average run length (ARL) / false-alarm rate under the dependent null satisfies the frozen false-alarm budget $`\alpha_{\text{FA}}`$:

```math
h_{\text{cal}} = \inf\left\{h > 0 : \frac{1}{B} \sum_{b=1}^B \mathbf{1}\!\left\{\max_{1 \le u \le T_{\text{cal}}} S_u^{(b)} \ge h\right\} \le \alpha_{\text{FA}}\right\} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`r_t = \ln(C_t/C_{t-1})`$ | 4-hour close-to-close log return |
| $`\hat{\sigma}_{t-1}`$ | Lagged causal per-bar volatility scale |
| $`\hat{s}_{k(t), t-1}`$ | Causal time-of-week seasonal volatility factor for 4h slot $`k(t) \in \{0, \dots, 41\}`$ |
| $`z_t`$ | Seasonally adjusted, winsorized standardized return |
| $`\delta \gt 0`$ | Target drift parameter in standardized units |
| $`S_t \ge 0`$ | Page–CUSUM accumulated log-likelihood evidence |
| $`h_{\text{cal}}`$ | Dependent-block calibrated entry threshold |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — 0/34 unique entries while Core-5 parents were flat; p_30d = 0.2670, p_Holm = 1.0; trailed plain breakout (C_C2) and exposure-matched buy-and-hold; lost on ETH
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* Theory of Probability and Its Applications, 56(3), 457–484 (`R668-0195`).
2. **Hansen, P. R., Kim, C., & Kimbrough, W. (2022).** *Periodicity in Cryptocurrency Volatility and Liquidity.* Journal of Financial Econometrics (`R668-0191`).
3. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
4. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`).
5. **Page, E. S. (1954).** *Continuous Inspection Schemes.* Biometrika, 41(1/2), 100–115. DOI: `10.1093/biomet/41.1-2.100`.
6. **Moustakides, G. V. (1986).** *Optimal Stopping Times for Detecting Changes in Distributions.* Annals of Statistics, 14(4), 1379–1387. DOI: `10.1214/aos/1176350164`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026eos,
  author      = {{Black Candle Research}},
  title       = {Eos: Round 2 Family C — Seasonal Dependent-Block Page–CUSUM},
  institution = {Black Candle Research},
  number      = {BCR-WP-099},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round2-c-seasonal-page-cusum/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-098 Eunomia](./round2-b-round3-b-asymmetric-persistence-band.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-100 Kratos →](./round2-d-5m-shock-continuation.md)
