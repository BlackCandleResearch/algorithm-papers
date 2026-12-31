[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round16-p3-yang-zhang-har-rv-vol-target.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round16-p3-yang-zhang-har-rv-vol-target/)

# BCR-WP-179 · Coeus

**Round 16 Family P3 — Yang–Zhang OHLC + HAR-RV (4h/1d/7d/21d) Multi-Horizon Vol Target**

*Coeus — The Multi-Horizon Titan of Range-Based Volatility Axis*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-179` |
| **Designation** | **Coeus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 4h completed OHLCV + 1m intrabar adaptive ATR stop fills (G4 causality delta = 0.0) |
| **Universe** | 2-coin liquid core (BTC/USD, ETH/USD) on pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round16-p3-yang-zhang-har-rv-vol-target.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round16-p3-yang-zhang-har-rv-vol-target/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Close-to-close volatility estimators discard intrabar high-low range information and react sluggishly during flash crashes or gap regimes. **Round 16 Family P3 (Coeus)** replaces close-to-close realized volatility inside `V1` with a strictly causal **Yang–Zhang (2000) OHLC + Heterogeneous Autoregressive Realized Volatility (`HAR-RV`, Corsi 2009)** multi-horizon forecast (`compute_yang_zhang_har_rv`) blending single-bar 4h Rogers–Satchell shock (`12%`), 1-day (`30%`), 7-day (`38%`), and 21-day (`20%`) Yang–Zhang annualized volatility alongside a fast crash-reactivity volatility-shock damper (`vol_shock_ratio = rv_1d / rv_21d`).

> *Does replacing close-to-close volatility with a multi-horizon Yang–Zhang OHLC + HAR-RV (`4h/1d/7d/21d`) estimator and fast 1d/21d shock damper cut drawdown and improve risk-adjusted `CER_5` across fee tiers?*

## 2. Algorithm Specification

- **Yang–Zhang (2000) Minimum-Variance OHLC Estimator (`_yang_zhang_window_vol`):** Combines overnight gap variance $\sigma_o^2 = \operatorname{Var}(\ln(O_i/C_{i-1}))$, open-to-close variance $\sigma_c^2 = \operatorname{Var}(\ln(C_i/O_i))$, and Rogers–Satchell drift-independent range variance $\sigma_{\text{RS}}^2$ via optimal weight $k = 0.34 / (1.34 + (m+1)/(m-1))$, annualized at `2,191.5` 4h bars/year.
- **HAR-RV Multi-Horizon Forecast & Fast Shock Damper (`compute_yang_zhang_har_rv`):** Blends $\hat{\sigma}_{\text{HAR-YZ}} = \operatorname{clip}(0.12 \min(\text{RV}_{4h}, 2.5) + 0.30\,\text{RV}_{1d} + 0.38\,\text{RV}_{7d} + 0.20\,\text{RV}_{21d}, 0.15, 2.50)$ and scales spot weight by $m_{\text{shock}} = \max(0.65, 1 - 0.30 \max(0, \text{RV}_{1d}/\max(\text{RV}_{21d}, 0.15) - 1.45))$.
- **Cross-Fee & LOO Impact:** Achieves Round 16's strongest `kraken_80bp` performance (`-1.54% CER_5`, `standardized notional`, `30.07%` DD), delivers exact `exact-zero` parity in `wic_candidate_r16.stdlib_yang_zhang_har_rv`, and provides the #2 largest positive LOO lift inside `P7` (`-1.27 pp CER_5` when removed, retro DD worsens `+2.00 pp`).

## 3. Mathematical Formulation

### 3.1 Yang–Zhang OHLC Variance, HAR-RV Cascade & Vol-Shock Damper

$$
\hat{\sigma}_{\text{YZ},w}^2 = \sigma_{o,w}^2 + k_w \sigma_{c,w}^2 + (1 - k_w)\,\sigma_{\text{RS},w}^2, \qquad k_w = \frac{0.34}{1.34 + \frac{m+1}{\max(m-1, 1)}} \tag{1}
$$

$$
\hat{\sigma}_{\text{HAR-YZ}}(t) = \operatorname{clip}\!\left(0.12\min(\text{RV}_{4h}, 2.5) + 0.30\,\text{RV}_{1d} + 0.38\,\text{RV}_{7d} + 0.20\,\text{RV}_{21d},\; 0.15,\; 2.50\right) \tag{2}
$$

$$
m_{\text{shock}}(t) = \max\!\left(0.65,\; 1 - 0.30 \max\!\left(0,\; \frac{\text{RV}_{1d}}{\max(\text{RV}_{21d}, 0.15)} - 1.45\right)\right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\sigma_{o,w}^2, \sigma_{c,w}^2, \sigma_{\text{RS},w}^2$ | Overnight jump, open-to-close, and Rogers–Satchell OHLC variance components over window $w$ (`7/43/127` 4h bars) |
| $\hat{\sigma}_{\text{HAR-YZ}}(t)$ | 4-horizon (`4h/1d/7d/21d`) annualized volatility fed into vol-targeting, `H3` ATR stops, and `M1` Skorokhod half-width |
| $m_{\text{shock}}(t) \in [0.65, 1.0]$ | Fast crash-reactivity damper activating when `1d` Yang–Zhang vol exceeds `1.45x` `21d` baseline |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — LOWER DD THAN R15 V1, #1 R16 KRAKEN_80BP RESILIENCE & +1.27 PP P7 LOO LIFT (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0105, Romano–Wolf p_adj = 0.0120, Holm (M=8) p_Holm = 0.0595. Pre-2025 standardized notional, CER_5 = +17.66%, Sharpe = 1.3177, MaxDD_1m = 27.73% (-2.12 pp below CTRL_R15_V1 29.85%), best Round 16 kraken_80bp CER_5 (-1.54%, 14,444.92), positive +1.27 pp LOO contribution inside P7, and quarantined 2025–202611,686.11 (19.10% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
2. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance
3. **Cederburg, S., O'Doherty, M. S., Wang, F., & Yan, X. (2020).** *On the Performance of Volatility-Managed Portfolios.* J. Financ. Econ.
4. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
5. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.* Int. J. Theor. Appl. Finance
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
8. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
9. **Yang, D., & Zhang, Q. (2000).** *Drift-Independent Volatility Estimation Based on High, Low, Open, and Close Prices.* Journal of Business, 73(3), 477–492.
10. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* Journal of Financial Econometrics, 7(2), 174–196.
11. **Rogers, L. C. G., & Satchell, S. E. (1991).** *Estimating Variance from High, Low and Closing Prices.* Annals of Applied Probability, 1(4), 504–512.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026coeus,
  author      = {{Black Candle Research}},
  title       = {Coeus: Round 16 Family P3 — Yang–Zhang OHLC + HAR-RV (4h/1d/7d/21d) Multi-Horizon Vol Target},
  institution = {Black Candle Research},
  number      = {BCR-WP-179},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round16-p3-yang-zhang-har-rv-vol-target/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-178 Ceres](./round16-p2-v1-idle-cash-charon-carry-sweep.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-180 Fides →](./round16-p4-adaptive-conformal-prediction-sizing.md)
