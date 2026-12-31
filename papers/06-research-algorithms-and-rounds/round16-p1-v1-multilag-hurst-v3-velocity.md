[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round16-p1-v1-multilag-hurst-v3-velocity.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round16-p1-v1-multilag-hurst-v3-velocity/)

# BCR-WP-177 · Calchas

**Round 16 Family P1 — V1 + M3 Multi-Lag Variance-Ratio Local Hurst v3 Velocity Modulator**

*Calchas — The Multi-Lag Augur of Persistent Currents*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-177` |
| **Designation** | **Calchas** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 4h completed OHLCV + 1m intrabar adaptive ATR stop fills (G4 causality delta = 0.0) |
| **Universe** | 2-coin liquid core (BTC/USD, ETH/USD) on pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round16-p1-v1-multilag-hurst-v3-velocity.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round16-p1-v1-multilag-hurst-v3-velocity/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 15's top pre-2025 risk-adjusted strategy `V1` (`Pelops`) applied an unmodulated volatility-targeted weight inside an `M1` cubic Skorokhod corridor. **Round 16 Family P1 (Calchas)** injects a strictly causal **Multi-Lag Variance-Ratio Local Hurst v3** estimator (`compute_multilag_hurst_v3`, averaging log-variance ratios across lags $k \in \{2, 4, 8\}$ over a 72-bar 4h window) and maps $H_{i,t} \in [0.25, 0.85]$ into a smooth conviction multiplier $m_H(H_{i,t}) \in [0.55, 1.22]$ (`hurst_v3_weight_multiplier`), pressing winning trends when $H_{i,t} > 0.54$ while throttling anti-persistent chop below $H_{i,t} < 0.45$.

> *Does modulating Round 15 `V1`'s core spot weights by a multi-lag variance-ratio Local Hurst exponent (`lags = (2, 4, 8)`) improve pre-2025 `CER_5`, Sharpe, and wealth over unmodified `CTRL_R15_V1` while curbing crash drawdown?*

## 2. Algorithm Specification

- **Multi-Lag Local Hurst v3 (`compute_multilag_hurst_v3`):** Over the trailing `72` completed 4h log-closes, computes sample return variance $v_1 = \operatorname{Var}(r^{(1)})$ and multi-lag variances $v_k = \operatorname{Var}(\log C_t - \log C_{t-k})$ for $k \in \{2, 4, 8\}$, averages $\hat{H}_k = \operatorname{clip}(\frac{\ln(v_k/v_1)}{2 \ln k}, 0.25, 0.85)$, and rounds to 4 decimals (exact `exact-zero` parity in `wic_candidate_r16`).
- **Piecewise Linear Conviction Modulator (`hurst_v3_weight_multiplier`):** Boosts position size via $1 + 1.45(H_t - 0.54)$ up to `1.22x` during persistent trends ($H_t \ge 0.54$), damps via standardized notional - 2.40(0.45 - H_t)$ down to `0.55x` during anti-persistent chop ($H_t \le 0.45$), and remains neutral (`1.0x`) inside $(0.45, 0.54)$.
- **V1 Backbone & Causality Seal:** Inherits `H2 v2` unclipped trend, `M1` cubic Skorokhod reflection (`74` trades blocked on Mon `hl_spot_4bp`, `95` on `kraken_80bp`), `H3 v2` adaptive ATR stops, `ChopDampedVolSPRTGuard`, `exact-zero` ledger conservation residual, and `G4` poison delta == `0.0` (`SEED_R16 = 20261246`).

## 3. Mathematical Formulation

### 3.1 Multi-Lag Variance-Ratio Hurst v3 & Conviction Multiplier

$$
\hat{H}_{i,t} = \frac{1}{|\mathcal{K}|} \sum_{k \in \{2,4,8\}} \operatorname{clip}\!\left(\frac{\ln\!\left(\max\!\left(\operatorname{Var}(r^{(k)}_{i,t}) / \operatorname{Var}(r^{(1)}_{i,t}),\, 10^{-6}\right)\right)}{2 \ln k},\; 0.25,\; 0.85\right) \tag{1}
$$

$$
m_H(H) = \operatorname{clip}\!\left(\begin{cases} 1 + 1.45(H - 0.54), & H \ge 0.54 \\ 1 - 2.40(0.45 - H), & H \le 0.45 \\ 1, & 0.45 < H < 0.54 \end{cases},\; 0.55,\; 1.22\right) \tag{2}
$$

$$
w_{i,t}^{\text{raw}} = \min\!\left(0.58,\; \operatorname{clip}\!\left(\frac{0.26}{\max(\sigma_{i,t}, 0.20)}, 0.12, 0.56\right) \cdot m_{\text{SPRT}} \cdot \min(1.15, 0.85 + 0.35\,\text{trend}_{i,t}) \cdot m_H(\hat{H}_{i,t})\right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\hat{H}_{i,t} \in [0.25, 0.85]$ | Multi-lag (`k in {2, 4, 8}`) causal variance-ratio Hurst exponent over trailing `72` 4h bars (`window = 72`) |
| $m_H(\hat{H}_{i,t}) \in [0.55, 1.22]$ | Smooth conviction multiplier boosting persistent trends (`H >= 0.54`) and damping chop (`H <= 0.45`) |
| $m_{\text{SPRT}}, \text{trend}_{i,t}$ | `ChopDampedVolSPRTGuard` risk multiplier and `H2 v2` multi-horizon asymmetric trend score |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — BEATS R15 V1 ON CER_5, SHARPE & WEALTH (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0095, Romano–Wolf p_adj = 0.0110 (< 0.05 vs 50/50 B&H), Holm (M=8) p_Holm = 0.0595. Pre-2025 standardized notional, CER_5 = +18.47% (+0.95 pp vs CTRL_R15_V1 +17.50%), Sharpe = 1.3464, MaxDD_1m = 30.28%, plus quarantined 2025–2026 crash wealth standardized notional (19.65% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* Asia-Pacific Financial Markets / arXiv
2. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
3. **Mikhaylov, A. Y. (2020).** *Development of the Cryptocurrency Market: The Hurst Method.*
4. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
5. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII
6. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.* Int. J. Theor. Appl. Finance
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
10. **Lo, A. W. (1991).** *Long-Term Memory in Stock Market Prices.* Econometrica, 59(5), 1279–1313 (DOI: `10.2307/2938368`).
11. **Mandelbrot, B. B., & Van Ness, J. W. (1968).** *Fractional Brownian Motions, Fractional Noises and Applications.* SIAM Review, 10(4), 422–437.
12. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026calchas,
  author      = {{Black Candle Research}},
  title       = {Calchas: Round 16 Family P1 — V1 + M3 Multi-Lag Variance-Ratio Local Hurst v3 Velocity Modulator},
  institution = {Black Candle Research},
  number      = {BCR-WP-177},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round16-p1-v1-multilag-hurst-v3-velocity/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-176 Minerva](./round15-v8-hydra-meta-v2-3pod-rvine100k-wic-stdlib.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-178 Ceres →](./round16-p2-v1-idle-cash-charon-carry-sweep.md)
