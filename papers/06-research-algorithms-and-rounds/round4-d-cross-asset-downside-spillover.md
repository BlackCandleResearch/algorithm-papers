[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Phlegethon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round4-d-cross-asset-downside-spillover/)

# BCR-WP-107 · Phlegethon

**Round 4 Family D — Cross-Asset ETH-to-BTC Downside Spillover**

*Phlegethon — The Cross-Asset Downside Spillover River*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-107` |
| **Designation** | **Phlegethon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 1-hour aligned BTC/ETH returns (90d = 2,160h rolling causal OLS), forecasting actionable post-execution 24h BTC variance [t_exec, t_0 + 24h] |
| **Universe** | ETH/USD → BTC/USD (primary directional spillover) and BTC/USD → ETH/USD (reverse direction check) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Phlegethon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round4-d-cross-asset-downside-spillover/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Ethereum frequently absorbs speculative leverage and DeFi liquidation cascades slightly ahead of or independently from Bitcoin. Standard realized-semivariance models (`HAR-RS`, Patton & Sheppard 2015) decompose only **own-asset** returns.

Family D separated ETH hourly returns into systematic BTC beta vs. **ETH-idiosyncratic residual shocks** via strictly-prior 90-day OLS, and tested a hard-gated two-stage volatility-spillover hypothesis:

> *Does ETH's trailing 24-hour idiosyncratic downside residual variance $`X_t = \sum_{u \in \mathcal{U}_{24}} \min(\varepsilon_u, 0)^2`$ contain incremental predictive power for BTC's actionable post-execution 24-hour variance beyond own-asset `HAR-RV`, `HAR-RS` (`M0`), and `EWMA94` — both on average **and specifically inside the top-10% crash tail (`G4`)**? Only if Stage-1 `GATE_D_FORECAST` passes are Stage-2 P150 entry-sizing cells unlocked.*

## 2. Algorithm Specification

- **Causal 1-Hour Alignment & Strictly-Prior 90-Day OLS (Zero Missing-Hour Fabrication):**
- For every hourly timestamp $`u`$, construct $`\mathcal{S}(u)`$ containing only jointly observed `(r_BTC, r_ETH)` hours in `[u - 2160h, u - 1h]` (strictly $`\le u - 3600\text{s}`$).
- Fit causal OLS $`r_{\text{ETH}, s} = \hat{\alpha}_u + \hat{\beta}_u r_{\text{BTC}, s} + \text{err}`$ on $`\mathcal{S}(u)`$ and evaluate the strictly out-of-sample residual $`\varepsilon_u = r_{\text{ETH}, u} - \hat{\alpha}_u - \hat{\beta}_u r_{\text{BTC}, u}`$.
- **Cross-Asset Downside Spillover Feature:**
- Aggregate trailing 24-hour negative ETH residual variance $`V_{\text{ETH,neg},24\text{h}}(t_0) = \sum \varepsilon_u^2 \mathbf{1}\{\varepsilon_u \lt 0\}`$ (alongside positive residual variance $`V_{\text{ETH,pos},24\text{h}}`$ as a placebo/asymmetry check).
- **Equal-Support Exponential-Link Ridge QLIKE Models:**
- Fit expanding annual walk-forward models (`2019..2024`, strict 24h maturity purging $`t_i + 86{,}400 \lt T_{\text{test\_start}}`$, $`\lambda_{\text{ridge}} = 0.01`$, variance floor $`\epsilon = 10^{-12}`$) mapping log-transformed features $`\ell(V) = \ln\max(V, 10^{-12})`$ to strictly positive 24h BTC variance forecasts $`\hat{h}(t_0)`$.
- **Precommitted Hard Stopping Gate (`GATE_D_FORECAST`):**
- Required positive mean QLIKE gain over `min(M0, HAR-RV, EWMA94)`, block-bootstrap significance, placebo survival, AND **Gate G4: strictly positive QLIKE improvement on the top-10% realized crash tail**.
- **Comparators & Controls:**
- `M0` (own-BTC `HAR-RS`), `M0_HAR` (`HAR-RV`), `M0_EWMA94`, plus reverse direction `BTC -> ETH` spillover check.

## 3. Mathematical Formulation

### 3.1 Strictly-Prior 90-Day Cross-Asset OLS Residuals

For hourly bar $`u`$, let $`\mathcal{S}(u) = \{s \in \{u - 2160\text{h}, \dots, u - 1\text{h}\} : (r_{\text{BTC},s}, r_{\text{ETH},s}) \text{ jointly observed}\}`$:

```math
(\hat{\alpha}_u, \hat{\beta}_u) = \arg\min_{\alpha, \beta} \sum_{s \in \mathcal{S}(u)} \left(r_{\text{ETH}, s} - \alpha - \beta\, r_{\text{BTC}, s}\right)^2, \qquad \varepsilon_u = r_{\text{ETH}, u} - \hat{\alpha}_u - \hat{\beta}_u\, r_{\text{BTC}, u} \tag{1}
```

### 3.2 24-Hour Idiosyncratic Downside Residual Variance

Over the trailing 24-hour window $`\mathcal{U}_{24}(t_0) = (t_0 - 24\text{h},\; t_0]`$:

```math
X_{t_0} \equiv V_{\text{ETH,neg},24\text{h}}(t_0) = \sum_{u \in \mathcal{U}_{24}(t_0)} \min(\varepsilon_u, 0)^2 = \sum_{u \in \mathcal{U}_{24}(t_0)} \varepsilon_u^2\,\mathbf{1}\{\varepsilon_u < 0\} \tag{2}
```

### 3.3 Actionable Post-Execution Target & QLIKE Evaluation

With execution fill price $`P_{\text{exec}}(t_0)`$ at $`t_{\text{exec}} = t_0 + \tau`$:

```math
Y_{\text{exec}\to 24\text{h}}^{(1\text{h})}(t_0) = \left(\ln \frac{C_{1\text{h}}(t_0 + 1\text{h})}{P_{\text{exec}}(t_0)}\right)^2 + \sum_{h=2}^{24} \left(\ln \frac{C_{1\text{h}}(t_0 + h\text{h})}{C_{1\text{h}}(t_0 + (h-1)\text{h})}\right)^2 \tag{3}
```

```math
\operatorname{QLIKE}(Y, \hat{h}) = \frac{Y}{\hat{h}} - \ln\!\left(\frac{Y}{\hat{h}}\right) - 1, \qquad \Delta\operatorname{QLIKE}_{\text{tail}, 10\%} = \overline{\operatorname{QLIKE}}_{\text{top 10\%}}(M_0) - \overline{\operatorname{QLIKE}}_{\text{top 10\%}}(M_1) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\hat{\alpha}_u, \hat{\beta}_u`$ | Strictly prior 90-day (`2,160h`) rolling OLS intercept and ETH-on-BTC beta |
| $`\varepsilon_u`$ | Causal 1-hour ETH idiosyncratic return residual |
| $`X_{t_0} = V_{\text{ETH,neg},24\text{h}}`$ | Trailing 24-hour sum of squared negative ETH residuals |
| $`Y_{\text{exec}\to 24\text{h}}^{(1\text{h})}`$ | Actionable post-execution 24-hour realized BTC variance target |
| $`\hat{h}(t_0)`$ | Exponential-link ridge QLIKE variance forecast ($`\lambda_{\text{ridge}} = 0.01`$) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D, Gated Off) — achieved strong mean QLIKE improvement (+5.320%, p_30d = 0.0001 vs HAR-RV), but failed Gate G4 top-10% crash tail (-0.145537 < 0) and reversed negatively on BTC -> ETH (-2.753%); all 472 Stage-2 economic cells locked GATED_OFF_FORECAST_FAIL (p_Holm = 1.0)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Patton, A. J. (2011).** *Volatility Forecast Comparison Using Imperfect Volatility Proxies.* Journal of Econometrics, 160(1), 246–256 (`S28`).
2. **Diebold, F. X., & Yilmaz, K. (2011).** *On the Network Topology of Variance Decompositions: Measuring the Connectedness of Financial Firms.* Journal of Econometrics (`R668-0243`).
3. **Diebold, F. X., & Yilmaz, K. (2012).** *Better to Give than to Receive: Predictive Directional Measurement of Volatility Spillovers.* International Journal of Forecasting, 28(1), 57–66 (`R668-0258`).
4. **Sévi, B. (2014).** *Forecasting the Volatility of Crude Oil Futures Using Intraday Data.* European Journal of Operational Research, 235(3), 643–659.
5. **Cesarone, F., et al. (2026).** *Semivariance and Semivolatility in Portfolio Selection.*
6. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Review of Economics and Statistics, 97(3), 683–697 (`R668-0227`). DOI: `10.1162/rest_a_00503`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026phlegethon,
  author      = {{Black Candle Research}},
  title       = {Phlegethon: Round 4 Family D — Cross-Asset ETH-to-BTC Downside Spillover},
  institution = {Black Candle Research},
  number      = {BCR-WP-107},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round4-d-cross-asset-downside-spillover/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-106 Eurydice](./round4-c-failed-breakout-reclaim.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-108 Tithonus →](./round4-e-right-tail-exit-extension.md)
