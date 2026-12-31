[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Achelous.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round5-g-bipower-gas-cross-vol/)

# BCR-WP-111 · Achelous

**Round 5 Family G — 5m Bipower-Variation Jump Decomposition & Heavy-Tail Student-t GAS Cross-Asset Volatility Engine**

*Achelous — The Bipower-Jump and Student-t GAS Torrent*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-111` |
| **Designation** | **Achelous** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | True 300s adjacent 5-minute BTC/ETH returns (90d = 25,920 slots causal OLS) forecasting actionable post-execution 24h BTC variance |
| **Universe** | ETH/USD → BTC/USD (primary directional spillover) and reverse check, 5-minute OHLCV |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Achelous.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round5-g-bipower-gas-cross-vol/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 4 Family D (`D_M1_CROSS_RESID_NEG`) improved mean 24-hour BTC QLIKE by `+5.320%` (`p = 0.0001`), **yet failed Gate G4** because it systematically underpredicted volatility inside the top-10% crash tail (`-0.145537 < 0`). Two structural defects explained that failure: (1) 1-hour returns conflated smooth continuous diffusion with discrete price jumps, and (2) standard Gaussian / unweighted QLIKE underweighted extreme crisis shocks.

Round 5 Family G engineered a triple upgrade over Round 4 Family D:

1. **5-Minute Bipower-Variation Jump Decomposition:** Separated true `300s` adjacent 5m ETH-on-BTC residuals into continuous bipower variation ($`BV`$) and signed jump components ($`J^+, J^-`$) over strictly-prior 90-day (`25,920`-slot) rolling OLS.
2. **Creal–Koopman–Lucas (2013) Heavy-Tail Student-$`t`$ GAS(1,1):** Replaced naive EWMA with score-driven Student-$`t`$ variance filtering whose score $`u_k`$ bounds the leverage of single outliers while adapting faster to heavy-tailed regime transitions.
3. **Asymmetric Tail-Weighted QLIKE + Extreme Value Theory (EVT) GPD Stress Multiplier:** Directly penalized crash-tail underprediction during training ($`\tau_{\text{tail}} = 0.12`$, $`\lambda_{\text{ridge}} = 0.02`$).

> *Does `G_M1_BIPOWER_GAS_CROSS_TAIL` clear `GATE_G_TAIL_FORECAST` — beating Round 4 `D_M1` by $`\ge +1.50\%`$ on the top-10% crash tail, surviving 24h-stale and positive-jump placebos, and improving risk forecasts at Native P150 entry timestamps — before unlocking `194` Stage-2 economic sizing cells?*

## 2. Algorithm Specification

- **5-Minute Causal Cross-Asset Residuals (`300s` Adjacent Only, Zero Gap Fabrication):**
- Strictly prior 90-day (`25,920` five-minute slot) rolling OLS of ETH 5m log return on BTC 5m log return yields out-of-sample residual $`\varepsilon_{5\text{m}, u}`$.
- Over rolling windows $`W`$ (e.g., 24h = 288 five-minute slots), compute realized variance $`RV_W`$, bipower variation $`BV_W`$, upside/downside semivariances $`RS_W^+, RS_W^-`$, total jump $`J_W = \max(RV_W - BV_W, 0)`$, and signed negative/positive jumps $`J_W^-, J_W^+`$.
- **Student-$`t`$ GAS(1,1) Score-Driven Variance Filter:**
- Recursive log-variance state $`f_{k+1} = \omega + \phi(f_k - \omega) + \kappa u_k`$ driven by the normalized Student-$`t`$ score $`u_k`$ ($`\nu \gt 2`$ degrees of freedom).
- **Tail-Weighted QLIKE + EVT GPD Stress Calibration:**
- Fit expanding walk-forward exponential-link ridge ($`\lambda_{\text{ridge}} = 0.02`$) under asymmetric tail-weighted QLIKE ($`\tau_{\text{tail}} = 0.12`$), then apply an EVT Generalized Pareto Distribution (GPD) multiplicative stress uplift whenever the causal stress z-score exceeds `1.0`.
- **Hard Precommitted Stopping Gate (`GATE_G_TAIL_FORECAST`):**
- Four simultaneous checks: (1) $`\ge +1.50\%`$ crash-tail QLIKE gain over Round 4 `D_M1`, (2) 30d block-bootstrap significance, (3) beats 24h-stale & positive-jump placebos, (4) positive QLIKE skill at P150 entry bars. Failure locks all `194` Stage-2 cells (`316` total matrix cells) as `GATED_OFF_FORECAST_FAIL`.

## 3. Mathematical Formulation

### 3.1 5-Minute Bipower & Signed Jump Decomposition

For strictly adjacent 5m ETH-on-BTC residuals $`\varepsilon_{5\text{m},u} = r_{\text{cross},u} - (\hat{\alpha}_u + \hat{\beta}_u r_{\text{target},u})`$ (and own-BTC returns $`x_j`$) over valid slots $`\mathcal{V}_W(t)`$ and adjacent pairs $`\mathcal{A}_W(t)`$:

```math
RV_W(t) = \frac{288}{|\mathcal{V}_W(t)|}\sum_{j \in \mathcal{V}_W(t)} x_j^2, \qquad BV_W(t) = \frac{\pi}{2}\cdot\frac{288}{|\mathcal{A}_W(t)|}\sum_{j \in \mathcal{A}_W(t)} |x_j|\,|x_{j-1}| \tag{1}
```

```math
RS_W^\mp(t) = \frac{288}{|\mathcal{V}_W(t)|}\sum_{j \in \mathcal{V}_W(t)} x_j^2\,\mathbf{1}\{\mp x_j > 0\}, \qquad J_W(t) = \max\!\left(RV_W(t) - BV_W(t),\; 0\right) \tag{2}
```

```math
J_W^-(t) = J_W(t)\,\frac{RS_W^-(t)}{\max(RV_W(t),\; \varepsilon)}, \qquad J_W^+(t) = J_W(t)\,\frac{RS_W^+(t)}{\max(RV_W(t),\; \varepsilon)} \tag{3}
```

### 3.2 Creal–Koopman–Lucas (2013) Student-$`t`$ GAS(1,1) Filter

Given standardized innovation $`z_k = r_k / \sqrt{V_k}`$ under a Student-$`t`$ conditional density with $`\nu \gt 2`$ degrees of freedom:

```math
u_k = \frac{\nu + 3}{\nu}\left[\frac{(\nu + 1) z_k^2}{(\nu - 2) + z_k^2} - 1\right], \qquad f_{k+1} = \omega + \phi(f_k - \omega) + \kappa\, u_k, \qquad V_{24\text{h}}^{\text{GAS}} = \exp(f_{k+1}) \tag{4}
```

### 3.3 EVT GPD Tail-Calibrated Forecast

Combining the tail-weighted exponential-link ridge prediction $`\tilde{h}(t_0)`$ with the causal GPD stress multiplier:

```math
\hat{V}_{24\text{h}}(t_0) = \tilde{h}(t_0)\cdot\left(1 + \hat{\delta}_{\text{EVT}}(\mu_{\text{EVT}} - 1)\,\tanh\!\left(\frac{1}{2}\max\!\left(0,\; z_{\text{stress}}(t_0) - 1\right)\right)\right) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\varepsilon_{5\text{m},u}`$ | Strictly prior 90-day (`25,920`-slot) 5-minute ETH-on-BTC residual |
| $`RV_W, BV_W, J_W^\mp`$ | 24h-scaled realized variance, bipower variation, and signed jump components |
| $`\nu, u_k, f_k`$ | Student-$`t`$ degrees of freedom, GAS score innovation, and log-variance state |
| $`\omega, \phi, \kappa`$ | GAS(1,1) intercept, persistence, and score-step parameters |
| $`\hat{\delta}_{\text{EVT}}, \mu_{\text{EVT}}`$ | Causal EVT GPD stress calibration weight and excess tail multiplier |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D, Gated Off) — GATE_G_TAIL_FORECAST failed all 4 checks (+0.645% < +1.50% vs Round 4 D_M1, p_30d = 0.3242, failed stale-24h 0.388667 & positive-jump 0.390989 placebos, P150 entry tail -0.0637); all 194 Stage-2 economic cells locked GATED_OFF_FORECAST_FAIL (p_IUT = 1.0000, p_Holm (M=6) = 1.0000, p_RW = 1.0000; Obj-1/Obj-2 = FAIL/FAIL); verified discovery R5_DISC_3: own-market ablation G_M0D (0.392014) beat cross-asset G_M1 (0.393450) and flipped top-10% crash tail strongly positive (+0.227461 vs R4 D_M1)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* Journal of Financial Econometrics, 2(1), 1–37 (`S21`).
2. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility.* Review of Economics and Statistics, 89(4), 701–720 (`S20`).
3. **Patton, A. J. (2011).** *Volatility Forecast Comparison Using Imperfect Volatility Proxies.* Journal of Econometrics, 160(1), 246–256 (`S28`).
4. **Diebold, F. X., & Yilmaz, K. (2012).** *Better to Give than to Receive: Predictive Directional Measurement of Volatility Spillovers.* International Journal of Forecasting, 28(1), 57–66 (`R668-0258`).
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107.
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
7. **Creal, D., Koopman, S. J., & Lucas, A. (2013).** *Generalized Autoregressive Score Models with Applications.* Journal of Applied Econometrics, 28(5), 777–795. DOI: `10.1002/jae.1279`.
8. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Review of Economics and Statistics, 97(3), 683–697 (`R668-0227`). DOI: `10.1162/rest_a_00503`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026achelous,
  author      = {{Black Candle Research}},
  title       = {Achelous: Round 5 Family G — 5m Bipower-Variation Jump Decomposition \& Heavy-Tail Student-t GAS Cross-Asset Volatility Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-111},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round5-g-bipower-gas-cross-vol/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-110 Theseus](./round4-pilot-14-weekly-intraday-rules.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-112 Caduceus →](./round5-h-shreve-soner-cubic-ntz.md)
