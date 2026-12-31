[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round8-y1-apex-nco-l2wdro-skorokhod-maker-sprt.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round8-y1-apex-nco-l2wdro-skorokhod-maker-sprt/)

# BCR-WP-129 · Telamon

**Round 8 Family Y1 — Track A Apex Synthesis on trial-01 (BTC+ETH): Fusing Semicorrelation NCO, Euclidean L2-Wasserstein DRO SOCP, Vol-Matched 5m-Bipower Skorokhod, Offset-Only Adaptive CJ Maker, Chop-Damped Vol-SPRT & Real 2017–2018 -84% Crash OOS**

*Telamon — The Apex Tower-Shield Synthesizer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-129` |
| **Designation** | **Telamon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 4-simplex zero-mean NCO / Min-CVaR / Euclidean l2-WDRO SOCP allocation (7-weekday Mon..Sun mean) + daily 20:00 UTC 5m-Bipower Skorokhod & Chop-Damped Vol-SPRT + 4h breakout / 1m Offset-Only Adaptive CJ Maker (15m/60m horizons, 0m taker stops) on a single standardized notional pure-Decimal netted ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot (trial-01/, < 2025-01-01T00:00:00Z) across 4 productive sleeves (BTC_P150, ETH_P150, BTC_T_S1_SKOROKHOD, ETH_T_S1_SKOROKHOD) plus 2017–2018 pre-2019 crash OOS |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round8-y1-apex-nco-l2wdro-skorokhod-maker-sprt.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round8-y1-apex-nco-l2wdro-skorokhod-maker-sprt/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 7 produced five independently verified breakthroughs (`R7_DISC_1..5`) in separate families that were never fused together on `trial-01/`: `S_P1` (`Diomedes`, first-ever `5/5` Obj-2 qualifier at `+21.51% CER_5`, still using `Weekly Linear` and static `5 bp` offsets), `U_S1` Semicorrelation NCO (`Sophrosyne`, `1.5393` Sharpe / `18.73%` DD) & Euclidean `l2`-WDRO SOCP (`+20.40% CER_5`), `T_S1` Vol-Matched `5m`-Bipower Asymmetric-Velocity Skorokhod (`Calais`, beating `P150` on BTC and frozen ETH), Offset-Only Adaptive CJ Maker (`Palinurus`, removing `5m` horizon-snapping passive fill forfeits), and `V_M1` non-capping `HAR-CJ + Student-t GAS` (`Arges`).

**Round 8 Family Y1 (Telamon)** synthesizes all five Round 7 winners onto the `2`-coin `4`-sleeve `trial-01/` book, audits every individual pillar through an exact `exact-zero`-residual leave-one-out (`LOO`) attribution bridge (`Y1_A1..A6`), and evaluates real out-of-sample crash survival across the pre-2019 `2017–2018` `-84%` BTC / `-94%` ETH bear market.

> *Does fusing Semicorrelation NCO (`Y1_P1`), Rockafellar–Uryasev Min-CVaR (`Y1_S1`), Euclidean `l2`-Wasserstein DRO SOCP (`Y1_S2`), and non-capping `V_M1` tail scaling (`Y1_S3`) with `5m`-Bipower Skorokhod sleeves, Offset-Only Adaptive CJ Maker, and Chop-Damped Vol-SPRT beat all 6 Berger IUT controls under `Holm M_R8 = 6` or clear `5/5` Objective-2 drawdown-specialist checks while surviving the real `2017–2018` `-84%` crash OOS?*

## 2. Algorithm Specification

- **Dual-Speed 4-Sleeve Book (`(BTC, ETH) × (P150, T_S1 Skorokhod)`):**
- Fast breakout sleeves: canonical `4h` `P150` (`0.20 / RV60` quantized to 1 bp, `2.0 * ATR14` `1m` protective stops).
- Continuous trend sleeves (`T_S1`, retiring `49.14%`-MaxDD `Weekly Linear`): 5-horizon `{14, 28, 91, 182, 364}d` `5m`-Bipower continuous-vol normalized trend at `sigma_target = 0.50`, reflected inside asymmetric velocity-scaled cubic-root Skorokhod corridors (`[0.005, 0.25]`).
- **Zero-Mean (`mu_hat == 0`) 126-Day Weekly Meta-Allocators (`KKT < 1e-10`, `[0.10, 0.55]^4`, `5 pp` Skorokhod Deadband):**
- **`Y1_P1` (Primary — Semicorrelation NCO):** `0.50 * Cov_LW + 0.50 * Cov_downside`, correlation distance `D_ij = sqrt(0.5*(1 - C_ij))`, silhouette clustering (`K <= 3`), exact intra- and inter-cluster simplex min-variance (`max_kkt = 2.22e-16`).
- **`Y1_S1` (Empirical Min-CVaR LP):** Rockafellar–Uryasev `CVaR_0.95` + `(c / 13) ||w - w_prev||_1` (`max_kkt = 2.22e-16`).
- **`Y1_S2` (Euclidean `l2`-WDRO SOCP):** Mohajerin Esfahani & Kuhn (2018) `CVaR_0.95(-X_tilde w) + (eps_W / 0.05) ||w||_2 + (c / 13) ||w - w_prev||_1` (`eps_W = 0.00075`), certified across `14,720/14,720` solves (`max_kkt = 8.65e-11 < 1e-10` under pure-numerical `ERRATUM-R8-Y1-SOCP-01..01D`, zero math/param change).
- **`Y1_S3` (Non-Capping `V_M1` Vol Ablation):** Causal expanding `5m HAR-CJ + Student-t GAS` 24h volatility driving non-capping `[0.25, 1.00]` tail scaling (`sigma_ref = 0.35`, zero bull-market breakout clipping).
- **Zero-Decay Crisis Guard & Offset-Only Adaptive CJ Maker:** `w_exec,t = m_{ChopSPRT,t} * w_base,t` (`0` geometric `0.5^k` decay) routed on `core_r8/` (`standardized notional` pure-`Decimal` netted ledger) with Offset-Only Adaptive CJ `1m` post-only limits (`[1, 40] bp` causal `30m` OFI/Parkinson offset, `15m` breakout / `60m` scheduled horizons, `eps_queue = 5 bp`, `0m` taker protective stops).
- **Matrix Coverage (`245` pre-registered cells: `R8-Y1-0001..0245`):** `240 VERIFIED` + `3 EXCLUDED` (`R8-Y1-0159..0161`, insufficient ETH 2015 prior-year warmup) + `2 BLOCKED` (Hyperliquid Spot/Perp) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Zero-Mean Semicorrelation NCO (`Y1_P1`) & Euclidean $\ell_2$-Wasserstein DRO `CVaR_0.95` SOCP (`Y1_S2`)

Over trailing $W = 126$ demeaned daily `20:00 UTC` sleeve net returns $\tilde{X}_\tau = X_\tau - \bar{X}$ ($\hat{\mu} \equiv \mathbf{0}$):

$$
\Sigma_{\text{semi}} = \tfrac{1}{2}\Sigma_{\text{LW}}(\tilde{X}) + \tfrac{1}{2}\Sigma_{\text{down}}(\tilde{X}), \qquad D_{ij} = \sqrt{\tfrac{1}{2}\left(1 - C_{ij}^{\text{semi}}\right)} \tag{1}
$$

$$
\min_{w \in [0.10, 0.55]^4, \, \mathbf{1}^\top w = 1, \, \zeta, \, u \ge 0} \; \zeta + \frac{1}{(1 - \alpha) W} \sum_{\tau=1}^{W} u_\tau + \frac{\varepsilon_W}{1 - \alpha}\|w\|_2 + \frac{c_{\text{one\_way}}}{13}\|w - w_{\text{prev}}\|_1 \qquad \text{s.t.} \quad -\tilde{X}_\tau^\top w - \zeta - u_\tau \le 0 \tag{2}
$$

with $\alpha = 0.95$ and $\varepsilon_W = 0.00075$ (`Y1_S2`) or $\varepsilon_W = 0$ (`Y1_S1`).

### 3.2 Vol-Matched `5m`-Bipower Asymmetric-Velocity Skorokhod & Non-Capping `V_M1` Tail Sizer

$$
w_{i,t}^* = \operatorname{clip}\!\left(\frac{\sigma_{\text{target}}}{\sigma_{\text{BV},60\text{d},i,t}} \max\!\left(0, \tanh(\bar{s}_{i,t})\right),\, 0,\, 1\right), \qquad \delta_{\text{buy/sell},t} = \operatorname{clip}\!\left(\kappa \left(\frac{3 c}{2 \gamma \sigma_{\text{BV},60\text{d},t}^2 (1 + \alpha_v v_t)}\right)^{1/3},\, 0.005,\, 0.25\right) \tag{3}
$$

$$
w_{\text{exec},t} = m_{\text{ChopSPRT},t} \cdot m_{\text{tail},t} \cdot \Pi_{\text{Skorokhod},5\text{pp}}(w_{\text{base},t}), \qquad m_{\text{tail},t} = \operatorname{clip}\!\left(\frac{0.35}{w_{\text{raw},t}\,\hat{\sigma}_{V_{M1},t}},\, 0.25,\, 1.00\right) \tag{4}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\tilde{X}_\tau, \Sigma_{\text{semi}}, D_{ij}$ | Demeaned `126d` sleeve returns, 50/50 Ledoit–Wolf + downside semicovariance, and correlation-distance clustering matrix |
| $\varepsilon_W, \alpha, \zeta, u_\tau$ | 1-Wasserstein ambiguity ball radius (`0.00075`), tail confidence (`0.95`), VaR auxiliary variable, and excess-loss epigraph slacks |
| $\sigma_{\text{BV},60\text{d}}, \bar{s}_{i,t}, \delta_{\text{buy/sell},t}$ | `60d` `5m`-Bipower continuous volatility, 5-horizon trend score, and asymmetric velocity-scaled cubic-root Skorokhod half-widths |
| $m_{\text{ChopSPRT},t}, m_{\text{tail},t}$ | Zero-decay Chop-Damped Vol-SPRT multiplier and non-capping `[0.25, 1.00]` `V_M1` HAR-CJ + Student-$t$ GAS tail multiplier (`Y1_S3`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 Full Replacement FAIL (p_IUT = 0.6792, p_Holm (M_R8=6) = 1.0000, p_RW StepM = 1.0000, live_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist FAIL (4/5). Verified Breakthroughs R8_DISC_3 & R8_DISC_4: Y1_A5 (NCO + Weekly Linear) achieved Round 8's highest Sharpe_1d = 1.5822 & CER_5 = +21.76% (60,302.15, 18.09% DD, Tier 4 DSR = 0.3220), Euclidean l2-WDRO SOCP (Y1_S2,54,330.73, +18.85%, 21.76% DD) strictly dominated pure-NCO Y1_P1 (+12,031.59), non-capping V_M1 (Y1_S3) reached48,371.27 (+18.55%, Sharpe 1.4357), and Y1_P1 preserved substantial capital (14.14% MaxDD) across the real 2017–2018 -84% BTC / -94% ETH crash OOS!
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (`ESFAHANI-KUHN-2018-WDRO`, DOI: `10.1007/s10107-017-1172-1`).
2. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
3. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
4. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
5. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
6. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
7. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
8. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18, 1–37 (`GERHOLD-2012-CUBIC-TC`, DOI: `10.1007/s00780-013-0210-y`).
9. **Vallois, P. (1983).** *Le problème de Skorokhod sur ℝ: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068315`).
10. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
11. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in Volatility.* Rev. Econ. Stat., 89(4), 701–720 (`ABD-2007-HARCJ`, DOI: `10.1162/rest.89.4.701`).
12. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
13. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (`CDJ-2018-OBSIGNALS`, DOI: `10.1080/1350486X.2018.1434009`).
14. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
15. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
16. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (`CONT-KUKANOV-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
17. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
18. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
19. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
20. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
21. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
22. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
23. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (`LDP-2020-NCO`, DOI: `10.1017/9781108883658`, SSRN: `3469961`).
24. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
25. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Rev. Econ. Stat., 97(3), 683–697 (`R668-0227`, DOI: `10.1162/REST_a_00503`).
26. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (`PARKINSON-1980-RANGE`, DOI: `10.1086/296071`).
27. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`, ISBN: `978-0070340022`).
28. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026telamon,
  author      = {{Black Candle Research}},
  title       = {Telamon: Round 8 Family Y1 — Track A Apex Synthesis on trial-01 (BTC+ETH): Fusing Semicorrelation NCO, Euclidean L2-Wasserstein DRO SOCP, Vol-Matched 5m-Bipower Skorokhod, Offset-Only Adaptive CJ Maker, Chop-Damped Vol-SPRT \& Real 2017–2018 -84% Crash OOS},
  institution = {Black Candle Research},
  number      = {BCR-WP-129},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round8-y1-apex-nco-l2wdro-skorokhod-maker-sprt/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-128 Aeneas](./round7-x-flagship-6sleeve-stack-and-2500path-stress.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-130 Triptolemus →](./round8-y2-10coin-zero-snooping-cold-transfer.md)
