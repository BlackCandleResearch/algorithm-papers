[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round10-x2-flat-only-mean-reversion-and-tbill-attribution.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round10-x2-flat-only-mean-reversion-and-tbill-attribution/)

# BCR-WP-144 · Calypso

**Round 10 Family X2 — Track B Orthogonal Flat-Only (w_trend == 0) Mean-Reversion Sleeve & Causal 3M USD T-Bill Idle-Cash Yield Attribution**

*Calypso — The Quiet Harbor of Orthogonal Idle-Cash Alpha*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-144` |
| **Designation** | **Calypso** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Causal 1h/4h oversold liquidation-bounce passive L2 maker overlay gated strictly by w_trend,a(t) == 0 + daily 20:00 UTC causal 3M T-Bill accrual on idle USD cash inside one standardized notional pure-Decimal netted ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot (trial-01/, strictly < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + 2017–2018 crash OOS + 6 quarantined non-qualifying 2025–2026 retro cells |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round10-x2-flat-only-mean-reversion-and-tbill-attribution.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round10-x2-flat-only-mean-reversion-and-tbill-attribution/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Black Candle's OOS-validated drawdown specialists hold `~70–80%` (`78.17%`) average idle USD cash during bear and sideways markets. Naive always-on mean-reversion sleeves fight trend breakouts and catch falling knives. **Round 10 Family X2 (Calypso)** tests two strictly orthogonal idle-cash solutions inside one netted ledger: (1) a `1h/4h` oversold liquidation-bounce passive L2 maker sleeve hard-gated to fire ONLY when `w_trend,a(t) == 0`, and (2) causal historical 3-Month US T-Bill yield attribution on idle USD cash.

> *Can a strictly orthogonal (`w_trend == 0`) oversold liquidation-bounce passive maker sleeve monetize idle cash without amplifying crash drawdowns, and how much of defensive idle-cash drag is solved cleanly by causal 3M T-Bill yield?*

## 2. Algorithm Specification

- **Hard Orthogonality Theorem (`0` Violations):** Wraps `X1` Champion Fusion Core directly via `overlay_sleeves_fn` (`0` duplicated trend math). Activates MR for asset $a$ strictly when $g_{\text{flat},a}(t) = \mathbf{1}(w_{\text{trend},a}(t) \le 10^{-9}) = 1$; transitions into a trend breakout net internally with `exact-zero` wasted round-trip fees.
- **Causal Entry (`24h` post-stop cooldown clear):** Completed `4h` Wilder `RSI(2) <= 12.0`, `20`-bar `4h` log-price `z_20_4h <= -1.85`, `1h` `RSI(4) <= 32.0`, intrabar close recovery `(C - L) / max(H - L, 1e-12) >= 0.30`, and crash-cascade guard `RV60_4h <= 1.60`.
- **Inverse-Vol Sizing & Causal 3M T-Bill Attribution:** $\sigma_{\text{mr,target}} = 0.12$, asset clip `[0.03, 0.18]`, portfolio cap `<= min(0.35, 1 - sum w_trend)`; separate `X2_S1`/`X2_S2` attribution arms credit strictly causal historical 3M USD T-Bill daily yield on idle cash.
- **Unpruned Matrix (`200` cells, `R10-X2-0001..0200`):** `191` pre-2025 verified + `6` quarantined retro + `3` excluded (`0` failed).

## 3. Mathematical Formulation

### 3.1 Hard Orthogonality Gate & Risk-Bounded Inverse-Vol MR Sizing

$$
g_{\text{flat},a}(t) = \mathbf{1}\!\left(w_{\text{trend},a}(t) \le 10^{-9}\right), \qquad w_{\text{mr},a}^*(t) = g_{\text{flat},a}(t) \cdot \operatorname{clip}\!\left(\frac{0.12}{\text{RV}_{60,4\text{h},a}(t)},\; 0.03,\; 0.18\right) \tag{1}
$$

### 3.2 Portfolio Cap & Causal 3M T-Bill Idle-Cash Accrual

$$
\sum_a w_{\text{mr},a}(t) \le \min\!\left(0.35,\; 1 - \sum_a w_{\text{trend},a}(t)\right), \qquad \text{Yield}_{t} = \text{Cash}_{t-1} \cdot \frac{r_{\text{TBill3M},t-1}}{365} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $g_{\text{flat},a}(t)$ | Binary orthogonality indicator (`1` iff Core trend weight for asset $a$ is strictly flat) |
| $\text{RV}_{60,4\text{h},a}(t)$ | Causal `60`-bar `4h` annualized realized volatility for asset $a$ |
| $r_{\text{TBill3M},t-1}$ | Strictly causal lagged annualized 3-Month US Treasury Bill rate on idle USD cash |

## 5. Governance & Research Firewall

- **Status:** REJECT (HONEST MECHANISM FALSIFICATION & ORTHOGONALITY PROOF) — Objective-1 FAIL (p_IUT = 0.8184 / 0.8252 / 0.8325, Holm M=6 = 1.0000, RW StepM = 0.8375); Objective-2 FAIL (3/5) (33,176.41, CER_5 = +12.81%, Sharpe = 1.1501, 1m MaxDD = 18.21%, -17.76 pp DD cut). Verified Discovery R10_DISC_5: Hard w_trend == 0 orthogonality (0 violations) eliminated -33.03 pp knife-catching DD (18.21% vs 51.24% on Always-On MR X2_S4, +22,199.83 lift), while causal 3M USD T-Bill idle-cash yield added +3,944.06 (X2_S1 =37,165.89 / +14.68% CER_5).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (DOI: `10.1007/s10107-017-1172-1`).
2. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* BCR Validation & Microstructure Monograph (`HRP-VALIDATION-LOCAL`).
3. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (DOI: `10.3905/jpm.2004.110`).
4. **Daniel, K., & Moskowitz, T. J. (2016).** *Momentum Crashes.* J. Financ. Econ., 122(2), 221–247 (DOI: `10.3386/w20439`).
5. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (DOI: `10.1093/rfs/hhm075`).
6. **Cheng et al. (2021).** *Liquidation, Leverage, and Optimal Margin in Bitcoin Futures Markets.* Appl. Econ. (DOI: `10.1080/00036846.2021.1922597`).
7. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII, LNM 986, 227–239 (DOI: `10.1007/BFb0068318`).
8. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (DOI: `10.1111/jofi.12513`).
9. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (DOI: `10.1080/1350486X.2018.1434009`).
10. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (DOI: `10.1007/s11579-016-0162-z`).
11. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (DOI: `10.1080/14697680701381228`).
12. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (DOI: `10.1214/23-STS894`).
13. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
14. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
15. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
16. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
17. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (DOI: `10.1017/9781108883658`, SSRN `3469961`).
18. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (DOI: `10.21314/JOR.2000.038`).
19. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (DOI: `10.1086/296071`).
20. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
21. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026calypso,
  author      = {{Black Candle Research}},
  title       = {Calypso: Round 10 Family X2 — Track B Orthogonal Flat-Only (w_trend == 0) Mean-Reversion Sleeve \& Causal 3M USD T-Bill Idle-Cash Yield Attribution},
  institution = {Black Candle Research},
  number      = {BCR-WP-144},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round10-x2-flat-only-mean-reversion-and-tbill-attribution/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-143 Asclepius](./round10-x1-champion-fusion-multihorizon-y6-z1-l2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-145 Dioscuri →](./round10-x3-ethbtc-relstrength-core-and-12coin-dispersion.md)
