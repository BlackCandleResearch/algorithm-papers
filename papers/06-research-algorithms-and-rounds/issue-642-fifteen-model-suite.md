[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Prometheus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/issue-642-fifteen-model-suite/)

# BCR-WP-090 · Prometheus

**Issue #642: Fifteen-Model Quantitative Econometric & ML Suite**

*Prometheus — The Fifteen-Model Quantitative Firebringer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-090` |
| **Designation** | **Prometheus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC completed Kraken bars (23,534 pre-2025 bars) for strategy decisions; 15m (326,604), 1h (87,632), and 1d (4,092) grids for HAR-RV, Hawkes, HMM, and GARCH |
| **Universe** | Kraken spot BTC/USD |
| **Formal Equations** | 0 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Prometheus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/issue-642-fifteen-model-suite/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Issue `#642` executed a pre-registered, reproducible offline benchmark of **all 15 classical econometric, state-space, microstructure, and machine-learning model families** on pre-2025 Kraken BTC/USD 4-hour data:

> **Research Question:** Can we reduce BTC drawdowns without sacrificing the few large breakouts that pay for the strategy? Specifically: (1) does fitted `HAR-RV` or `GARCH(1,1)` position sizing beat simpler rolling 30-bar / EWMA volatility targeting at comparable exposure, and (2) do any of the 15 model families improve entry filtering or downside risk forecasting once costs, simpler controls, and multiple testing are enforced?

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `live_enabled = false`, `deployment_authority = false`). Every model (scaling, PCA, thresholds, state labels, hyperparameters) was fitted strictly inside expanding annual training windows ending 30 days before each test year (`2019–2024`).

## 2. Algorithm Specification

- **Phase 1 Exact Reproduction:** Reproduced all `12/12` published cells of the prior campaign (`cat_grid_11_hl_38_19` & `brk_150_75_r` under `fixed_100` and `vol_target_020`) to `< 0.005%` before evaluating new models.
- **Sizing Track (Models 5, 6 + Controls):** Compared `fixed_100`, 30-bar rolling volatility, 7-day-half-life `EWMA`, equal-weight `1/7/28` variance blend, fitted `GARCH(1,1)`, `HAR-RV` (`15m` & `1h` grids), and training-calibrated constant exposure-matched controls targeting `20%` annual volatility (capped at `100%` spot, entry-only sizing).
- **Entry-Filter & Classification Track (Models 1–4, 7–12, 14–15):**
- `OLS / Ridge` ($`\mu_6 \gt 0`$);
- `Logistic Regression` (dense & at-signal EV rule $`p\cdot\bar{W} + (1-p)\cdot\bar{L} \gt 0`$);
- `ARIMA(p,0,q)` (AIC on $`3\times 3`$ grid vs random walk);
- `VAR(p)` ($`p \in \{1..4\}`$ on `[4h return, log vol ratio, log RV30]` vs AR(1));
- `GARCH(1,1)` (Gaussian QMLE with variance targeting);
- `HAR-RV` (Corsi 2009 `1/7/28d` log realized variance on `1h` and `15m` grids);
- `Quantile Regression` ($`\tau \in \{0.05, 0.50, 0.95\}`$; block entry if 24h $`q_{0.05} \le -5\%`$ or 4h $`q_{0.05} \le -2\%`$);
- `Hidden Markov Model` ($`K \in \{2, 3\}`$ Gaussian diagonal HMM on `[4h ret, log(H/L)]`, strictly **forward-filtered** probabilities, states ordered by fold mean return);
- `Kalman Filter` (causal local linear trend on $`\ln P_t`$, **no RTS backward smoothing**);
- `Ornstein–Uhlenbeck` (ADF-tested $`\ln P_t - \ln\text{EMA}_{200}(P_t)`$ residual, block $`z \gt 2`$);
- `PCA Factor Model` (90% variance threshold inside training fold feeding downstream Logit);
- `Hawkes Process` (exponential self-exciting intensity on 15m Kraken trade counts vs Poisson & rolling-30);
- `Avellaneda–Stoikov` (**BLOCKED** on historical replay due to absent L1/L2 quotes; synthetic mechanics verified only);
- `GBDT` (deterministic LightGBM: `300` trees, `lr = 0.05`, `15` leaves, `min_child = 100`, `L2 = 1.0`);
- `LSTM` (1-layer, `24` hidden units, `16`-bar sequence, Adam `1e-3`, weight decay `1e-4`, chronological 15% early stopping).

## 3. Mathematical Formulation

| # | Family |
| --- | --- |
| **1** | **OLS / Ridge** |
| **2** | **Logistic EV** |
| **3** | **ARIMA($`p,0,q`$)** |
| **4** | **VAR($`p`$)** |
| **5** | **GARCH(1,1)** |
| **6** | **HAR-RV** |
| **7** | **Quantile Reg** |
| **8** | **Causal HMM** |
| **9** | **Kalman Trend** |
| **10** | **OU Process** |
| **11** | **PCA + Logit** |
| **12** | **Hawkes** |
| **13** | **Avellaneda–Stoikov** |
| **14** | **GBDT** |
| **15** | **LSTM** |

## 4. Symbol Glossary

| Symbol |
| --- |
| $`\rho_\tau(u)`$ |
| $`\alpha_t(k)`$ |
| $`\ell_t, b_t, q_\ell, q_b, r`$ |
| $`t_{1/2}, \phi`$ |
| $`\lambda_t, \mu, \alpha, \beta`$ |
| $`r, \delta, q, \gamma, k`$ |

## 5. Governance & Research Firewall

- **Status:** NO_CANDIDATE_ADVANCED (Tier D / Research-Only Archive) — 14/15 families executed on historical Kraken BTC/USD (Avellaneda–Stoikov blocked for lack of historical L1/L2 quotes); zero arms passed multiplicity, exposure-matched, or blocked-trade attribution gates.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019)** & **Caporin, M., Di Fonzo, T., & Girolimetto, D. (2024).** HAR-RV & intraday realized volatility decompositions. —
2. **Bacry, E., & Muzy, J.-F. (2014).** *Hawkes Model for Price and Trades High-Frequency Dynamics.* DOI `10.1080/14697688.2014.897000`.
3. **Avellaneda, M., & Lee, J.-H. (2010)** & **Lipton, A., & López de Prado, M.** OU statistical arbitrage & closed-form mean-reverting exits. —
4. **Holý, V., & Tomanová, P. (2025).** *Estimation of Ornstein–Uhlenbeck Process Using Ultra-High-Frequency Data.*
5. **Greenberg, I., Yannay, N., & Mannor, S.** *Optimization or Architecture: How to Hack Kalman Filtering.*
6. **Fanelli, V., & Fontana, C. (2023).** *A Hidden Markov Model for Statistical Arbitrage.*
7. **Gu, S., Kelly, B., & Xiu, D. (2018/2020).** *Empirical Asset Pricing via Machine Learning.*
8. **Singh, A., & Joubert, J.** *Does Meta-Labeling Add to Signal Efficacy?*
9. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.*
10. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* *Journal of Financial Econometrics*, 7(2), 174–196. DOI `10.1093/jjfinec/nbp001`.
11. **Bollerslev, T. (1986).** *Generalized Autoregressive Conditional Heteroskedasticity.* *Journal of Econometrics*, 31(3), 307–327. DOI `10.1016/0304-4076(86)90063-1`.
12. **Koenker, R., & Bassett, G. (1978).** *Regression Quantiles.* *Econometrica*, 46(1), 33–50. DOI `10.2307/1913643`.
13. **Avellaneda, M., & Stoikov, S. (2008).** *High-Frequency Trading in a Limit Order Book.* *Quantitative Finance*, 8(3), 217–224. DOI `10.1080/14697680701381228`.
14. **Hochreiter, S., & Schmidhuber, J. (1997).** *Long Short-Term Memory.* *Neural Computation*, 9(8), 1735–1780. DOI `10.1162/neco.1997.9.8.1735`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026prometheus,
  author      = {{Black Candle Research}},
  title       = {Prometheus: Issue #642: Fifteen-Model Quantitative Econometric \& ML Suite},
  institution = {Black Candle Research},
  number      = {BCR-WP-090},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/issue-642-fifteen-model-suite/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-089 Sisyphus](./bcr-644-erva-excursion-recovery.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-091 Procrustes →](./p150-644-sizing-suite.md)
