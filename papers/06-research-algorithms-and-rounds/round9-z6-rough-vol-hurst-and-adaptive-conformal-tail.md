[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round9-z6-rough-vol-hurst-and-adaptive-conformal-tail.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round9-z6-rough-vol-hurst-and-adaptive-conformal-tail/)

# BCR-WP-140 · Melampus

**Round 9 Family Z6 — Track F 5m High-Frequency Rough-Volatility Local Hurst Exponent & Gibbs–Candès Adaptive Conformal Inference (ACI) Tail-Risk Control**

*Melampus — The Rough-Volatility Seer and Conformal Gatekeeper*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-140` |
| **Designation** | **Melampus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Stage 1: causal 5m Garman–Klass log-vol dyadic structure function over trailing 7d (2,016 bars, zero gap fabrication) + daily 20:00 UTC Gibbs–Candès ACI quantile update (alpha = 0.05, gamma = 0.01); Stage 2 (gated off): daily 20:00 UTC non-capping tail-budget multiplier on Z2_P1 / Z1_P1 |
| **Universe** | Canonical 12-Coin Kraken USD Spot (XBTUSD, ETHUSD + 10 unseen trial-02 altcoins, 180d causal warmup, < 2025-01-01T00:00:00Z) evaluated on 2,192 shared 20:00 UTC days (2,188 maturity-purged 5d forward crash days) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round9-z6-rough-vol-hurst-and-adaptive-conformal-tail.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round9-z6-rough-vol-hurst-and-adaptive-conformal-tail/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Parametric volatility sizers (`RV60` Gaussian, Student-$t$ `GAS`, EVT GPD) repeatedly struggled with tail-calibration drift under non-stationary crypto crashes across Rounds 4–7. **Round 9 Family Z6 (Melampus)** introduces Black Candle's first **distribution-free online Gibbs & Candès (2021) Adaptive Conformal Inference (`ACI`)** tail-loss quantile controller paired with **Gatheral–Jaisson–Rosenbaum (2018) `5m` high-frequency Rough-Volatility local Hurst exponent $H_t$**, placed behind a strict three-part pre-committed Stage-1 stopping gate (`GATE_Z6_ACI_COVERAGE_AND_ROUGH_HURST`) so zero Stage-2 economic backtests run unless Stage-1 statistical dominance is proven.

> *Does pairing causal `5m` Garman–Klass rough-volatility local Hurst exponent $H_t$ with distribution-free Gibbs–Candès Adaptive Conformal Inference (`ACI`) pass all three Stage-1 clauses (G1 finite-sample miscoverage `<= 1.5 pp`, G2 pinball dominance `p < 0.05` over both `vol60` and `Student-t GAS`, G3 `5d` crash precision lift over `vol60`) to unlock Stage-2 non-capping tail-budget control?*

## 2. Algorithm Specification

- **Stage 1 (`R9-Z6-0001..0057`, `57` Verified Cells):**
- **Causal `5m` Local Roughness / Hurst Exponent $H_t$:** Computes disjoint `5m` Garman–Klass log-volatility $\ell_i$ (zero fabrication across missing bars: `close_ts[i] - close_ts[i - Delta] == 300 * Delta`) over trailing $W_H = 7\text{d}$ (`2,016` bars) across dyadic lags $\Delta \in \{1, 2, 4, 8, 16\}$ (`5m..80m`), closed-form OLS Hurst $\hat{H}_t \in [0.01, 0.99]$, causal roughness drop $z_{\text{rough}}(t)$, and `5m`-Bipower vol acceleration $z_{\text{vacc}}(t)$.
- **Distribution-Free Gibbs–Candès `ACI` (`alpha = 0.05`, `gamma = 0.01`):** Updates conformal offset $\delta_t$ daily from realized downside loss exceedance $\mathbf{1}\{L_t > q_{t-1 \to t}\}$ with finite-sample miscoverage guarantee $\lvert \frac{1}{T}\sum \text{err}_u - \alpha \rvert = \lvert \delta_T - \delta_0 \rvert / (\gamma T)$ under arbitrary distribution shift.
- **Three-Part Stopping Gate (`R9-Z6-0057`):** (G1) `abs(miscov - 0.05) <= 0.015`, (G2) `0.95` pinball loss strictly beats BOTH `vol60` and `GAS` with `30d` stationary bootstrap `p < 0.05` + Brier improvement, (G3) Rough-Hurst `5d` crash precision and forward loss exceed prevalence-matched `vol60`.
- **Stage 2 (`R9-Z6-0058..0200`, `143` Cells — `GATED_OFF_FORECAST_FAIL`):** Pre-registered non-capping tail-budget multiplier $m_{\text{ACI}}(t) \in [0.30, 1.00]$ on `12`-coin `Z2_P1` and `2`-coin `Z1_P1`; halted immediately and cleanly upon `GATE_Z6 == FAIL`.
- **Unpruned Matrix Coverage (`200` pre-registered cells: `R9-Z6-0001..0200`):** `57 VERIFIED` + `143 GATED_OFF_FORECAST_FAIL` (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Causal `5m` Garman–Klass Dyadic Rough-Volatility Local Hurst Estimator

$$
\ell_i = \tfrac{1}{2}\ln\max\!\left(\frac{(\ln(H_i/L_i))^2}{4\ln 2} + \tfrac{1}{2}(\ln(C_i/O_i))^2,\; \varepsilon_{\text{GK}}^2\right), \qquad m_2(\Delta, t) = \frac{1}{\lvert S_\Delta(t) \rvert}\sum_{i \in S_\Delta(t)} \lvert \ell_i - \ell_{i-\Delta} \rvert^2 \tag{1}
$$

$$
\hat{H}_t = \operatorname{clip}\!\left(\frac{-2\ln m_2(1,t) - \ln m_2(2,t) + \ln m_2(8,t) + 2\ln m_2(16,t)}{20\ln 2},\; 0.01,\; 0.99\right) \tag{2}
$$

### 3.2 Gibbs–Candès (2021) Adaptive Conformal Inference (`ACI`) & Gated Stage-2 Tail Multiplier

$$
\delta_t = \delta_{t-1} + \gamma\!\left(\mathbf{1}\{L_t > q_{t-1 \to t}\} - \alpha\right), \qquad q_{t \to t+1} = \max\!\left(q_{\text{floor}},\; \hat{q}_{\text{base}}^{\text{5m-RH}}(t) + \delta_t\right) \tag{3}
$$

$$
m_{\text{ACI}}(t) = \operatorname{clip}\!\left(\frac{B_{\text{tail}}}{\max\!\left(q_{t \to t+1}\,(1 + \beta_{\text{RH}} I_{\text{RH}}(t)),\; q_{\min}\right)},\; m_{\min},\; 1.0\right), \qquad (B_{\text{tail}}, q_{\min}, m_{\min}, \beta_{\text{RH}}) = (0.045, 0.010, 0.30, 0.35) \tag{4}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\ell_i, m_2(\Delta, t), \hat{H}_t$ | `5m` Garman–Klass log-vol proxy, $q=2$ dyadic structure function over $\Delta \in \{1,2,4,8,16\}$, and causal local Hurst exponent |
| $L_t, q_{t-1 \to t}, \delta_t$ | Realized daily downside loss $\max(-r_{\text{ref},t}, 0)$, causal `95%` quantile forecast, and distribution-free ACI offset (`alpha=0.05, gamma=0.01`) |
| $I_{\text{RH}}(t), m_{\text{ACI}}(t)$ | Causal Rough-Hurst cascade intensity and non-capping Stage-2 tail-budget multiplier (gated off by `R9-Z6-0057`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D, Stage-1 Gated Off) — Objective-1 Full Replacement FAIL (p_IUT = 1.0000, p_Holm (M_R9=6) = 1.0000, p_RW StepM = 1.0000, live_enabled = false, deployment_authority = false); Objective-2 FAIL (0/5). Verified Breakthrough R9_DISC_6: Stage-1 Gibbs–Candès CQR+ACI (R9-Z6-0001) achieved near-exact distribution-free finite-sample tail coverage (5.018% empirical miscoverage vs 5.000% nominal, abs(err) = 0.018 pp, slashing 60d rolling exceedance Brier score by 2.29x: 0.000342 vs vol60 0.000783), and causal 5m Garman–Klass dyadic scaling confirmed extreme crypto rough volatility (mean H_t = 0.0454 << 0.5, lifting 5d crash precision to 11.28% vs 9.73% base rate). However, 1d pinball loss (0.003792 vs vol60 0.003705, p_30d = 0.8177; vs GAS 0.003688, p_30d = 0.9074) and 5d precision vs vol60 (11.28% vs 14.02%) failed Clauses G2/G3, triggering GATE_Z6 == FAIL (R9-Z6-0057) and honestly gating off all 143 Stage-2 cells (0 Stage-2 data-fishing).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Gatheral, J., Jaisson, T., & Rosenbaum, M. (2018).** *Volatility is rough.* Quantitative Finance, 18(6), 933–949 (`GJR-2018-ROUGH-VOL`, DOI: `10.1080/14697688.2017.1393551`).
2. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* (`BTC-ROUGH-VOL-2019`, DOI: `10.11517/jsaisigtwo.2019.FIN-022_19`).
3. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* NeurIPS 2021 (`GIBBS-CANDES-2021-ACI`, `arXiv:2106.00170v3`).
4. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* Annals of Statistics, 51(2), 816–845 (`BCRT-2023-CONFORMAL-NONEXCH`, DOI: `10.1214/23-AOS2276`).
5. **Zarei et al. (2026).** *Conformal Risk Certificates for Portfolio Optimization.* (`ZAREI-2026-CONFORMAL-PORTFOLIO`, `arXiv:2611.14699`).
6. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* (`BNS-2004-BPV`).
7. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* (`R668-0200`).
8. **Vallois, P. (1983).** *Le problème de Skorokhod sur R.* (`VALLOIS-1983-SKOROKHOD`).
9. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* (`CDJ-2018-OBSIGNALS`).
10. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (`CJ-2016-EXEC`).
11. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (`RGVS-2023-SEQ`).
12. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* (`ZLH-2013-DDSTOP`).
13. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* (`BLDP-2014-DSR`).
14. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* (`R668-0002`).
15. **Patton, A., Politis, D. N., & White, H. (2009).** *Automatic Block-Length Selection Correction.* (`R668-0029`).
16. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (`R668-0032`).
17. **Garman, M. B., & Klass, M. J. (1980).** *On the Estimation of Security Price Volatilities from Historical Data.* Journal of Business, 53(1), 67–78 (DOI: `10.1086/296072`).
18. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* (`PARKINSON-1980-RANGE`).
19. **Kaufman, P. J. (1995).** *Smarter Trading.* (`KAUFMAN-1995-ER`).
20. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* (`PR-1994-STATBOOT`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026melampus,
  author      = {{Black Candle Research}},
  title       = {Melampus: Round 9 Family Z6 — Track F 5m High-Frequency Rough-Volatility Local Hurst Exponent \& Gibbs–Candès Adaptive Conformal Inference (ACI) Tail-Risk Control},
  institution = {Black Candle Research},
  number      = {BCR-WP-140},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round9-z6-rough-vol-hurst-and-adaptive-conformal-tail/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-139 Teucer](./round9-z5-proximal-eg-oco-universal-meta-portfolio.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-141 Arachne →](./scanner-btc-pattern-studies.md)
