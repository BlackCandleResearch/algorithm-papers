[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round9-z3-regime-breadth-core-sat-l2-and-10000path-stress.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round9-z3-regime-breadth-core-sat-l2-and-10000path-stress/)

# BCR-WP-137 · Peleus

**Round 9 Family Z3 — Track C Regime-Adaptive Breadth-Gated Core-Satellite Under Empirical Live Kraken L2 Friction, 10,000-Path 10-Regime Crisis Stress & Pre-Holdout Charter R9**

*Peleus — The Breadth-Gated Ten-Thousand-Trial Survivor*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-137` |
| **Designation** | **Peleus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC causal 12-coin SMA50 breadth ramp (w_sat in [0%, 25%], w_core = 75%, unused budget parked in USD cash) + Z1_P1/Z2_P1 schedules under empirical live Kraken L2 friction & causal Law I low_liquidity maker-pause/taker-fallback |
| **Universe** | Canonical 12-Coin Kraken USD Spot (XBTUSD, ETHUSD + 10 unseen trial-02 altcoins, 180d causal warmup, < 2025-01-01T00:00:00Z) + 480,000-tick prospective live Kraken WS v2 L2 calibration + 10,000-path synthetic multi-asset stress |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round9-z3-regime-breadth-core-sat-l2-and-10000path-stress.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round9-z3-regime-breadth-core-sat-l2-and-10000path-stress/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Static `80/20` Core-Satellite (`Z2_P1`, Menelaus) leaves `20%` structural risk budget exposed to altcoin satellite sleeves even when altcoin breadth collapses into a prolonged `-90%` altcoin winter, and must be stress-tested under Round 8's certified live Kraken WS v2 L2 execution friction (`480,000` ticks, ) and scaled up to **`10,000` adversarial multi-asset crisis paths** (`±0.3%` tail standard error).

**Round 9 Family Z3 (Peleus)** dynamically scales the `10`-coin satellite budget $w_{\text{sat}}(t) \in [0\%, 25\%]$ from strictly causal `12`-coin `SMA50` breadth (`[0.30, 0.70]`), parks unused satellite capital in USD cash during altcoin winters, enforces empirical live Kraken L2 friction and causal Law I `low_liquidity` maker-pause/taker-fallback, runs the `10,000`-path `10`-regime stress comparison across all 6 flagship contenders, and renders the updated single-shot `2025+` Holdout Unsealing Charter (`docs/`).

> *Does dynamically gating the `10`-coin altcoin satellite via causal `12`-coin `SMA50` breadth and parking winter slack in USD cash under empirical live Kraken L2 friction clear Objective-2 and achieve `#1` survival across `10,000` multi-asset adversarial crisis paths?*

## 2. Algorithm Specification

- **Dynamic Breadth-Gated Core-Satellite Allocation (`Z3_P1`):**
- Core structural budget $w_{\text{core}} = 0.75$ (`Z1_P1` `BTC+ETH` Apex Core); satellite budget $w_{\text{sat}}(t) \in [0.00, 0.25]$ (`Z2_P1` `50/50` `T_S1` Skorokhod + `Y3_S2` Raw XSec Top-4); unused winter slack exact-zero.25 - w_{\text{sat}}(t)$ automatically parks in **USD cash**.
- Secondaries: `Z3_S1` reallocates unused satellite budget into `BTC+ETH` Core ($w_{\text{core}}(t) = 1 - w_{\text{sat}}(t)$); `Z3_S2` & `Z3_S3` apply empirical L2 friction directly to frozen `Z1_P1` and `Z2_P1`; `Z3_S4` adds cross-sectional `5m`-Bipower inverse-vol satellite throttling.
- **Empirical Live Kraken L2 Friction & Causal Law I `low_liquidity` Maker-Pause (`core_r9/`):**
- `BTC/USD`: `eps_queue P50 = 0.430 bp`, Spread `P50 / P90 = 0.023 / 2.279 bp`, Top-10 Depth `P10 = standardized notional`, CKS OFI `abs(z) P95 = 0.740`.
- `ETH/USD`: `eps_queue P50 = 0.911 bp`, Spread `P50 / P90 = 0.707 / 3.410 bp`, Top-10 Depth `P10 = standardized notional`, CKS OFI `abs(z) P95 = 0.845`.
- `10` unseen altcoins: `2.5x` empirical ETH L2 friction (`eps_queue = 2.277 bp`, Spread `P90 = 8.525 bp`, Depth `P10 = standardized notional`).
- Causal Law I pause: whenever a coin's trailing 24h Parkinson spread proxy exceeds its causal `180d P90` OR trailing 24h USD dollar volume drops below its causal `180d P10`, passive maker placement pauses and routes via conservative taker fallback (`0` fill-miss bypasses, `0` fee-multiplier caps).
- **`10,000`-Path `10`-Regime Adversarial Crisis Stress (`core_r9/`, `seed = 20261227`):** `1,000` paths/regime $\times$ `10` regimes (`910d`) comparing `Z3_P1`, `Z2_P1`, `Z1_P1`, `R8_Y6_P1`, `R7_S_P1`, and `NO_GUARD`, with independent per-regime `mean_alarm_days`.
- **Unpruned Matrix Coverage (`200` pre-registered cells: `R9-Z3-0001..0200`):** `197 VERIFIED` + `3 EXCLUDED` (`R9-Z3-0098..0100`, insufficient full prior-year ETH 2015) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Causal `12`-Coin `SMA50` Breadth Ramp & Winter Cash Park

$$
\text{breadth}_{12}(t) = \frac{1}{\lvert \mathcal{A}_{12}(t^-) \rvert} \sum_{i \in \mathcal{A}_{12}(t^-)} \mathbf{1}\!\left\{P_{i,t-1} > \text{SMA}_{50,i}(t-1)\right\} \in [0, 1] \tag{1}
$$

$$
w_{\text{sat}}(t) = w_{\text{sat,max}} \cdot \operatorname{clip}\!\left(\frac{\text{breadth}_{12}(t) - b_{\text{lo}}}{b_{\text{hi}} - b_{\text{lo}}},\; 0,\; 1\right), \qquad (w_{\text{sat,max}}, b_{\text{lo}}, b_{\text{hi}}) = (0.25, 0.30, 0.70) \tag{2}
$$

$$
w_{\text{total},t} = 0.75 \cdot w_{\text{core}}(t) + w_{\text{sat}}(t) \cdot w_{\text{sat\_vec}}(t), \qquad w_{\text{cash,winter}}(t) = 0.25 - w_{\text{sat}}(t) \in [0, 0.25] \tag{3}
$$

### 3.2 Causal Law I `low_liquidity` Maker-Pause Rule

$$
\text{Law1Pause}_{a,t} = \mathbf{1}\!\left\{\hat{s}_{\text{Parkinson},24\text{h},a}(t^-) > Q_{0.90,180\text{d}}(\hat{s}_{a}) \;\lor\; V_{\text{USD},24\text{h},a}(t^-) < Q_{0.10,180\text{d}}(V_{a})\right\} \tag{4}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathcal{A}_{12}(t^-), \text{breadth}_{12}(t)$ | Strictly causal active 12-coin set (`180d` warmup) and fraction of active coins above `SMA50` at bar $t-1$ |
| $w_{\text{sat,max}}, b_{\text{lo}}, b_{\text{hi}}$ | Maximum satellite budget (`0.25`) and linear breadth ramp corridor (`[0.30, 0.70]`) |
| $w_{\text{cash,winter}}(t)$ | Unallocated satellite budget automatically parked in USD cash when $\text{breadth}_{12}(t) < 0.70$ |
| $\hat{s}_{\text{Parkinson},24\text{h},a}, V_{\text{USD},24\text{h},a}$ | Causal trailing 24h Parkinson range-spread proxy and 24h USD dollar volume triggering Law I maker-pause |

## 5. Governance & Research Firewall

- **Status:** CONTINUE RESEARCH (EXPLORATORY) / QUALIFIED_DRAWDOWN_SPECIALIST — Objective-1 Full Replacement FAIL (p_IUT = 0.2629, p_Holm (M_R9=6) = 1.0000, p_RW StepM = 0.3001, live_enabled = false, deployment_authority = false); Objective-2 Lower-Drawdown Specialist PASS (5/5) (cumulative 6/47 across Rounds 1–9). Verified Breakthrough R9_DISC_3: Under empirical live Kraken L2 friction (0.430 bp BTC / 0.911 bp ETH / 2.5x altcoins + causal Law I maker-pause), achieved 52,603.26 (CER_5 = +20.47%, Sharpe_1d = 1.5546, 1m MaxDD = 19.66%, -16.30 pp vs Static 4-Sleeve L2; COST_STRESS =47,108.54 / +18.62%), beat 4-Sleeve L2 + Cash by standardized notional / +5.35 pp (p_30d = 0.0312) with 0 concentration flips, flat 8-cell 2D plateau (max abs(ΔCER_5) = 0.30 pp < 1.00 pp), and ranked #1 across 10,000 adversarial crisis paths (97.35% survival, 79.60% Alt-Winter -90%, 98.70% Combined Crisis).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (`ESFAHANI-KUHN-2018-WDRO`, DOI: `10.1007/s10107-017-1172-1`).
2. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`).
3. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
4. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`).
5. **Jegadeesh, N., & Titman, S. (1999/2001).** *Profitability of Momentum Strategies.* J. Finance, 56(2), 699–720 (`TITMAN-1999-CSMOM`).
6. **Grobys, K. (2025).** *Cryptocurrency Momentum Has (Not) Its Moments.* (`GROBYS-2025-CRYPTOMOM`, DOI: `10.1007/s11408-025-00474-9`).
7. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (`ACERBI-2002-ES`).
8. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`).
9. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (`R668-0229`).
10. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18, 1–37 (`GERHOLD-2012-CUBIC-TC`).
11. **Vallois, P. (1983).** *Le problème de Skorokhod sur R.* (`VALLOIS-1983-SKOROKHOD`).
12. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* (`BNS-2004-BPV`).
13. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up.* (`ABD-2007-HARCJ`).
14. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`).
15. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* (`CDJ-2018-OBSIGNALS`).
16. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (`CJ-2016-EXEC`).
17. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* (`AS-2008-LOB`).
18. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* (`CONT-KUKANOV-2017-LOB`).
19. **Cont, R., & de Larrard, A. (2013).** *Price Dynamics in a Markovian Limit Order Market.* SIAM J. Financ. Math., 4(1), 1–25 (`CONT-2013-MARKOV-LOB`, DOI: `10.1137/110856605`).
20. **Huang, W., Lehalle, C.-A., & Rosenbaum, M. (2015).** *Simulating and Analyzing Order Book Data: The Queue-Reactive Model.* JASA, 110(509), 107–122 (`HLR-2015-QUEUE-REACTIVE`, DOI: `10.1080/01621459.2014.982278`).
21. **Xu, K., Gould, M. D., & Howison, S. D. (2019).** *Multi-Level Order-Flow Imbalance in a Limit Order Book.* (`XGH-2019-MULTILEVEL-OFI`, `arXiv:1907.06230`).
22. **Ardia, D., Guidotti, E., & Kroencke, T. A. (2024).** *Efficient Estimation of Bid-Ask Spreads from OHLC.* J. Financ. Econ., 161, 103916 (`AGK-2024-OHLC-SPREAD`, DOI: `10.1016/j.jfineco.2024.103916`).
23. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (`RGVS-2023-SEQ`).
24. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* (`ZLH-2013-DDSTOP`).
25. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* (`BLDP-2014-DSR`).
26. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* (`R668-0002`).
27. **Patton, A., Politis, D. N., & White, H. (2009).** *Automatic Block-Length Selection Correction.* (`R668-0029`).
28. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (`R668-0032`).
29. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: NCO).* Cambridge Elements (`LDP-2020-NCO`, SSRN: `3469961`).
30. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (`RU-2000-CVAR`).
31. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* J. Financ. Econom., 12(1), 47–88 (`CKS-2014-OFI`, DOI: `10.1093/jjfinec/nbt003`).
32. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* (`PARKINSON-1980-RANGE`).
33. **Kaufman, P. J. (1995).** *Smarter Trading.* McGraw-Hill (`KAUFMAN-1995-ER`).
34. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* JASA, 89(428), 1303–1313 (`PR-1994-STATBOOT`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026peleus,
  author      = {{Black Candle Research}},
  title       = {Peleus: Round 9 Family Z3 — Track C Regime-Adaptive Breadth-Gated Core-Satellite Under Empirical Live Kraken L2 Friction, 10,000-Path 10-Regime Crisis Stress \& Pre-Holdout Charter R9},
  institution = {Black Candle Research},
  number      = {BCR-WP-137},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round9-z3-regime-breadth-core-sat-l2-and-10000path-stress/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-136 Menelaus](./round9-z2-80-20-core-satellite-12coin-netted.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-138 Philoctetes →](./round9-z4-shadow-paper-engine-parity-and-law1-killswitch.md)
