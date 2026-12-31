[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round7-x-flagship-6sleeve-stack-and-2500path-stress.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round7-x-flagship-6sleeve-stack-and-2500path-stress/)

# BCR-WP-128 · Aeneas

**Round 7 Family X — Flagship 6-Sleeve Institutional Stack (S + T + U + W) + 9-Cell Stability Surface + 2,500-Path 10-Regime Crisis Stress**

*Aeneas — The Ten-Trial Six-Sleeve Flagship Survivor*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-128` |
| **Designation** | **Aeneas** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 6-simplex 1-Wasserstein DRO CVaR_0.95 allocation (Mon..Sun 7-schedule mean) + daily 20:00 UTC Skorokhod sleeves & Chop-Damped Vol-SPRT + event-driven 1m Dynamic Cartea–Jaimungal maker routing |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot across 6 diversified sleeves (BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN, BTC_SKOR_35, ETH_SKOR_35) + 2,500 synthetic 910d joint (BTC, ETH) 10-regime crisis paths (seed = 20261225) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round7-x-flagship-6sleeve-stack-and-2500path-stress.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round7-x-flagship-6sleeve-stack-and-2500path-stress/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 6 Family R (**Jason**) unified four pillars (`M + N + O + Q`) and proved via leave-one-out ablation that removing Pillar `N`'s `20%` volatility cap recovered `standardized notional`, yet still left three unresolved challenges: (1) un-damped `M_P1` CUSUM suffered `35%–40%` ruin in `SIDEWAYS_CHOP_24M_WHIPSAW`, (2) `stress_2000path_report_r6.md` repeated overall mean alarm days across every regime row rather than computing exact per-regime alarm counts, and (3) no pre-registered local parameter-neighborhood stability surface existed to verify plateau vs cliff behavior.

**Round 7 Family X (Aeneas)** synthesizes ALL four Round 7 breakthroughs (`S + T + U + W`, permanently excluding Pillar `N`'s `20%` cap) on a single `standardized notional` pure-`Decimal` 6-sleeve netted ledger with zero cross-engine tuning, paired with an exact `exact-zero`-residual 4-engine leave-one-out bridge, a pre-registered `9`-cell `±20%` hyperparameter stability surface, and an upgraded **`2,500`-path 10-regime adversarial crisis stress suite** (`core_r7/`, adding `-90%` `5x`-fee multi-year winter and `-60%` `48h`-freeze `90%` fill-miss black swan with exact per-regime `mean_alarm_days`).

> *Does composing all four Round 7 engines (`6`-sleeve Skorokhod base + `1`-Wasserstein DRO `CVaR_0.95` + Dynamic Cartea–Jaimungal Maker + Chop-Damped Vol-SPRT) yield a flat `±20%` stability plateau, `> 98%` survival across `2,500` ten-regime crisis paths (including sideways chop and `5x`-fee crypto winter), and clear Objective 1 or Objective 2?*

## 2. Algorithm Specification

- **Four Composed Round 7 Engines (`FamilyXFrozenConfig`, Zero Free Cross-Engine Tuning):**
- **6-Sleeve Base (`[T]`):** `(BTC, ETH) × (4h P150, Weekly Linear, Vol-Matched 5m-Bipower Asymmetric Velocity Skorokhod @ sigma_target = 0.35)`.
- **Zero-Mean 1-Wasserstein DRO `CVaR_0.95` (`[U]`):** Trailing `126d` demeaned returns ($\hat{\mu} \equiv \mathbf{0}$), $\alpha = 0.95$, $\varepsilon_W = 0.00075$, box bounds `[0.05, 0.40]^6`, `L1` turnover amortization `13w`, `HiGHS` LP (`max KKT = 1.86e-15 < 1e-10`) + `5 pp` Skorokhod deadband.
- **Dynamic Cartea–Jaimungal Adaptive `1m` Maker (`[W]`):** Causal `30m` OFI / Parkinson range vol / drift controlling offset `[1, 40] bp` and horizon `{5, 15, 30, 60}m` (`25 bp` maker / `80 bp` fallback, strict `eps_queue = 5 bp` pass-through, immediate `100%` taker protective stops).
- **Chop-Damped Vol-Normalized SPRT Guard (`[S]`, `core_r7/`):** `w_exec = m_t * w_base` (`ZERO 0.5^k` decay), `ER_20d`/`ER_60d` chop damping (`er_floor = 0.18`, `er_ref = 0.34`, `dd = 12%/22%`, `h_scale = 1.00`, `10d` smooth recovery).
- **Pre-Registered Stability & Stress Diagnostics:**
- `9`-cell `±20%` neighborhood (`X_STAB_N1..N9`) perturbing `(\varepsilon_W, h_{\text{sprt}}, \sigma_{\text{skorokhod}})` coordinate-wise and at 3D joint corners.
- `2,500`-path 10-regime adversarial stress (`10 × 250` paths × `910d`, `seed = 20261225`, ruin `< standardized notional`), evaluating `X_P1`, `S_P1`, `X_ABL_NO_SPRT`, `Static 4-Sleeve`, and `R6 M_P1 CUSUM` with exact per-path, per-regime `mean_alarm_days`.
- **Matrix Coverage (`318` pre-registered cells: `R7-X-0001..0318`):** `307` verified + `9` excluded + `2` Hyperliquid blocked (`0` failed, `0` skipped).

## 3. Mathematical Formulation

### 3.1 Unified 6-Sleeve Flagship Operator (`S + T + U + W`)

$$
w_{\text{exec},t} = m_{\text{ChopSPRT},t}(ER_{20\text{d}}, ER_{60\text{d}}) \cdot \Pi_{\text{Skorokhod},5\text{pp}}\!\left[ w_{\text{Wass-DRO-CVaR}_{0.95},t}^*(\Delta_6;\; \varepsilon_W = 0.00075) \right] \longrightarrow \mathcal{R}_{\text{Adaptive-CJ-1m-Maker}}(\Delta_{\text{off},t}, T_{\text{hor},t}) \tag{1}
$$

### 3.2 Exact `exact-zero`-Residual 4-Engine Leave-One-Component-Out Accounting Bridge

$$
E(\text{X\_P1}) - E(\text{Static 4-Sleeve}) \equiv \underbrace{\Delta_{\text{SPRT}}}_{-\mathrm{C}_{\mathrm{notional}} + \underbrace{\Delta_{\text{CJ-Maker}}}_{+\mathrm{C}_{\mathrm{notional}} + \underbrace{\Delta_{\text{DRO}}}_{-\mathrm{C}_{\mathrm{notional}} + \underbrace{\Delta_{\text{Skor-6Sleeve}}}_{-\mathrm{C}_{\mathrm{notional}} + \underbrace{\Delta_{\text{synergy}}}_{+\mathrm{C}_{\mathrm{notional}} = -\mathrm{C}_{\mathrm{notional}} \quad (\text{residual} \equiv \mathrm{C}_{\mathrm{notional}}) \tag{2}
$$

### 3.3 `10`-Regime Adversarial Crisis Path Stress (`core_r7/`, `2,500` Paths)

Extends Round 6's 8 regimes (`FLASH_GAP_50_BLACKOUT`, `BEAR_GRIND_85_3X_FEE`, `COMBINED_CRISIS_GAP_BEAR_BLACKOUT`, `STATIONARY_BOOTSTRAP_3X_FEE`, `SIDEWAYS_CHOP_24M_WHIPSAW`, `STAGGERED_MULTI_ASSET_CONTAGION`, `EXCHANGE_LIQUIDITY_FREEZE_72H`, `MAKER_FILL_MISS_50PCT_EXECUTION_SHOCK`) with two extreme stress regimes:

- **Regime 9 (`MULTI_YEAR_CRYPTO_WINTER_5X_FEE`):** `-90%` cumulative 2.5-year (`720–860d`) winter grind + `5.0×` fee shock.
- **Regime 10 (`CORRELATED_BLACK_SWAN_90PCT_FILL_MISS`):** Simultaneous `-60%` joint BTC+ETH gap + `48h` freeze/blackout + `90%` maker fill-miss execution shock + `4.0×` reopen slippage.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\Delta_6, \varepsilon_W$ | 6-sleeve portfolio simplex (`[0.05, 0.40]^6`) and 1-Wasserstein ambiguity ball radius (`0.00075`) |
| $m_{\text{ChopSPRT},t} \in \{1, 0.5, 0.25\}$ | Chop-damped Vol-SPRT risk multiplier applied directly to unthrottled base weights |
| $\Delta_{\text{synergy}}$ | Nonlinear 4-engine compounding interaction residual in the exact leave-one-out bridge |
| `P05`, `P95 MaxDD` | 5th-percentile terminal equity tail and 95th-percentile maximum drawdown across `2,500` crisis paths |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) (Obj-1 FAIL, Obj-2 FAIL, p_IUT = 0.5381, p_Holm (M_R7=6) = 1.0000, p_RW = 1.0000; passed 4/5 Obj-2 hurdles blocked solely by ex_top_3 -0.23 pp/yr) — Verified Breakthrough R7_DISC_4: 99.32% survival across 2,500 10-regime crisis paths (curing SIDEWAYS_CHOP_24M_WHIPSAW 59.60% -> 98.40% with -88.83% alarm days, holding 98.00% in -90% 5x-fee winter vs 0.00% unguarded / 0.40% R6 CUSUM), 9-cell flat plateau [+18.38%, +19.52%] (worst drop 0.08 pp), and standardized notional 4-engine interaction synergy (exact-zero residual)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171, 115–166 (`ESFAHANI-KUHN-2018-WDRO`, DOI: `10.1007/s10107-017-1172-1`).
2. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (`CDJ-2018-OBSIGNALS`, DOI: `10.1080/1350486X.2018.1434009`).
3. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
4. **Avellaneda, M., & Stoikov, S. (2008).** *High-Frequency Trading in a Limit Order Book.* Quant. Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
5. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (`CONT-KUKANOV-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
6. **Lehalle, C.-A., & Mounjid, O. (2017).** *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency.* Market Microstructure & Liquidity, 3(1) (`LEHALLE-MOUNJID-2017-LOB`, DOI: `10.1142/S2382626617500095`).
7. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Statistical Science, 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
8. **Howard, S. R., Ramdas, A., McAuliffe, J., & Sekhon, J. (2021).** *Time-uniform, nonparametric, nonasymptotic confidence sequences.* Ann. Stat., 49(2), 1055–1080 (`HRMS-2021-CONFSEQ`, DOI: `10.1214/20-AOS1991`).
9. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011/2012).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* Theory Probab. Appl., 56(3), 457–484 (`R668-0195`, DOI: `10.1137/S0040585X97985534`).
10. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
11. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
12. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
13. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18(1), 1–37 (`GERHOLD-2012-CUBIC-TC`, DOI: `10.1007/s00780-013-0210-y`).
14. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ., 9, 301–331 (arXiv:`1612.01302`, DOI: `10.48550/arXiv.1612.01302`).
15. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
16. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
17. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Finance, 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
18. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
19. **Garlappi, L., Uppal, R., & Wang, T. (2007).** *Portfolio Selection with Parameter and Model Uncertainty.* Rev. Financ. Stud., 20(1), 41–81 (`R668-0232`, DOI: `10.1093/rfs/hhl003`).
20. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
21. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
22. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
23. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
24. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
25. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* Journal of Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
26. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`, ISBN `978-0070340022`).
27. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* Journal of Business, 53(1), 61–65 (`PARKINSON-1980-RANGE`, DOI: `10.1086/296071`).
28. **Shreve, S. E., & Soner, H. M. (1994).** *Optimal Investment and Consumption with Transaction Costs.* Ann. Appl. Probab., 4(3), 609–692 (DOI: `10.1214/aoap/1177004966`).
29. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* JASA, 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`). · **Wald, A. (1945).** *Sequential Tests of Statistical Hypotheses.* Ann. Math. Stat., 16(2), 117–186 (DOI: `10.1214/aoms/1177731118`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026aeneas,
  author      = {{Black Candle Research}},
  title       = {Aeneas: Round 7 Family X — Flagship 6-Sleeve Institutional Stack (S + T + U + W) + 9-Cell Stability Surface + 2,500-Path 10-Regime Crisis Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-128},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round7-x-flagship-6sleeve-stack-and-2500path-stress/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-127 Palinurus](./round7-w-dynamic-cartea-jaimungal-maker.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-129 Telamon →](./round8-y1-apex-nco-l2wdro-skorokhod-maker-sprt.md)
