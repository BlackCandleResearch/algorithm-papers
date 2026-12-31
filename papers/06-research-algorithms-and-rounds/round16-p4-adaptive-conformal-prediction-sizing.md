[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round16-p4-adaptive-conformal-prediction-sizing.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round16-p4-adaptive-conformal-prediction-sizing/)

# BCR-WP-180 · Fides

**Round 16 Family P4 — Adaptive Conformal Prediction Residual-Width Sizing**

*Fides — The Calibration-Bound Guardian of Conformal Confidence*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-180` |
| **Designation** | **Fides** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 4h completed OHLCV + 1m intrabar adaptive ATR stop fills (G4 causality delta = 0.0) |
| **Universe** | 2-coin liquid core (BTC/USD, ETH/USD) on pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round16-p4-adaptive-conformal-prediction-sizing.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round16-p4-adaptive-conformal-prediction-sizing/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Standard volatility scalers react only to variance magnitude, not to whether the trend forecast itself is breaking down under distribution shift. **Round 16 Family P4 (Fides)** equips `V1` with a distribution-free **Adaptive Conformal Prediction Sizing Dial** (`compute_conformal_sizing_dial`): it evaluates strictly non-overlapping 24-hour (6-bar 4h) momentum forecast residuals $s_j = |r_{j:j+6} - 0.20\,r_{j-6:j}|$, compares the recent `24`-bar `90%` conformal quantile $q_{\text{recent}}$ against the trailing `120`-bar baseline quantile $q_{\text{base}}$, and smoothly throttles spot exposure down to `floor_dial = 0.55` whenever predictive uncertainty expands beyond `1.15x` normal width or `11%` daily error.

> *Does throttling position size by the online conformal residual quantile width curb tail drawdowns during regime shifts and crash stress while preserving competitive pre-2025 `CER_5`?*

## 2. Algorithm Specification

- **Strictly Non-Overlapping Nonconformity Scores (`compute_conformal_sizing_dial`):** Computes 6-bar (24h) log-returns $r_6(i) = \ln C_i - \ln C_{i-6}$ strictly within completed bars $\le t$, forms causal non-overlapping forecast residuals $s_i = |r_6(i) - 0.20\,r_6(i-6)|$, and takes the linear empirical `(1 - alpha) = 0.90` quantile over the recent `24`-bar window (`q_recent`) vs the `2 * calib_window = 120`-bar baseline (`q_base`).
- **Dual-Trigger Uncertainty Throttle (`conformal_dial`):** Computes `width_ratio = q_recent / max(q_base, 0.015)` and applies penalty $\text{pen} = 0.45\max(0, \text{width\_ratio} - 1.15) + 2.20\max(0, q_{\text{recent}} - 0.11)$, throttling weight smoothly inside `[floor_dial, 1.0]` (`floor_dial = 0.55` in `P4`/`P7`, swept across `[0.40, 0.70]` in the `5×5` cube).
- **Crash-Defense & Stdlib Parity:** Delivers Round 16's #2 quarantined 2025–2026 crash return (`standardized notional`, `+3.87% CER_5`, `17.01%` DD, beating `CTRL_R15_V1` `standardized notional` / `20.14%` DD), provides `+0.33 pp` pre-2025 `CER_5` lift and **`-3.99 pp` retro MaxDD cut** inside `P7` LOO, and matches `wic_candidate_r16.stdlib_conformal_sizing_dial` to `exact-zero`.

## 3. Mathematical Formulation

### 3.1 Online Conformal Nonconformity Quantile & Uncertainty Throttle

$$
s_i = \left|r_{6}(i) - 0.20\,r_{6}(i-6)\right|, \qquad q_{\text{recent}} = Q_{1-\alpha}\!\left(\{s_j\}_{j=t-23}^{t}\right), \qquad q_{\text{base}} = Q_{1-\alpha}\!\left(\{s_j\}_{j=t-119}^{t}\right) \tag{1}
$$

$$
\rho_t = \frac{q_{\text{recent}}}{\max(q_{\text{base}},\, 0.015)}, \qquad d_{\text{conf}}(t) = \operatorname{clip}\!\left(1 - 0.45\max(0, \rho_t - 1.15) - 2.20\max(0, q_{\text{recent}} - 0.11),\; d_{\min},\; 1.0\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $s_i, \alpha = 0.10$ | Non-overlapping 24h (`6`-bar 4h) forecast residual nonconformity score and `90%` conformal miscoverage level |
| $q_{\text{recent}}, q_{\text{base}}, \rho_t$ | Recent `24`-bar vs `120`-bar baseline `90%` residual quantiles and relative conformal interval expansion ratio |
| $d_{\text{conf}}(t) \in [d_{\min}, 1.0]$ | Conformal sizing throttle (`d_min = 0.55` in `P4`/`P7`; `0.45` default in ) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #2 QUARANTINED CRASH DEFENSE & +0.33 PP / -3.99 PP DD P7 LOO LIFT (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0125, Romano–Wolf p_adj = 0.0135, Holm (M=8) p_Holm = 0.0595. Pre-2025 standardized notional, CER_5 = +17.13%, Sharpe = 1.3014, MaxDD_1m = 28.31% (-1.54 pp vs CTRL_R15_V1), and #2 quarantined 2025–2026 crash return while cutting P7 retro MaxDD by -3.99 pp (16.42% -> 12.43%).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* NeurIPS / arXiv:2106.00170v3
2. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* Ann. Stat. (DOI: `10.1214/23-AOS2276`)
3. **Soloviov, E. (2025).** *Conformal Prediction for Financial Returns: Where Coverage Survives and Where It Breaks.*
4. **Zarei, M., MohammadpourAzari, A., & Habibi, M. (2026).** *Conformal Risk Certificates for Portfolio Optimization Under Uncertainty.* (DOI: `10.48550/arXiv.2611.14699`)
5. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (DOI: `10.1214/23-STS894`)
6. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
10. **Vovk, V., Gammerman, A., & Shafer, G. (2005).** *Algorithmic Learning in a Random World.* Springer.
11. **Romano, Y., Patterson, E., & Candès, E. (2019).** *Conformalized Quantile Regression.* NeurIPS 32.
12. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026fides,
  author      = {{Black Candle Research}},
  title       = {Fides: Round 16 Family P4 — Adaptive Conformal Prediction Residual-Width Sizing},
  institution = {Black Candle Research},
  number      = {BCR-WP-180},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round16-p4-adaptive-conformal-prediction-sizing/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-179 Coeus](./round16-p3-yang-zhang-har-rv-vol-target.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-181 Vertumnus →](./round16-p5-asymmetric-charon-v3-kalman-statarb.md)
