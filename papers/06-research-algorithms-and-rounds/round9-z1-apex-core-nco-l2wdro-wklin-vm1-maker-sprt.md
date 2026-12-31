[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round9-z1-apex-core-nco-l2wdro-wklin-vm1-maker-sprt.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round9-z1-apex-core-nco-l2wdro-wklin-vm1-maker-sprt/)

# BCR-WP-135 · Idomeneus

**Round 9 Family Z1 — Track A Apex Core on trial-01 (BTC+ETH): Fusing 50/50 Semicorrelation NCO + Euclidean L2-Wasserstein DRO SOCP, Weekly Linear Slow Trend, Non-Capping V_M1 HAR-CJ+GAS Tail Sizer, L2-Calibrated Offset-Only CJ Maker & Chop-Damped Vol-SPRT**

*Idomeneus — The Cretan Apex Spearhead and Record-Bearing Core*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-135` |
| **Designation** | **Idomeneus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 4-simplex zero-mean 50/50 NCO + l2-WDRO SOCP allocation (7-weekday Mon..Sun mean, KKT <= 7.18e-11) + daily 20:00 UTC Weekly Linear slow trend, non-capping V_M1 HAR-CJ+GAS tail scaling & Chop-Damped Vol-SPRT + 4h P150 breakout / 1m L2-calibrated Offset-Only Adaptive CJ Maker (15m/60m horizons, 0m taker stops) on a single standardized notional pure-Decimal netted ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot (trial-01/, < 2025-01-01T00:00:00Z) across 4 productive sleeves (BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN) plus real 2017–2018 -84% crash OOS & 2016–2018 early OOS |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round9-z1-apex-core-nco-l2wdro-wklin-vm1-maker-sprt.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round9-z1-apex-core-nco-l2wdro-wklin-vm1-maker-sprt/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 8 isolated three uncombined Track A breakthroughs on `trial-01/` (`BTC+ETH`):

1. **`Y1_A5` (`NCO + Weekly Linear + Offset-Only CJ Maker + Chop-SPRT`):** Hit Round 8's highest `CER_5 = +21.76%` (`standardized notional`) at `18.09%` 1m MaxDD, proving that replacing `Weekly Linear` with `T_S1` Skorokhod on `BTC+ETH` cost `Y1_P1` `standardized notional`.
2. **`Y1_S2` (`l2`-WDRO SOCP) & `Y6_P1` (`Leucothea`, `R8-Y6-0043`):** Euclidean `l2`-WDRO dominated pure NCO (`standardized notional`), and `50/50 NCO + l2-WDRO` under empirical Kraken L2 calibration earned Rounds 1–8's second-ever `5/5` Objective-2 certification (`18.27%` MaxDD, `0` concentration flips).
3. **`Y1_S3` (Non-Capping `V_M1` `HAR-CJ + Student-t GAS` `[0.25, 1.00]`):** Lifted `Y1_P1` by `standardized notional` (`+2.23 pp CER_5`) with `1.00x` calm/bull exposure and zero upside breakout clipping.

**Round 9 Family Z1 (Idomeneus)** pre-registers their exact synthesis on unified `core_r9/` (pre-certified `r8-manifest-erratum-v7` cycle-free exact-Hessian capped-simplex SOCP, `0` Phase-2 errata), verifies every component through a `exact-zero`-residual 6-arm LOO bridge (`Z1_A1..A6`), maps a `10`-cell `±20%` 2D stability plateau, and tests real `2017–2018` `-84%` BTC / `-94%` ETH crash survival.

> *Does fusing `50/50` zero-mean Semicorrelation NCO + Euclidean `l2`-Wasserstein DRO SOCP with `Weekly Linear` slow sleeves, non-capping `[0.25, 1.00]` `V_M1` tail scaling, L2-calibrated Offset-Only Adaptive CJ Maker, and Chop-Damped Vol-SPRT clear Objective-1 under `Holm M_R9 = 6` or certify `5/5` Objective-2 Drawdown-Specialist status while setting new 9-round risk-adjusted records?*

## 2. Algorithm Specification

- **Cross-Speed 4-Sleeve `BTC+ETH` Core Book (`[BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN]`):**
- Fast breakout sleeves: Canonical `4h` `P150` (`0.20 / RV60` quantized to `1 bp`, `2.0 * ATR14` `1m` protective stop).
- Slow trend sleeves: Causal `365d` `20:00 UTC` `Weekly Linear` tangent weights (`5 pp` rebalance deadband).
- **Zero-Mean (`mu_hat == 0`) `126d` `50/50` `NCO + l2-WDRO` Meta-Allocator (`core_r9/`):**
- Equal blend of Semicorrelation NCO (`0.50 * Cov_LW + 0.50 * Cov_downside`) and Mohajerin Esfahani–Kuhn Euclidean `l2`-WDRO `CVaR_0.95` SOCP ($\varepsilon_W = 0.00075$, $[0.10, 0.55]^4$, exact-Hessian capped-simplex solver with max KKT residual `7.18e-11 < 1e-10`), reflected through a `5 pp` Skorokhod $L_1$ simplex deadband (`w_{base,t}`).
- Pre-registered secondaries: `Z1_S1` (`100%` NCO, no `V_M1` = formalized `Y1_A5`), `Z1_S2` (`100%` `l2`-WDRO + `V_M1`), `Z1_S3` (`Min-CVaR_0.95` + `V_M1`), and `Z1_S4` (`50/50 NCO + l2-WDRO`, no `V_M1`).
- **Zero-Decay Non-Capping `V_M1` Tail Sizer & `ER_20d` Chop-Damped Vol-SPRT:**
- Asset-level causal expanding `5m` `HAR-CJ + Student-t GAS(1,1) + Q_0.90` tail volatility $\hat{\sigma}_{V_{M1},a,t}$ drives non-capping $[0.25, 1.00]$ tail scaling (`1.00x` in normal/bull trends), composed zero-decay with portfolio `ER_20d` Chop-Damped Vol-SPRT.
- **L2-Calibrated Offset-Only Adaptive CJ Maker:** Routes net `(BTC, ETH)` orders on one `standardized notional` pure-`Decimal` ledger with `[1, 40] bp` causal offset (`ofi_1m_gain_ratio = 0.50`, `15m` breakout / `60m` scheduled horizons, `eps_queue = 5 bp`, immediate `1m` stops; `75.30%` passive fill rate).
- **Unpruned Matrix Coverage (`210` pre-registered cells: `R9-Z1-0001..0210`):** `207 VERIFIED` + `3 EXCLUDED` (`R9-Z1-0159..0161`, insufficient full prior-year ETH 2015 for 2016 calibration) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Zero-Mean `50/50` Semicorrelation NCO + Euclidean $\ell_2$-WDRO `CVaR_0.95` SOCP

Over trailing $W = 126$ demeaned daily `20:00 UTC` sleeve net returns $\tilde{X}_\tau = X_\tau - \bar{X}$ ($\hat{\mu} \equiv \mathbf{0}$):

$$
w_{\text{alloc},t} = \tfrac{1}{2}\,w_{\text{NCO}}\!\left(\Sigma_{\text{LW+Down},126\text{d}}\right) + \tfrac{1}{2}\,w_{\ell_2\text{-WDRO}}\!\left(\text{CVaR}_{0.95},\,\varepsilon_W = 0.00075\right), \qquad w_{\text{base},t} = \Pi_{\text{Skorokhod},5\text{pp}}(w_{\text{alloc},t}) \tag{1}
$$

$$
w_{\ell_2\text{-WDRO}} = \arg\min_{\substack{w \in [0.10, 0.55]^4 \\ \mathbf{1}^\top w = 1,\; \zeta,\; u \ge 0}} \left\{ \zeta + \frac{1}{(1 - \alpha) W}\sum_{\tau=1}^W u_\tau + \frac{\varepsilon_W}{1 - \alpha}\|w\|_2 + \frac{c_{\text{one\_way}}}{13}\|w - w_{\text{prev}}\|_1 \right\} \quad \text{s.t.}\; -\tilde{X}_\tau^\top w - \zeta - u_\tau \le 0 \tag{2}
$$

### 3.2 Zero-Decay Non-Capping `V_M1` Tail Sizer & Chop-Damped Vol-SPRT Composition

$$
m_{V_{M1},a,t} = \operatorname{clip}\!\left(\frac{0.35}{\max\!\left(w_{\text{raw},a,t}\,\hat{\sigma}_{V_{M1},a,t},\; 10^{-12}\right)},\; 0.25,\; 1.00\right), \qquad w_{\text{exec},a,t} = m_{\text{ChopSPRT},t} \cdot m_{V_{M1},a,t} \cdot w_{\text{raw},a,t} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\tilde{X}_\tau, \Sigma_{\text{LW+Down},126\text{d}}$ | Demeaned `126d` sleeve returns and 50/50 Ledoit–Wolf + downside semicovariance matrix |
| $\varepsilon_W, \alpha, \zeta, u_\tau$ | 1-Wasserstein ambiguity ball radius (`0.00075`), tail confidence (`0.95`), VaR auxiliary variable, and excess-loss slacks |
| $\Pi_{\text{Skorokhod},5\text{pp}}(\cdot)$ | Nearest-boundary $L_1$ simplex reflection with `5 pp` no-trade deadband |
| $\hat{\sigma}_{V_{M1},a,t}, m_{V_{M1},a,t}$ | Causal expanding `5m` `HAR-CJ + Student-t GAS(1,1) + Q_0.90` asset tail vol forecast and non-capping `[0.25, 1.00]` multiplier |
| $m_{\text{ChopSPRT},t}$ | Zero-decay portfolio `ER_20d` Chop-Damped Volatility-Normalized SPRT crisis guard multiplier |

## 5. Governance & Research Firewall

- **Status:** CONTINUE RESEARCH (EXPLORATORY) / QUALIFIED_DRAWDOWN_SPECIALIST — Objective-1 Full Replacement FAIL (p_IUT = 0.2115, p_Holm (M_R9=6) = 1.0000, p_RW StepM = 0.2871, live_enabled = false, deployment_authority = false); Objective-2 Lower-Drawdown Specialist PASS (5/5) (3rd-ever qualifier across Rounds 1–9, 1 of 4 in R9 -> cumulative 6/47). Verified Breakthrough R9_DISC_1: Set 9-Round All-Time Records on wf_2019_2024 @ COST_80_BPS for CER_5 = +22.08% and Sharpe_1d = 1.5787 (63,657.97, 19.46% 1m MaxDD, -16.50 pp vs Static 4-Sleeve; COST_STRESS =55,878.24 / +19.95%), cleared +22,671.49 / +6.16 pp (p_30d = 0.0232) vs 4-Sleeve + Cash with 0 concentration flips (ex_top_3 = +2.44 pp, ex_2020 = +3.63 pp), flat 10-cell ±20% 2D plateau (max abs(ΔCER_5) = 0.65 pp < 1.00 pp), and9,420.24 (17.72% DD) across the real 2017–2018 -84% crash OOS.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (`ESFAHANI-KUHN-2018-WDRO`, DOI: `10.1007/s10107-017-1172-1`).
2. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
3. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
4. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
5. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
6. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
7. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
8. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
9. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in Volatility.* Rev. Econ. Stat., 89(4), 701–720 (`ABD-2007-HARCJ`, DOI: `10.1162/rest.89.4.701`).
10. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
11. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (`CDJ-2018-OBSIGNALS`, DOI: `10.1080/1350486X.2018.1434009`).
12. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
13. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
14. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (`CONT-KUKANOV-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
15. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
16. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
17. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
18. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
19. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
20. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
21. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (`LDP-2020-NCO`, DOI: `10.1017/9781108883658`, SSRN: `3469961`).
22. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
23. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Rev. Econ. Stat., 97(3), 683–697 (`R668-0227`, DOI: `10.1162/REST_a_00503`).
24. **Creal, D., Koopman, S. J., & Lucas, A. (2013).** *Generalized Autoregressive Score Models with Applications.* J. Appl. Econom., 28(5), 777–795 (DOI: `10.1002/jae.1279`).
25. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (`PARKINSON-1980-RANGE`, DOI: `10.1086/296071`).
26. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`).
27. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026idomeneus,
  author      = {{Black Candle Research}},
  title       = {Idomeneus: Round 9 Family Z1 — Track A Apex Core on trial-01 (BTC+ETH): Fusing 50/50 Semicorrelation NCO + Euclidean L2-Wasserstein DRO SOCP, Weekly Linear Slow Trend, Non-Capping V_M1 HAR-CJ+GAS Tail Sizer, L2-Calibrated Offset-Only CJ Maker \& Chop-Damped Vol-SPRT},
  institution = {Black Candle Research},
  number      = {BCR-WP-135},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round9-z1-apex-core-nco-l2wdro-wklin-vm1-maker-sprt/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-134 Leucothea](./round8-y6-prospective-kraken-l2-calibration-and-charter.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-136 Menelaus →](./round9-z2-80-20-core-satellite-12coin-netted.md)
