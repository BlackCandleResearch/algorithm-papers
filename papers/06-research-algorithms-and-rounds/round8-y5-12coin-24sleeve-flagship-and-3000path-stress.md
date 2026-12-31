[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round8-y5-12coin-24sleeve-flagship-and-3000path-stress.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round8-y5-12coin-24sleeve-flagship-and-3000path-stress/)

# BCR-WP-133 · Agamemnon

**Round 8 Family Y5 — Track B 12-Coin 24-Sleeve Institutional Flagship, Core-Satellite Zero-Residual LOO Bridge, Flat 2D Plateau & 3,000-Path 10-Regime Multi-Asset Crisis Stress**

*Agamemnon — The Twenty-Four-Sleeve Coalition Flagship Commander*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-133` |
| **Designation** | **Agamemnon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 24-sleeve zero-mean NCO / l2-WDRO SOCP / Min-CVaR allocation (7-weekday Mon..Sun mean) + daily 20:00 UTC Skorokhod & joint PCA-AR + Chop-Damped Vol-SPRT + intraday exact-zero-fee internal netting & Offset-Only Adaptive CJ 1m Maker |
| **Universe** | 12COIN_KRAKEN_USD_CAUSAL — XBTUSD, ETHUSD (trial-01/) + 10 unseen Kraken USD coins (trial-02-multiasset-pre2025/, < 2025-01-01T00:00:00Z), 24 virtual sleeves (12 coins × {P150, Skorokhod}) + 3,000 multi-asset crisis paths |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round8-y5-12coin-24sleeve-flagship-and-3000path-stress.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round8-y5-12coin-24sleeve-flagship-and-3000path-stress/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 7 Family X (`Aeneas`, 2 coins × 3 speeds = 6 sleeves) achieved `99.32%` `2,500`-path survival and a flat `9`-cell stability plateau, yet missed Objective 2 solely by `-0.23 pp` on `ex_top_3` concentration while leaving multi-asset scalability untested (`19` blocked multi-asset cells).

**Round 8 Family Y5 (Agamemnon)** scales the institutional flagship to **`12` causal Kraken USD coins × `2` speeds = `24` virtual sleeves** inside a single `standardized notional` pure-`Decimal` shared-cash netted ledger (`core_r8/`), compares zero-mean Semicorrelation NCO (`Y5_P1`), Euclidean `l2`-Wasserstein DRO SOCP (`Y5_S1`), empirical Min-CVaR (`Y5_S2`), and Equal-Active Static (`Y5_S3`), decomposes every pillar to `exact-zero` residual (including the exact `2 -> 12` coin bridge `R8-Y5-0044`), certifies a `10`-cell `±20%` 2D parameter plateau, and runs **`3,000` deterministic multi-asset adversarial paths (`10` regimes × `300` paths, `seed = 20261226`)**.

> *Does scaling the zero-mean NCO / Euclidean `l2`-WDRO + Skorokhod + Offset-Only CJ Maker + PCA-Absorption/Chop-SPRT flagship to 12 coins (24 sleeves) cure concentration risk and clear Objective 1 (`Holm M_R8 = 6`) or Objective 2 (`5/5` drawdown specialist) while maintaining a `< 1.0 pp` 2D plateau and surviving `3,000` multi-asset crisis paths?*

## 2. Algorithm Specification

- **24-Sleeve Dual-Speed Signal Stack & `exact-zero`-Fee Internal Netting :** Pairs `4h` `P150` (`0.20 / RV60`, `2*ATR14` `1m` stops) with `Vol-Matched 5m-Bipower Asymmetric-Velocity Skorokhod` ($\sigma_{\text{target}} = 0.35$, 5 horizons `{14,28,91,182,364}d`) across all 12 causal coins (`warmup = 180d`, zero backfill). Opposing `P150` and `Skorokhod` USD deltas on coin $i$ net internally at `exact-zero` fee before external order dispatch.
- **Zero-Mean Active-Subspace Allocators (`d_t in [2, 24]`, `KKT < 1e-10`, ):** Compares Semicorrelation NCO (`Y5_P1`, `max_kkt = 4.44e-16`), Mohajerin Esfahani & Kuhn Euclidean `l2`-WDRO `CVaR_0.95` SOCP (`Y5_S1`, `eps_W = 0.00075`, certified across `74,716/74,716` solves with `max_kkt = 9.99e-11 < 1e-10` under pure-numerical `ERRATUM-R8-Y5-SOCP-01..01C`), and Rockafellar–Uryasev empirical `Min-CVaR_0.95` (`Y5_S2`), reflected through a `5 pp` L1 Skorokhod deadband (`w_base,t`).
- **Joint Zero-Decay Crisis Guard :** $m_{\text{total},t} = \min(m_{\text{PCA-AR},t}, m_{\text{ChopSPRT},t})$ multiplies `w_exec,t = m_total,t * w_base,t` with zero geometric decay (`0.5^k` permanently eliminated), routed via Offset-Only Adaptive CJ Maker (`[1, 40] bp`, `15m/60m` horizons, `0m` taker stops).
- **Deterministic `3,000`-Path 10-Regime Multi-Asset Stress :** `10` crisis regimes × `300` paths (`910d`, `seed = 20261226`, ruin `< standardized notional`) recording exact independent per-regime `mean_alarm_days` with zero synthetic fill-miss bypasses or maker fee-multiplier caps.
- **Matrix Coverage (`265` pre-registered cells: `R8-Y5-0001..0265`):** `263 VERIFIED` + `2 BLOCKED` (Hyperliquid Spot/Perp) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Active-Subspace 24-Sleeve Zero-Mean Allocation & Joint Zero-Decay Guard

Over active post-warmup sleeves $\mathcal{S}_t$ ($d_t = |\mathcal{S}_t| \in [2, 24]$) and trailing $W = 126$ demeaned sleeve returns $\tilde{X}_\tau$:

$$
\min_{w \in [w_{\min}(d_t),\, w_{\max}(d_t)]^{d_t}, \, \mathbf{1}^\top w = 1, \, \zeta, \, u \ge 0} \; \zeta + \frac{1}{0.05\,W} \sum_{\tau=1}^{W} u_\tau + \frac{\varepsilon_W}{0.05}\|w\|_2 + \frac{c}{13}\|w - w_{\text{prev}}\|_1 \qquad \text{s.t.} \quad -\tilde{X}_\tau^\top w - \zeta - u_\tau \le 0 \tag{1}
$$

$$
m_{\text{total}, t} = \min\!\left(m_{\text{PCA-AR}, t},\; m_{\text{ChopSPRT}, t}\right), \qquad w_{\text{exec}, t} = m_{\text{total}, t} \cdot \Pi_{\text{Skorokhod}, 5\text{pp}}\!\left(w_{\text{base}, t}\right) \tag{2}
$$

### 3.2 Exact `exact-zero`-Residual Leave-One-Out Core-Satellite Decomposition

$$
V(Y5_{P1}) - V(\text{Static}_{4\text{slv}}) = \Delta_{\text{Breadth}(2 \to 12)} + \Delta_{\text{Skorokhod}} + \Delta_{\text{NCO}} + \Delta_{\text{OffsetCJ}} + \Delta_{\text{Guard}} + \Delta_{\text{Synergy}}, \qquad \text{Residual} \equiv \mathrm{C}_{\mathrm{notional}} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathcal{S}_t, d_t \in [2, 24]$ | Active causal post-warmup sleeves across the 12-coin × 2-speed (`P150`, `Skorokhod`) book |
| $\varepsilon_W \in \{0, 0.00075\}$ | Euclidean `l2` 1-Wasserstein ambiguity ball radius (`0.00075` in `Y5_S1`, `0` in `Y5_S2`) |
| $m_{\text{PCA-AR},t}, m_{\text{ChopSPRT},t}$ | Directional 12-coin PCA Absorption multiplier and multi-scale `ER_20d`/`ER_60d` Chop-Damped Vol-SPRT multiplier |
| $\Delta_{\text{Breadth}(2 \to 12)}$ | Exact LOO attribution of expanding from the 2-coin `trial-01` bridge (`R8-Y5-0044`) to all 12 causal coins |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 Full Replacement FAIL (p_IUT = 0.9999, p_Holm (M_R8=6) = 1.0000, p_RW StepM = 1.0000, live_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist FAIL (2/5) (14.06% 1m MaxDD — lowest flagship DD across Rounds 1–8 — zero concentration flips, but -3,777.65 vs 24-Sleeve + Cash). Verified Breakthroughs R8_DISC_3, R8_DISC_4 & R8_DISC_6: 14.06% 1m MaxDD across 12 coins, flat 10-cell ±20% 2D plateau (Mean abs(ΔCER_5) = 0.20 pp, Max = 0.46 pp < 1.00 pp), Euclidean l2-WDRO (Y5_S1,17,298.90, 87.77% survival) beat NCO (Y5_P1, 84.50%), 100.00% survival vs 0.00% unguarded (100% ruin) on COMBINED_CRISIS_GAP_BEAR_OUTAGE, PCA Absorption cut CROSS_ASSET_CORR_98_SPIKE P95 MaxDD by 8.11 pp, and Zero-Residual LOO proved Core-Satellite dilution !
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (`ESFAHANI-KUHN-2018-WDRO`, DOI: `10.1007/s10107-017-1172-1`).
2. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
3. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
4. **Laloux, L., Cizeau, P., Bouchaud, J.-P., & Potters, M. (1999).** *Noise Dressing of Financial Correlation Matrices.* Phys. Rev. Lett., 83(7), 1467–1470 (`LALOUX-1999-RMT`, DOI: `10.1103/PhysRevLett.83.1467`).
5. **Bun, J., Bouchaud, J.-P., & Potters, M. (2017).** *Cleaning Large Correlation Matrices: Tools from Random Matrix Theory.* Phys. Rep., 666, 1–109 (`BBP-2016-CLEAN-CORR`, DOI: `10.1016/j.physrep.2016.10.005`).
6. **Wei, Z., et al. (2026).** *High-Dimensional Factor Structure and Systemic Risk Contagion.* (`WEI-2026-FACTOR-SYSRISK`).
7. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
8. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
9. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
10. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
11. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18, 1–37 (`GERHOLD-2012-CUBIC-TC`, DOI: `10.1007/s00780-013-0210-y`).
12. **Vallois, P. (1983).** *Le problème de Skorokhod sur ℝ: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068315`).
13. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
14. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
15. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (`CDJ-2018-OBSIGNALS`, DOI: `10.1080/1350486X.2018.1434009`).
16. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
17. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
18. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (`CONT-KUKANOV-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
19. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
20. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
21. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
22. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
23. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
24. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
25. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (`LDP-2020-NCO`, DOI: `10.1017/9781108883658`, SSRN: `3469961`).
26. **Kritzman, M., Li, Y., Page, S., & Rigobon, R. (2011).** *Principal Components as a Measure of Systemic Risk.* J. Portf. Manag., 37(4), 112–126 (`KLPR-2011-ABSORPTION`, DOI: `10.3905/jpm.2011.37.4.112`).
27. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
28. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (`PARKINSON-1980-RANGE`, DOI: `10.1086/296071`).
29. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`, ISBN: `978-0070340022`).
30. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026agamemnon,
  author      = {{Black Candle Research}},
  title       = {Agamemnon: Round 8 Family Y5 — Track B 12-Coin 24-Sleeve Institutional Flagship, Core-Satellite Zero-Residual LOO Bridge, Flat 2D Plateau \& 3,000-Path 10-Regime Multi-Asset Crisis Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-133},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round8-y5-12coin-24sleeve-flagship-and-3000path-stress/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-132 Laocoon](./round8-y4-12coin-pca-absorption-systemic-risk.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-134 Leucothea →](./round8-y6-prospective-kraken-l2-calibration-and-charter.md)
